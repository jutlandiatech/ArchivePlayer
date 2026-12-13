# ArchivePlayer Specifications

Authoritative specification-first documentation for ArchivePlayer. Specifications are agreed before tests, and tests are written before the implementation they cover.

## Directory layout

### Master specification

| Document | Scope |
|---|---|
| [SPECIFICATION.md](SPECIFICATION.md) | Authoritative requirements (`R…`), acceptance scenarios (`A…`), resolved points, and decision log (`D…`). |

### UI contracts (`specs/ui/`)

| Document | IDs | Scope |
|---|---|---|
| [UI_SHELL_SPEC.md](ui/UI_SHELL_SPEC.md) | — | Navigation shell, mini-player, theme & theme toggle, flavour differences (`full`/`foss`), element-ID conventions. |
| [UI_SETUP_SPEC.md](ui/UI_SETUP_SPEC.md) | — | First-launch setup (UI language, content languages, adult-content default). |
| [UI_HOME_SPEC.md](ui/UI_HOME_SPEC.md) | `H01–H12` | Home rows, cards, and refresh behaviour. |
| [UI_SEARCH_SPEC.md](ui/UI_SEARCH_SPEC.md) | `Q01–Q14` | Search, suggestions, filters, sorts, browse, and category pages. |
| [UI_ITEM_SPEC.md](ui/UI_ITEM_SPEC.md) | `I01–I16` | Item and collection pages, entry rows, and menus. |
| [UI_PLAYER_SPEC.md](ui/UI_PLAYER_SPEC.md) | `P01–P25` | Mini and full player, sheets, queue, PiP, errors, and full-screen video. |
| [UI_LIBRARY_SPEC.md](ui/UI_LIBRARY_SPEC.md) | `L01–L17` | Library, playlists, likes, follows, downloads, history, and share/import. |
| [UI_SETTINGS_SPEC.md](ui/UI_SETTINGS_SPEC.md) | `S01–S06` | Settings menu, detail screens, and storage/downloads management. |

### Verification & environment (`specs/verification/`)

| Document | Scope |
|---|---|
| [TESTING.md](verification/TESTING.md) | Test strategy, requirement-to-test traceability, and commands to run checks. |
| [TDD_EVIDENCE.md](verification/TDD_EVIDENCE.md) | Recorded red→green runs (machine-readable JSON in [`docs/tdd/`](../docs/tdd/README.md)). |
| [ANDROID_FEASIBILITY.md](verification/ANDROID_FEASIBILITY.md) | archive.org, Google Cast, and Android platform findings and validation gates. |
| [DEVELOPMENT_ENVIRONMENT.md](verification/DEVELOPMENT_ENVIRONMENT.md) | Observed build environment, SDK/JDK toolchain, and emulator notes. |

### Change proposals (`specs/proposals/`)

| Document | Scope |
|---|---|
| [2026-11-13-fullscreen-search-cast.md](proposals/2026-11-13-fullscreen-search-cast.md) | Proposal for full-screen video, archive.org website search, and Cast fixes (v0.2.0). |

## Maintaining and expanding specs

1. **Draft a proposal** under `specs/proposals/YYYY-MM-DD-<topic>.md` for non-trivial new features or behavioural changes.
2. **Update the contract** in [SPECIFICATION.md](SPECIFICATION.md) (new/revised `R…`/`A…` IDs and a `D…` decision-log entry) and the matching file in `specs/ui/` (including any new stable element IDs).
3. **Write failing tests first** named after the requirement or scenario ID, and record traceability in [TESTING.md](verification/TESTING.md).
4. **Implement and record evidence** in [TDD_EVIDENCE.md](verification/TDD_EVIDENCE.md) via `tools/record-tdd-evidence.py`.
5. **Regenerate the offline HTML handbook** from the repository root with `node tools/build-docs.cjs` (see [docs/README.md](../docs/README.md)).
