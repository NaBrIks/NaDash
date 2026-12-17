# ADR_20261217_docs: Documentation Genres, Naming, and Bilingual Rules

[Русский](ADR_20261217_docs_genres-and-naming.ru.md)

Status: **accepted**

In the context of `NaDash` accumulating legacy `Doc/` scratch notes, unprefixed single-language guides in `docs/`, a mixed Russian/English `docs/verification.md` log, and a Russian `agents/code_style.ru.md` alongside English rules, we decided to adopt the **NaBrIks Documentation & ADR Standard** (lifespan-based folders and prefixes paired with bilingual `.md`/`.ru.md` files under `docs/`), so every document's role, date, subsystem zone, and maintenance obligation are explicit from its path and filename.

## Context

Previously, `NaDash` mixed several incompatible documentation patterns:
- `Doc/` held 14 legacy scratch notes and `.drawio.svg` diagrams carried over from `ESP32-BLETPMS-and-more`.
- `docs/` contained unprefixed English-only files (`architecture.md`, `dependencies.md`, `storage.md`, `antenna-test.md`), a Russian-only `ui-principles.md` containing personal local filesystem paths, a mixed-language `verification.md` log, and third-party license `.txt` files.
- `agents/` contained `code_style.ru.md` in Russian alongside `code_style.md`, while architectural decisions existed only implicitly in prose and `AGENTS.md`.
- Root README files used `Readme.md` / `Readme.ru.md` instead of `README.md` / `README.ru.md`.

Without genre prefixes, lifespan folders, and bilingual pairing, contributors and agents could not easily distinguish immutable historical verification snapshots or architectural decisions from living rules that must match current code.

## Decision

1. **Separate documentation by lifespan (genre) in both folder and prefix ([`agents/documentation.md`](../../agents/documentation.md)):**
   - `agents/*.md` — authoritative agent rules that must match current code (**English only**).
   - `docs/adr/ADR_YYYYMMDD_<zone>_<short-name>[.ru].md` — **immutable** Architectural Decision Records; superseded decisions get a new ADR and a single `Superseded by` pointer in the old record.
   - `docs/plans/PLAN_YYYYMMDD_<zone>_<short-name>[.ru].md` — mutable work plans carrying `in progress` / `closed` status.
   - `docs/ideas/IDEA_YYYYMMDD_<zone>_<short-name>[.ru].md` — early proposals, exploration notes, and preserved legacy research.
   - `docs/reviews/REVIEW_YYYYMMDD_<zone>_<short-name>[.ru].md` — **immutable** point-in-time verification snapshots and audits.
   - `docs/readme_<topic>[.ru].md` — living user and developer guides indexed in `docs/README[.ru].md`.
   - Third-party license `.txt` files reside in `LICENSES/` alongside `CC0-1.0.txt`.
   - Same-day collisions append `-2`, `-3`, etc. (`YYYYMMDD-2`) checked across `git log --all`.
2. **Closed `zone` vocabulary:** `app`, `ble`, `tpms`, `storage`, `wifi`, `web`, `ui`, `boards`, `build`, `docs`.
3. **Bilingual pairing under `docs/`:** Every document under `docs/` (`readme_`, `ADR_`, `PLAN_`, `IDEA_`, `REVIEW_`, `README`) exists as `<stem>.md` (English) and `<stem>.ru.md` (Russian) with mutual top language links.
4. **History preservation and public hygiene:** Tracked documents are renamed via `git mv` using their actual Git history dates, useful legacy notes from `Doc/` are preserved under `docs/ideas/`, `docs/images/`, and `docs/readme_dependencies*`, and personal local filesystem paths or private LAN addresses are removed from committed documentation.

## Consequences

- Agents and maintainers immediately distinguish immutable ADRs and hardware reviews from living guides and historical ideas.
- All human-facing documentation is accessible in both English and Russian, while `agents/` stays concise and English-only for LLM context efficiency.
- Retroactive ADRs (`ADR_20261029_storage_*`, `ADR_20261030_app_*`, `ADR_20261102_web_*`, `ADR_20261204_boards_*`) capture key architectural decisions with their actual historical dates.
- Trade-off: authors and agents must update both `.md` and `.ru.md` files together under `docs/` and check `git log --all` before choosing same-day date slots.

## Rejected Alternatives

- **Keep `Doc/` and unprefixed `docs/` filenames:** Rejected because mixed lifespans, languages, and ad-hoc filenames cause drift and conflict with the organization-wide NaBrIks standard.
- **Delete all `Doc/` notes without preserving protocol and exploration context:** Rejected because early TomTom/SmartTag/433 MHz and CBOR exploration records contain useful historical context that fits cleanly under `docs/ideas/` and `docs/images/`.
- **Keep Russian translations inside `agents/`:** Rejected because `agents/*.md` enters LLM prompts directly; human-facing Russian rules belong in `docs/readme_*.ru.md`.
