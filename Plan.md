# Architektur- & Implementierungsplan: NaeroGuard (Multi-Repo Meta-Workspace + Rust + Expo Exact)

## 1. Projektziel & Grundprinzipien

**NaeroGuard** ist ein plattformübergreifender, systemweiter Ad- und Tracker-Blocker für Apple-Plattformen (iOS, iPadOS, macOS, visionOS) und Android.

- **Multi-Repo + Umbrella-Workspace:** Jede Hauptkomponente liegt in einem eigenen Git-Repository und wird über ein zentrales Meta-/Umbrella-Repository (via Git Submodules oder `just`-Bootstrap) eingebunden, sodass jede Komponente isoliert entwickelt und getestet werden kann.
- **UI-Framework:** [Expo Exact](https://github.com/expo/exact) (`app.contract` für deklarative, native UI auf UIKit, AppKit und Android Material 3).
- **Zero App-JS/TS:** Die App-Logik und Datenanbindung laufen über eine native **Rust Data Crate** direkt an Exacts Data-Seam (keine TypeScript/Hermes-Runtime in der App). _(Bun wird ausschließlich lokal auf dem Entwicklungsrechner für die Exact-CLI/Build-Skripte genutzt)._
- **Single Core:** Die gesamte Parsing-, Compiling- und Matching-Logik lebt in einer einzigen, zustandslosen Rust-Library (`naeroguard-core`).
- **100 % Lokal & Offline:** Keine Cloud-Server. Die Haupt-App kompiliert Filterlisten vor; System-Extensions lesen diese hochoptimiert und autark.

---

## 2. Repository-Architektur (Umbrella-Repo + Sub-Repos)

Das Umbrella-Repository (`naeroguard`) bindet die eigenständigen Sub-Repositories über Git Submodules (bzw. identische relative Verzeichnispfade) ein:

```text
naeroguard/                     # [Repo 0: Umbrella / Meta-Repo] (.gitmodules, justfile, CI-Orchestrierung)
├── core/                       # [Repo 1: naeroguard-core] Eigenständige Rust-Library
│   ├── Cargo.toml
│   └── src/
│       ├── lib.rs              # Rust-API & C-FFI Exports (für Extensions & Exact)
│       ├── splitter.rs         # Trennung von DNS-Regeln und Browser/Safari-Regeln
│       ├── compiler.rs         # Kompiliert DNS-Trie in kompaktes Binärformat
│       ├── matcher.rs          # Zero-Copy / mmap Reader für den Binär-Trie
│       └── safari.rs           # Konvertiert Browser-Regeln in 6 Safari-JSON-Chunks
├── app/                        # [Repo 2: naeroguard-app] Expo Exact Projekt (UI & Data Seam)
│   ├── app.json                # Exact Manifest (Permissions, Native Modules, Hosts)
│   ├── app.contract            # Deklarative UI (Listen, Custom Rules, Status, Settings)
│   ├── app.test.contract       # Deterministische UI- & Integrationstests
│   ├── logic/                  # Rust Data Crate für Exact (referenziert `../core` via Cargo path/git)
│   └── .exact/shells/          # Generierte native Host-Projekte (Apple & Android)
├── apple-extensions/           # [Repo 3: naeroguard-apple-extensions] System-Extensions für Apple
│   ├── PacketTunnel/           # NEPacketTunnelProvider (VPN / lokaler DNS-Proxy via C-FFI)
│   ├── SafariBlocker1..6/      # 6x ContentBlockerRequestHandler Extensions
│   └── SafariWebExt/           # 1x Safari Web Extension (Popup UI & App-Group-Sync)
└── android-extensions/         # [Repo 4: naeroguard-android-extensions] System-Services für Android
    └── VpnService/             # Android VpnService (TUN-Interface -> JNI/C-FFI -> Rust Matcher)

```

### Referenzierungs-Regeln zwischen den Repos

- **`app/logic/Cargo.toml`** referenziert `naeroguard-core` primär über den relativen Pfad `path = "../../core"` (für schnelle lokale Entwicklung im Umbrella-Repo) mit sauberem Fallback auf die Git-URL für isolierte CI-Builds.
- **Native Extensions (`apple-extensions/` & `android-extensions/`)** binden `naeroguard-core` ausschließlich über die vorkompilierten Binär-Artefakte (`.xcframework` für Apple, `.so` + C-Header für Android) ein, die vom Umbrella-`justfile` in ein definiertes Build-/Artifact-Verzeichnis (`../core/target/dist/`) exportiert werden.
- **Eigenständigkeit:** Jedes Sub-Repo besitzt eine eigene `README.md`, eigene Tests (`cargo test`, `exact.mjs test`) und kann ohne die anderen UI-Repos gebaut werden.

---

## 3. Spezifikation des Rust-Cores (`core/`)

### Aufgabe A: Rule-Splitting (`splitter.rs`)

Rohe AdGuard/uBlock-Filterlisten und Custom Rules einlesen und strikt in zwei Kategorien aufteilen, um redundantes Filtering zu vermeiden:

1. **DNS-Bucket:** Reine Domain-Blocker (z. B. `||ads.example.com^` sowie Exceptions `@@||whitelist.com^`). Werden in saubere Domains normalisiert.

2. **Browser-Bucket (Safari):** Kosmetische Filter (`##`, `#@#`, `#?#`) sowie pfad- und parameterbasierte Netzwerkregeln (alles mit `/`, `?` nach der Domain).

### Aufgabe B: Binär-Compiler & Memory-Mapped Matcher (`compiler.rs` & `matcher.rs`)

Um das harte **15-MB-RAM-Limit** der iOS `NetworkExtension` sicher einzuhalten:

- **Compiler (läuft in der Main App):** Baut aus dem DNS-Bucket einen speichereffizienten Radix-Trie (oder FST) und serialisiert ihn in eine flache Binärdatei (`dns_rules.bin`).

- **Matcher (läuft in den VPN-Extensions):** Öffnet `dns_rules.bin` per `memmap2` (`mmap`) direkt vom Dateisystem, ohne den Baum in den Heap zu kopieren. Führt Domain-Lookups via Zeigerarithmetik in Mikrosekunden durch (`check_domain(domain: &str) -> Option<String>`).

### Aufgabe C: Safari-JSON-Compiler (`safari.rs`)

- Konvertiert ausschließlich den **Browser-Bucket** in das offizielle Apple Safari Content Blocker JSON-Format (`trigger` + `action`).

- Teilt das generierte JSON-Array gleichmäßig in **exakt 6 Dateien** (`blocker_1.json` bis `blocker_6.json`) auf, um Apples Regel-Limit pro Extension nicht zu sprengen.

### Aufgabe D: Schnittstellen (`lib.rs`)

1. **Idiomatische Rust-API** (für `app/logic/`):

- `compile_all(raw_lists: &[String], custom_rules: &[String], output_dir: &Path) -> Result<CompileStats, CoreError>`

2. **Schlanke C-ABI (`extern "C"`)** (für `apple-extensions/` und `android-extensions/`):

- `ng_matcher_load(bin_path: *const c_char) -> *mut DnsMatcher`
- `ng_matcher_check(matcher: *const DnsMatcher, domain: *const c_char) -> bool`
- `ng_matcher_free(matcher: *mut DnsMatcher)`

---

## 4. Implementierungs-Phasen

### Phase 0: Umbrella-Repo & Submodule-Setup (`naeroguard/`)

1. `.gitmodules` und ein zentrales `justfile` aufsetzen, das alle Sub-Repos initialisiert, `core/` für alle Targets baut (`.xcframework` + Android `.so` via `cargo-ndk`) und die Artefakte für die anderen Repos bereitstellt.

### Phase 1: Rust-Core (`core/` – Repo 1)

1. `core/` als reine Rust-Library mit `memmap2`, `thiserror` und `cbindgen` (für automatische C-Header-Generierung) aufsetzen.

2. Vollständige Unit-Tests für `splitter`, `compiler`, `matcher` und `safari` (exakt 6 JSON-Outputs) schreiben.

### Phase 2: Expo Exact App (`app/` – Repo 2)

1. **Contract UI (`app.contract`):** Native UI ohne hardcoded Farben/Schriftgrößen ("zero tells"), damit UIKit (iOS), AppKit (macOS) und Material 3 (Android) nativ aussehen. Views für VPN-Status, Filterlisten-Verwaltung, Custom-Rules-Editor und Statistiken.

2. **Rust Data Seam (`app/logic/`):** Verwaltet Filterlisten und Custom Rules über Exacts SQLite-Storage (`app:/data/naeroguard.db`), lädt Listen herunter, ruft `naeroguard_core::compile_all()` auf und schreibt `dns_rules.bin` sowie `blocker_1..6.json` in den geteilten App-Container.

3. **Native Module Bridge (`app.json`):** Dünnes natives Modul (Swift/Kotlin) zum Steuern des VPN-Tunnels, Auslesen des App-Group-Pfads und Triggern von `SFContentBlockerManager.reloadContentBlocker`.

### Phase 3: System-Extensions (`apple-extensions/` & `android-extensions/` – Repos 3 & 4)

1. **Apple (`apple-extensions/`):**

- **6x Safari Content Blocker:** Lesen jeweils `blocker_1.json` bis `blocker_6.json` aus der App Group.

- **1x Safari Web Extension:** Popup-UI im Browser für Quick-Whitelist (schreibt in die App Group).

- **VPN (`NEPacketTunnelProvider`):** Fängt lokale DNS-UDP-Pakete (Port 53) ab, prüft Domains über die C-FFI (`ng_matcher_check`) im `mmap`-Speicher und blockiert oder forwardet.

2. **Android (`android-extensions/`):**

- **VPN (`VpnService`):** Lokales TUN-Interface, parst ausgehende IPv4/IPv6-UDP-DNS-Pakete, prüft Domains via JNI/C-FFI gegen `dns_rules.bin`.

---

## 5. Richtlinien für den Agenten

- **Kein App-JS/TS:** Schreibe keinerlei `app.ts` oder React/Vue-Code. Nutze ausschließlich `.contract` für die UI und Rust für die Daten- und Core-Logik.

- **Repo-Isolation beachten:** Hardcode niemals absolute Pfade oder interne Details über Repo-Grenzen hinweg. Nutze ausschließlich die definierte C-ABI/Rust-API und relative Pfade innerhalb der Umbrella-Struktur.
- **Exact Conventions:** Folge den Exact-Konventionen (`contract build` / `contract types` / `exact.mjs test`) und halte dich an `rules/RULES.md` des Exact-Checkouts.

- **Low-Memory & Safety:** Keine `.unwrap()`-Calls in FFI-Pfaden; sauberes Error-Handling via `thiserror`; minimale Dependencies in `core/`.
