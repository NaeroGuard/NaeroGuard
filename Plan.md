# Architektur- & Implementierungsplan: NaeroGuard (Multi-Repo + Rust Core + Tauri v2 / Svelte 5)

## 1. Projektziel & Grundprinzipien

**NaeroGuard** ist ein plattformübergreifender, systemweiter Ad- und Tracker-Blocker für Apple-Plattformen (iOS, iPadOS, macOS, visionOS) und Android.

**Unterstützte Browser:**

- **Safari** (iOS, iPadOS, macOS, visionOS) – via 6× Safari Content Blocker + Safari Web Extension
- **Firefox** (Desktop & Android) – via WebExtension (Manifest V2 / `browser_specific_settings`) **Svelte 5** (Runes `$state`/`$derived`, TypeScript, Tailwind CSS, `shadcn-svelte` (`--preset b7TymihraM`))
- **Chrome & Chromium-basierte Browser** (Chrome, Edge, Brave, Vivaldi, Opera u. a.; Desktop & Android) – via WebExtension (Manifest V3, `declarativeNetRequest`) **Svelte 5** (Runes `$state`/`$derived`, TypeScript, Tailwind CSS, `shadcn-svelte` (`--preset b7TymihraM`))
- **Desktop-Browser allgemein:** Firefox und Chromium-basierte Browser auf macOS, Windows und Linux; Safari über die native macOS-App.

- **Multi-Repo + Umbrella-Workspace:** Jede Hauptkomponente liegt in einem eigenen Git-Repository und wird über ein zentrales Umbrella-Repository (via Git Submodules und `justfile`) orchestriert, sodass jede Komponente isoliert entwickelt und getestet werden kann.
- **App-Stack:** **Tauri v2** (Rust-Backend `src-tauri` für System-APIs, HTTP-Fetch, SQLite und Core-Kompilierung) kombiniert mit **Svelte 5** (Runes `$state`/`$derived`, TypeScript, Tailwind CSS, `shadcn-svelte` (`--preset b7TymihraM`)) für das reaktive Frontend.
- **Single Core:** Die gesamte Parsing-, Compiling- und Matching-Logik lebt in einer einzigen, zustandslosen Rust-Library (`naeroguard-core`), die direkt in `src-tauri` gelinkt und per C-ABI an die System-Extensions angebunden wird.
- **100 % Lokal & Offline:** Keine Cloud-Server. Die Haupt-App kompiliert Filterlisten vor; System-Extensions lesen diese hochoptimiert und autark.

---

## 2. Repository-Architektur (Umbrella-Repo + Sub-Repos)

```text
naeroguard/                     # [Repo 0: Umbrella / Meta-Repo] (.gitmodules, justfile, CI-Orchestrierung)
├── core/                       # [Repo 1: naeroguard-core] Eigenständige Rust-Library
│   ├── Cargo.toml
│   └── src/
│       ├── lib.rs              # Idiomatische Rust-API (für Tauri) & C-FFI Exports (für Extensions)
│       ├── splitter.rs         # Trennung von DNS-Regeln und Browser/Safari-Regeln
│       ├── compiler.rs         # Kompiliert DNS-Trie in kompaktes Binärformat
│       ├── matcher.rs          # Zero-Copy / mmap Reader für den Binär-Trie
│       └── safari.rs           # Konvertiert Browser-Regeln in 6 Safari-JSON-Chunks
├── app/                        # [Repo 2: naeroguard-app] Tauri v2 + Svelte 5 Projekt
│   ├── package.json            # Svelte 5, Vite, Tailwind CSS, @tauri-apps/api
│   ├── src/                    # Svelte 5 Frontend (Runes-basierte Views, Listen- & Rule-Editor)
│   └── src-tauri/              # Tauri Rust-Backend & Mobile Targets (gen/apple, gen/android)
│       ├── Cargo.toml          # Bindet `naeroguard-core` via path = "../../core" ein
│       └── src/
│           ├── lib.rs          # Tauri Commands (#[tauri::command]), SQLite-Persistenz, Updater
│           └── bridge.rs       # Tauri Mobile Plugins (Swift/Kotlin) für VPN-Steuerung & App-Groups
└── extensions/                 # Plattform-spezifische System-Extensions (dünne Wrapper)
    ├── apple/                  # [Repo 3: naeroguard-apple-extensions] System-Extensions für Apple
    │   ├── PacketTunnel/       # NEPacketTunnelProvider (VPN / lokaler DNS-Proxy via C-FFI)
    │   ├── SafariBlocker1..6/  # 6x ContentBlockerRequestHandler Extensions
    │   └── SafariWebExt/       # 1x Safari Web Extension (Popup UI & App-Group-Sync)
    ├── android/                # [Repo 4: naeroguard-android-extensions] System-Services für Android
    │   └── VpnService/         # Android VpnService (TUN-Interface -> JNI/C-FFI -> Rust Matcher)
    └── web/                    # [Repo 5: naeroguard-web-extension] WebExtension (MV3)
        ├── firefox/            # Firefox (Desktop & Android) – `browser_specific_settings`
        └── chromium/           # Chrome & Chromium-basierte Browser (Desktop & Android) – `declarativeNetRequest`

```

### Referenzierungs-Regeln zwischen den Repos

- **`app/src-tauri/Cargo.toml`** referenziert `naeroguard-core` über den relativen Pfad `path = "../../core"` (mit Git-Fallback für isolierte CI-Builds).

- **Native Extensions (`extensions/apple/` & `extensions/android/`)** binden `naeroguard-core` ausschließlich über die vorkompilierten Binär-Artefakte (`.xcframework` für Apple, `.so` + C-Header für Android) ein, die vom Umbrella-`justfile` in `core/target/dist/` exportiert werden.

- **Eigenständigkeit:** Jedes Sub-Repo besitzt eigene Tests (`cargo test`, `vitest`/Svelte-Checks) und lässt sich unabhängig bauen.

---

## 3. Spezifikation des Rust-Cores (`core/`)

### Aufgabe A: Rule-Splitting (`splitter.rs`)

Rohe AdGuard/uBlock-Filterlisten und Custom Rules einlesen und strikt in zwei Kategorien aufteilen, um redundantes Filtering zu vermeiden:

1. **DNS-Bucket:** Reine Domain-Blocker (z. B. `||ads.example.com^` sowie Exceptions `@@||whitelist.com^`). Werden in saubere Domains normalisiert.

2. **Browser-Bucket (Safari):** Kosmetische Filter (`##`, `#@#`, `#?#`) sowie pfad- und parameterbasierte Netzwerkregeln (alles mit `/`, `?` nach der Domain).

### Aufgabe B: Binär-Compiler & Memory-Mapped Matcher (`compiler.rs` & `matcher.rs`)

Um das harte **15-MB-RAM-Limit** der iOS `NetworkExtension` sicher einzuhalten:

- **Compiler (läuft in `src-tauri` der Main App):** Baut aus dem DNS-Bucket einen speichereffizienten Radix-Trie (oder FST) und serialisiert ihn in eine flache Binärdatei (`dns_rules.bin`).

- **Matcher (läuft in den VPN-Extensions):** Öffnet `dns_rules.bin` per `memmap2` (`mmap`) direkt vom Dateisystem, ohne den Baum in den Heap zu kopieren. Führt Domain-Lookups via Zeigerarithmetik in Mikrosekunden durch (`check_domain(domain: &str) -> Option<String>`).

### Aufgabe C: Safari-JSON-Compiler (`safari.rs`)

- Konvertiert ausschließlich den **Browser-Bucket** in das offizielle Apple Safari Content Blocker JSON-Format (`trigger` + `action`).

- Teilt das generierte JSON-Array gleichmäßig in **exakt 6 Dateien** (`blocker_1.json` bis `blocker_6.json`) auf, um Apples Regel-Limit pro Extension nicht zu sprengen.

### Aufgabe D: Schnittstellen (`lib.rs`)

1. **Idiomatische Rust-API** (für `app/src-tauri/`):

- `compile_all(raw_lists: &[String], custom_rules: &[String], output_dir: &Path) -> Result<CompileStats, CoreError>`

2. **Schlanke C-ABI (`extern "C"`)** (für `extensions/apple/` und `extensions/android/`):

- `ng_matcher_load(bin_path: *const c_char) -> *mut DnsMatcher`
- `ng_matcher_check(matcher: *const DnsMatcher, domain: *const c_char) -> bool`
- `ng_matcher_free(matcher: *mut DnsMatcher)`

---

## 4. Implementierungs-Phasen

### Phase 0: Umbrella-Repo & Submodule-Setup (`naeroguard/`)

1. `.gitmodules` und ein zentrales `justfile` aufsetzen, das alle Sub-Repos initialisiert, `core/` für alle Targets baut (`.xcframework` + Android `.so` via `cargo-ndk`) und die Artefakte exportiert.

### Phase 1: Rust-Core (`core/` – Repo 1)

1. `core/` als reine Rust-Library mit `memmap2`, `thiserror` und `cbindgen` (für automatische C-Header-Generierung) aufsetzen.

2. Vollständige Unit-Tests für `splitter`, `compiler`, `matcher` und `safari` (exakt 6 JSON-Outputs) schreiben.

### Phase 2: Tauri v2 + Svelte 5 App (`app/` – Repo 2)

1. **Tauri Backend (`src-tauri/`):**

- Verwaltet Filterlisten-URLs und Custom Rules in SQLite (`tauri-plugin-sql` oder `rusqlite`).
- Lädt Filterlisten asynchron via `reqwest` herunter, ruft `naeroguard_core::compile_all()` auf und schreibt `dns_rules.bin` sowie `blocker_1..6.json` direkt in den geteilten Container.

- Stellt Tauri Mobile Plugins (Swift/Kotlin) bereit, um den App-Group-Pfad auszulesen, den VPN-Status zu schalten und `SFContentBlockerManager.reloadContentBlocker` für alle 6 Safari-Extensions anzustoßen.

**Verwendete Tauri-v2-Plugins (installiert & verdrahtet):**

- [file-system](https://tauri.app/plugin/file-system/) – (`tauri-plugin-fs`) Lese-/Schreibzugriff auf den App-Container (kompilierte Blocklist-Dateien)
- [store](https://tauri.app/plugin/store/) – (`tauri-plugin-store`) Persistenz kleiner Daten (Filterlisten-URLs, Custom Rules)
- [persisted-scope](https://tauri.app/plugin/persisted-scope/) – (`tauri-plugin-persisted-scope`) merkt sich FS-Berechtigungs-Scope über Neustarts hinweg
- [os-info](https://tauri.app/plugin/os-info/) – (`tauri-plugin-os`) Geräte- und Betriebssystem-Infos
- [notification](https://tauri.app/plugin/notification/) – (`tauri-plugin-notification`) lokale Benachrichtigungen (z. B. „Liste aktualisiert")
- [logging](https://tauri.app/plugin/logging/) – (`tauri-plugin-log`) `log`-Kanal in Konsole/Datei
- [HTTP Client](https://tauri.app/plugin/http-client/) – (`tauri-plugin-http`) Make HTTP requests with the http plugin.
- [SQL](https://tauri.app/plugin/sql/) – (`tauri-plugin-sql`) Plugin providing an interface for the frontend to communicate with SQL databases through [sqlx](https://github.com/launchbadge/sqlx). It supports the SQLite, MySQL and PostgreSQL drivers, enabled by a Cargo feature.
- [clipboard](https://tauri.app/plugin/clipboard/) – (`tauri-plugin-clipboard-manager`) Zwischenablage (Regeln kopieren)
- [autostart](https://tauri.app/plugin/autostart/) – (`tauri-plugin-autostart`) mit System starten; **nur Desktop-T Targets**
- [biometric](https://tauri.app/plugin/biometric/) – (`tauri-plugin-biometric`) Face ID / Fingerabdruck; **nur iOS/Android**
- [haptics](https://tauri.app/plugin/haptics/) – (`tauri-plugin-haptics`) haptisches Feedback; **nur iOS/Android**

Platform-Gating: `biometric`/`haptics` sind in `Cargo.toml` unter `cfg(any(target_os = "android", target_os = "ios"))`, `autostart` unter `cfg(not(any(...)))` deklariert; die Capability-Dateien (`capabilities/{macos,linux,windows,ios,android}.json`) enthalten jeweils nur die Permissions des eigenen Targets.

2. **Svelte 5 Frontend (`src/`):**

- Nutzt konsequent Svelte 5 Runes (`$state`, `$derived`, `$effect`) und kommuniziert ausschließlich über typsichere `invoke()`-Calls mit `src-tauri`.
- Views: Dashboard (VPN-Toggle & Live-Statistiken), Filterlisten-Manager (Subscriptions hinzufügen/aktualisieren), Custom-Rules-Editor und Settings.
- **UI (App):** _Styling_ nach **AdGuard Home** – dunkles Dashboard, Sidebar-Navigation, große Stat-Karten, Tabellen/Zeilenlisten. _Funktionsumfang_ nach **AdGuard Home** (Dashboard mit Status-Statistiken, Filterlisten-Verwaltung, Abfrageprotokoll/Prüfer) und der **uBlock-Origin-Settings-Seite** (Filterlisten mit Aktiv-Toggle pro Liste, „My filters"-Regeltextarea, Whitelist-Bereich). Der uBlock-_Popup_-Stil bleibt ausschließlich dem Browser-Extension-Popup (Repo 5, `extensions/web/`) vorbehalten.

### Phase 3: System-Extensions (`extensions/apple/`, `extensions/android/` & `extensions/web/` – Repos 3, 4 & 5)

1. **Apple (`extensions/apple/`):**

- Werden in das von `tauri ios init` / `tauri build` generierte Xcode-Workspace integriert (über ein Post-Generate-Skript oder XcodeGen, damit sie bei Tauri-Rebuilds erhalten bleiben).
- **6x Safari Content Blocker:** Lesen jeweils `blocker_1.json` bis `blocker_6.json` aus der App Group.

- **1x Safari Web Extension:** Popup-UI im Browser für Quick-Whitelist (schreibt in die App Group).

- **VPN (`NEPacketTunnelProvider`):** Fängt lokale DNS-UDP-Pakete (Port 53) ab, prüft Domains über die C-FFI (`ng_matcher_check`) im `mmap`-Speicher und blockiert oder forwardet.

2. **Android (`extensions/android/`):**

- **VPN (`VpnService`):** Lokales TUN-Interface, parst ausgehende IPv4/IPv6-UDP-DNS-Pakete, prüft Domains via JNI/C-FFI gegen `dns_rules.bin`.

3. **Web (`extensions/web/`):**

- **Gemeinsame MV3-Basis:** Eine Manifest-V3-WebExtension, die die vom Core kompilierten Regeln (`blocker_1..6.json` bzw. `dns_rules.bin`-Export) als Filter-Rules einliest; Desktop (macOS, Windows, Linux) und Android.

- **Firefox (`firefox/`):** Lädt in Firefox (Desktop & Android); nutzt `browser_specific_settings`, `declarativeNetRequest` mit `declarativeNetRequestFeedback`/Session-Rules für Quick-Whitelist und optionale `webRequest`-Fallbacks.

- **Chromium (`chromium/`):** Lädt in Chrome & Chromium-basierte Browser (Edge, Brave, Vivaldi, Opera u. a.; Desktop & Android); nutzt `declarativeNetRequest` (Dynamic/Session-Rules) plus `chrome.storage`-Sync für Whitelist-Änderungen, die per Native Messaging / App-Group-Sync in die Main-App zurückfließen.

---

## 5. Richtlinien für den Agenten

- **Svelte 5 Idiome:** Verwende ausschließlich Svelte 5 Runes (`$state`, `$derived`, `$props`) – keine veralteten Svelte-4-Stores oder `export let`-Syntax.
- **Keine schwere Logik im Frontend:** Das Svelte-Frontend dient rein der Darstellung und Benutzerinteraktion. Alle HTTP-Downloads, Regex-Operationen und Dateizugriffe laufen in Rust (`src-tauri` bzw. `core`).
- **Repo-Isolation beachten:** Hardcode niemals absolute Pfade über Repo-Grenzen hinweg. Nutze ausschließlich die definierte C-ABI/Rust-API und relative Pfade innerhalb der Umbrella-Struktur.

- **Low-Memory & Safety:** Keine `.unwrap()`-Calls in FFI-Pfaden; sauberes Error-Handling via `thiserror`; minimale Dependencies in `core/`, damit die gelinkte Library in den iOS-Extensions unter dem 15-MB-Limit bleibt.
