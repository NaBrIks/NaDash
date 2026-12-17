# NaDash Documentation Layout

> **Authoritative (`STOP`):** If a change modifies behavior, contracts, or naming governed by this file, update the matching `agents/` specification in the same work before finishing.

NaDash follows the **NaBrIks Documentation & ADR Standard** (organizing documents by **lifespan / genre** rather than topic, with mandatory bilingual `.md` / `.ru.md` pairing under `docs/`).

The reasoning behind this layout lives in [`ADR_20261217_docs_genres-and-naming`](../docs/adr/ADR_20261217_docs_genres-and-naming.md).

## Folders and genres

| Path | Prefix | Language | Contents | Lifecycle |
|---|---|---|---|---|
| `agents/` | — | **English only** | Agent-facing rules: current architecture, UI constraints, C/C++ formatting, documentation rules | Must match current code; a mismatch is a bug |
| `docs/adr/` | `ADR_` | `.md` (EN) + `.ru.md` (RU) | Architectural decisions: context, decision, consequences, rejected alternatives | **Never edited** once accepted |
| `docs/plans/` | `PLAN_` | `.md` (EN) + `.ru.md` (RU) | Active or historical work plans with an explicit status line (`in progress` / `closed`) | Edited while active, marked `closed` when done |
| `docs/ideas/` | `IDEA_` | `.md` (EN) + `.ru.md` (RU) | Early proposals, protocol notes, and exploration records | Become a `PLAN_` / `ADR_` or are retired |
| `docs/reviews/` | `REVIEW_` | `.md` (EN) + `.ru.md` (RU) | Point-in-time verification snapshots and audits | **Never edited** once recorded |
| `docs/` | `readme_` | `.md` (EN) + `.ru.md` (RU) | Living user- and developer-facing guides (`README.md` / `README.ru.md` index) | Edited to stay accurate |
| `LICENSES/` | — | Text | Retained third-party license texts referenced by `LICENSES.md` and `PROVENANCE.md` | Updated only when third-party assets change |

## File naming format

Dated records (`docs/adr/`, `docs/plans/`, `docs/ideas/`, `docs/reviews/`) use:

```text
GENRE_YYYYMMDD_<zone>_<short-name>.md
GENRE_YYYYMMDD_<zone>_<short-name>.ru.md
```

- Same-day collision suffix: `YYYYMMDD-2`, `YYYYMMDD-3`, etc. Always check `git log --all` before choosing a date slot across branches.
- Two-to-four lowercase hyphenated words for `<short-name>`.
- Use `git mv` whenever renaming or moving tracked documentation so Git history survives.

## Closed `zone` list

Derived from `NaDash` subsystems and modules:

| Zone | Scope |
|---|---|
| `app` | `src/main.cpp`, `src/modules/application.hpp`, `composition_root`, `boot_service`, `diagnostic`, main owner task |
| `ble` | `src/modules/ble/`, `NaBTools` runtime integration, research/TomTom collectors, `signal` RSSI/antenna telemetry |
| `tpms` | `src/modules/tpms*`, `sensor_config.hpp`, driver catalog, discovery observations, pressure search probe, garage/wheel domain |
| `storage` | `src/modules/settings.*`, shared 4 MiB SPIFFS `/project` coordinator, two-slot `TPMSCFG1` settings, `tpms.diag.*` & `tpms.rssi.*` journals |
| `wifi` | `src/modules/wifi/`, `NaWFstore` integration, NVS `nawfstore` profiles, SoftAP/station policy, console commands |
| `web` | `src/modules/web/`, `NaWServer` HTTP/WS/SSE integration, auth header pipeline, lifecycle task, embedded SPA (`src/www/`) |
| `ui` | `src/modules/lcd/`, `src/ui/` (`project.json`, `project.cbor`, `appearance.cbor`, fonts), `NaCBORUIforLVGL` bindings, TechnicalShell UI standards |
| `boards` | `src/boards/` (`lcd7`, `lilygo`, `headless`, `s3-antenna`), `partitions*.csv`, `sdkconfig*`, hardware flashing/safety contracts |
| `build` | `platformio.ini`, `CMakeLists.txt`, `src/idf_component.yml`, `dependencies.lock`, `tools/`, `tests/`, `uncrustify.cfg`, `WebServerForDebug/` |
| `docs` | Documentation structure, bilingual rules, licenses & provenance |

A new zone is added only by updating this rule and the documentation ADR, never ad hoc.

## Rules that matter

1. **Never edit an accepted `ADR_` or a `REVIEW_`.** If a decision changes, create a new `ADR_` that supersedes the old one and add a single line in the old file pointing to the replacement (`Superseded by ADR_YYYYMMDD_<zone>_<short-name>.md`).
2. **Status lines** belong only in `ADR_` (`accepted` / `superseded by ...`) and `PLAN_` (`in progress` / `closed`). Do not invent statuses for other genres.
3. **Never use the word `DESIGN`** in filenames or document genres — separate intent (`ADR_`), current design reality (`agents/`, `readme_`), and work items (`PLAN_`).
4. **Bilingual `.md` / `.ru.md` pairing (`docs/`):**
   - English is `<stem>.md`; Russian is `<stem>.ru.md` with the **exact same base filename stem**.
   - Place mutual language cross-links at the top of both files (`<stem>.md` and `<stem>.ru.md`).
   - Update both language versions together and verify relative links when renaming.
5. **Agent rules stay English-only (`agents/`):** `agents/*.md` enters LLM prompts directly, so it stays in English. Human-facing Russian explanations belong in `docs/readme_<topic>.ru.md` paired with `docs/readme_<topic>.md`.
6. **Public repository hygiene:** Never include personal local filesystem paths, real device hardware IDs, LAN topology, or credentials in committed documentation, fixtures, or examples.
