# Architektur- & Implementierungsplan: NaeroGuard (Rust + Expo Exact)

## 1. Projektziel & Grundprinzipien

**NaeroGuard** ist ein plattformübergreifender, systemweiter Ad- und Tracker-Blocker für Apple-Plattformen (iOS, iPadOS, macOS, visionOS) und Android.

- **UI-Framework:** [Expo Exact](https://github.com/expo/exact) (`app.contract` für deklarative, native UI auf UIKit, AppKit und Android Material 3)[cite: 3].
- **Zero App-JS/TS:** Die App-Logik und Datenanbindung laufen über eine native **Rust Data Crate** direkt an Exacts Data-Seam (keine TypeScript/Hermes-Runtime in der App)[cite: 3]. _(Hinweis: Bun wird nur lokal auf dem Entwicklungsrechner für die Exact-CLI/Build-Skripte genutzt)[cite: 3]._
- **Single Core:** Die gesamte Parsing-, Compiling- und Matching-Logik lebt in einer einzigen, zustandslosen Rust-Library (`naeroguard-core`)[cite: 4].
- **100 % Lokal & Offline:** Keine Cloud-Server[cite: 4]. Die Haupt-App kompiliert Filterlisten vor; System-Extensions lesen diese hochoptimiert und autark[cite: 4].

---

## 2. Repository-Struktur (Monorepo)

```text
naeroguard/
├── core/                       # Gemeinsame Rust-Bibliothek (naeroguard-core)
│   ├── Cargo.toml
│   └── src/
│       ├── lib.rs              # Rust-API & C-FFI Exports (für Extensions & Exact)
│       ├── splitter.rs         # Trennung von DNS-Regeln und Browser/Safari-Regeln
│       ├── compiler.rs         # Kompiliert DNS-Trie in kompaktes Binärformat
│       ├── matcher.rs          # Zero-Copy / mmap Reader für den Binär-Trie
│       └── safari.rs           # Konvertiert Browser-Regeln in 6 Safari-JSON-Chunks
├── app/                        # Expo Exact Projekt (UI & Data Seam)
│   ├── app.json                # Exact Manifest (Permissions, Native Modules, Hosts)
│   ├── app.contract            # Deklarative UI (Listen, Custom Rules, Status, Settings)
│   ├── app.test.contract       # Deterministische UI- & Integrationstests
│   ├── logic/                  # Rust Data Crate für Exact (bindet `core/` ein, SQLite-Storage)
│   └── .exact/shells/          # Generierte native Host-Projekte (Apple & Android)
└── extensions/                 # Plattform-spezifische System-Extensions (dünne Wrapper)
    ├── apple/
    │   ├── PacketTunnel/       # NEPacketTunnelProvider (VPN / lokaler DNS-Proxy via C-FFI)
    │   ├── SafariBlocker1..6/  # 6x ContentBlockerRequestHandler Extensions
    │   └── SafariWebExt/       # 1x Safari Web Extension (Popup UI & App-Group-Sync)
    └── android/
        └── VpnService/         # Android VpnService (TUN-Interface -> JNI/C-FFI -> Rust Matcher)

```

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

1. **Idiomatische Rust-API** (für die Exact Data Crate in `app/logic/`):

- `compile_all(raw_lists: &[String], custom_rules: &[String], output_dir: &Path) -> Result<CompileStats, CoreError>`

2. **Schlanke C-ABI (`extern "C"`)** (für die minimalen iOS/Android VPN-Extensions ohne schweren Runtime-Overhead):

- `ng_matcher_load(bin_path: *const c_char) -> *mut DnsMatcher`
- `ng_matcher_check(matcher: *const DnsMatcher, domain: *const c_char) -> bool`
- `ng_matcher_free(matcher: *mut DnsMatcher)`

---

## 4. Plattform- & UI-Implementierung

### Phase 1: Rust-Core (`core/`)

1. `core/` als reine Rust-Library mit `memmap2` und `thiserror` aufsetzen.

2. Unit-Tests für `splitter`, `compiler`, `matcher` (inkl. Subdomain-Matching und Whitelisting) und `safari` (exakt 6 JSON-Outputs) implementieren.

### Phase 2: Expo Exact App (`app/`)

1. **Contract UI (`app.contract`):**

- Native UI ohne hardcoded Farben/Schriftgrößen ("zero tells"), damit UIKit (iOS), AppKit (macOS) und Material 3 (Android) nativ aussehen.

- Views für: VPN-Status-Toggle, Filterlisten-Verwaltung (URLs hinzufügen/aktivieren), Custom-Rules-Editor und Kompilierungs-Statistiken.

2. **Rust Data Seam (`app/logic/`):**

- Verwaltet Filterlisten-Abonnements und Custom Rules über Exacts SQLite-Storage (`app:/data/naeroguard.db`).

- Lädt Filterlisten per HTTP, ruft `naeroguard_core::compile_all()` auf und schreibt `dns_rules.bin` sowie `blocker_1..6.json` direkt in den geteilten Speicherpfad (App Group auf Apple, interner App-Ordner auf Android).

3. **Native Module Bridge (`app.json`):**

- Dünnes natives Modul in Swift/Kotlin, um den VPN-Tunnel zu starten/stoppen, den App-Group-Pfad an Rust zu übergeben und `SFContentBlockerManager.reloadContentBlocker` für alle 6 Safari-Extensions anzustoßen.

### Phase 3: System-Extensions (`extensions/`)

1. **Apple (`apple/`):**

- **6x Safari Content Blocker:** Minimale Swift-Handler, die jeweils `blocker_1.json` bis `blocker_6.json` aus der App Group laden.

- **1x Safari Web Extension:** Popup-UI im Browser für Quick-Whitelist der aktuellen Domain (schreibt in die App Group).

- **VPN (`NEPacketTunnelProvider`):** Fängt lokale DNS-UDP-Pakete (Port 53) ab, extrahiert die QNAME-Domain, prüft sie über die C-FFI (`ng_matcher_check`) im `mmap`-Speicher und antwortet bei Treffer mit `0.0.0.0` / `NXDOMAIN` (oder leitet saubere Queries an den Upstream-DNS weiter).

2. **Android (`android/`):**

- **VPN (`VpnService`):** Erstellt ein lokales TUN-Interface, parst ausgehende IPv4/IPv6-UDP-DNS-Pakete, prüft Domains via JNI/C-FFI gegen `dns_rules.bin` und blockiert oder forwardet die Pakete.

---

## 5. Richtlinien für den Agenten

- **Kein App-JS/TS:** Schreibe keinerlei `app.ts` oder React/Vue-Code. Nutze ausschließlich `.contract` für die UI und Rust für die Daten- und Core-Logik.

- **Exact Conventions:** Folge den Exact-Konventionen (`contract build` / `contract types` / `exact.mjs test`) und halte dich an `rules/RULES.md` des Exact-Checkouts.

- **Low-Memory & Safety:** Keine `.unwrap()`-Calls in FFI-Pfaden; sauberes Error-Handling via `thiserror`; minimale Dependencies in `core/`, damit die gelinkte `.xcframework`/`.so`-Library in den Extensions winzig bleibt.

```

```
