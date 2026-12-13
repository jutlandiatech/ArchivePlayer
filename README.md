# ArchivePlayer

An open-source Android app for discovering, streaming and casting the audio and video hosted on the [Internet Archive](https://archive.org).

## License

Licensed under the [Apache License 2.0](LICENSE). ArchivePlayer is independent and not affiliated with the Internet Archive.

## Documentation

Open the [HTML handbook](docs/index.html), download the [full PDF handbook](docs/ArchivePlayer-Full-Handbook.pdf), or read the shorter [PDF summary](docs/ArchivePlayer-Documentation-Summary.pdf). Markdown sources start at the [documentation index](docs/README.md), [user guide](docs/USER_GUIDE.md), [architecture and UML](docs/ARCHITECTURE_UML.md), [data and integrations](docs/DATA_AND_INTEGRATIONS.md), and [maintenance guide](docs/MAINTENANCE.md).

## Requirements and verification

ArchivePlayer is developed specification-first: specifications are agreed before tests, and tests are written before the implementation they cover. All specifications live under [specs/](specs/README.md):

- [specs/SPECIFICATION.md](specs/SPECIFICATION.md) — authoritative requirements (R…), acceptance scenarios (A…), resolved points and decision log (D…).
- [specs/ui/UI_SHELL_SPEC.md](specs/ui/UI_SHELL_SPEC.md) — navigation shell, mini-player, theme toggle, flavour differences, element-ID contract.
- [specs/ui/UI_SETUP_SPEC.md](specs/ui/UI_SETUP_SPEC.md) — first-launch setup.
- [specs/ui/UI_SETTINGS_SPEC.md](specs/ui/UI_SETTINGS_SPEC.md) — Settings menu and detail screens.
- [specs/ui/UI_HOME_SPEC.md](specs/ui/UI_HOME_SPEC.md) — Home rows, cards and refresh (H01–H12). Approved 8 November 2026.
- [specs/ui/UI_SEARCH_SPEC.md](specs/ui/UI_SEARCH_SPEC.md) — search, suggestions, filters, sorts, browse and category pages (Q01–Q14). Approved 8 November 2026.
- [specs/ui/UI_ITEM_SPEC.md](specs/ui/UI_ITEM_SPEC.md) — item and collection pages, entry rows and menus (I01–I16). Approved 8 November 2026.
- [specs/ui/UI_PLAYER_SPEC.md](specs/ui/UI_PLAYER_SPEC.md) — mini and full player, sheets, queue, PiP, errors, full-screen video (P01–P25). Approved 8 November 2026.
- [specs/ui/UI_LIBRARY_SPEC.md](specs/ui/UI_LIBRARY_SPEC.md) — Library, playlists, likes, follows, downloads, history, share/import (L01–L17). Approved 8 November 2026.
- [specs/verification/ANDROID_FEASIBILITY.md](specs/verification/ANDROID_FEASIBILITY.md) — archive.org, Cast and Android findings and validation gates.
- [docs/ARCHITECTURE_UML.md](docs/ARCHITECTURE_UML.md) — implemented architecture, class models, search/playback sequences, download states and deployment.
- [specs/verification/TESTING.md](specs/verification/TESTING.md) — test strategy, traceability and how to run checks.
- [specs/verification/TDD_EVIDENCE.md](specs/verification/TDD_EVIDENCE.md) — recorded red→green runs (evidence files in `docs/tdd/`).
- [specs/verification/DEVELOPMENT_ENVIRONMENT.md](specs/verification/DEVELOPMENT_ENVIRONMENT.md) — observed build environment and toolchain.

Source version: `1.0.0` (version code `3`, declared in `app/build.gradle.kts`). Historical version 0.2.0 evidence records 377 tests (173 core, 103 Android UI in `full`, 101 in `foss`) on an API 36 emulator; see [specs/verification/TDD_EVIDENCE.md](specs/verification/TDD_EVIDENCE.md). These are recorded results, not a fresh run of this checkout. APKs for both flavours are in [dist/](dist/); their versions must be checked independently. Chromecast, SD cards, picture-in-picture, tablets and performance still need a check on real devices ([docs/GETTING_STARTED.md](docs/GETTING_STARTED.md#8-things-only-a-real-device-can-check)).

## Design

[design/](design/README.md) holds the interactive HTML mockup (open `design/archiveplayer-mockup.html` in any browser) and the "Signal A" logo masters.

## Build

New here? [docs/GETTING_STARTED.md](docs/GETTING_STARTED.md) lists what to install (Android Studio, SDK 37, emulator), how to clone, build both flavours, run the tests, and (optionally) work with an AI coding agent.

Ready-built APKs are in [dist/](dist/).

Open the project in Android Studio, or use the helper from a PowerShell terminal:

```powershell
.\tools\run-gradle.ps1 :core:test
.\tools\run-gradle.ps1 :core:build :app:assembleDebug :app:lintDebug
```

VS Code users can open [ArchivePlayer.code-workspace](ArchivePlayer.code-workspace) and use **Terminal → Run Task**.

## Code map

- `core/src/main/kotlin/com/jutlandiatech/archiveplayer/core` — pure Kotlin/JVM domain logic (no Android dependency): catalog model, query building, format selection, language normalization, filtering, playlist codec, recommendations, settings and download policies.
- `core/src/test/kotlin/...` — specification-linked JUnit tests, named after requirement/acceptance IDs.
- `app/src/main/java/com/jutlandiatech/archiveplayer/ui` — Compose screens, theme and stable element IDs.
- `app/src/main/java/com/jutlandiatech/archiveplayer/playback` — Media3 player, session and (in `full`) Cast integration.
- `app/src/main/java/com/jutlandiatech/archiveplayer/data` — archive.org client, library/settings persistence, downloads.
- `app/src/main/assets` — TextCatalog JSON (English, German, Danish), category map and adult-keyword list (generated by `tools/gen_*.py`).
- `app/src/full` / `app/src/foss` — flavour source sets (Cast only in `full`).
- `app/src/androidTest` — Compose UI tests by element ID, run against a local fixture server (no live archive.org).
- `design` — approved design references and logo masters.
- `site` — GitHub Pages: landing page, share page for playlist links (`site/p/`) and the published category map, deployed by `.github/workflows/pages.yml` (see [docs/APP_LINKS.md](docs/APP_LINKS.md)).
- `docs` — architecture and TDD evidence.
- `tools` — terminal and build helpers.
- `dist` — tested APKs and their SHA-256 checksums.
