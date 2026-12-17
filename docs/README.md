# NaDash Documentation

[Русский](README.ru.md) · [Main README](../README.md) · [Licenses](../LICENSES.md) · [Provenance](../PROVENANCE.md)

English documentation uses `<stem>.md`; Russian uses `<stem>.ru.md` with identical stems. See [`agents/documentation.md`](../agents/documentation.md) for genre and naming rules.

## Architecture & Guides (`readme_*`)

- **Current Architecture:** [EN](readme_architecture.md) · [RU](readme_architecture.ru.md)
- **Shared Filesystem & TPMS Settings:** [EN](readme_storage.md) · [RU](readme_storage.ru.md)
- **Build Dependencies & Developer Notes:** [EN](readme_dependencies.md) · [RU](readme_dependencies.ru.md)
- **TPMS Antenna Comparison (`s3-antenna`):** [EN](readme_antenna_test.md) · [RU](readme_antenna_test.ru.md)
- **Mandatory UI Principles:** [EN](readme_ui_principles.md) · [RU](readme_ui_principles.ru.md)
- **Source Code Style:** [EN](readme_code_style.md) · [RU](readme_code_style.ru.md)

## Architectural Decision Records (`adr/`)

Immutable decisions explaining *why* architectural choices were made:

- [`ADR_20261029_storage_shared-fs-settings`](adr/ADR_20261029_storage_shared-fs-settings.md) · [RU](adr/ADR_20261029_storage_shared-fs-settings.ru.md)
- [`ADR_20261030_app_sibling-libs-owner-loop`](adr/ADR_20261030_app_sibling-libs-owner-loop.md) · [RU](adr/ADR_20261030_app_sibling-libs-owner-loop.ru.md)
- [`ADR_20261102_web_lifecycle-memory-release`](adr/ADR_20261102_web_lifecycle-memory-release.md) · [RU](adr/ADR_20261102_web_lifecycle-memory-release.ru.md)
- [`ADR_20261204_boards_s3-antenna-ota-rssi`](adr/ADR_20261204_boards_s3-antenna-ota-rssi.md) · [RU](adr/ADR_20261204_boards_s3-antenna-ota-rssi.ru.md)
- [`ADR_20261217_docs_genres-and-naming`](adr/ADR_20261217_docs_genres-and-naming.md) · [RU](adr/ADR_20261217_docs_genres-and-naming.ru.md)

## Hardware & Integration Reviews (`reviews/`)

Immutable point-in-time verification snapshots:

- [`REVIEW_20261029_app_s3-lcd7-tpms-check`](reviews/REVIEW_20261029_app_s3-lcd7-tpms-check.md) · [RU](reviews/REVIEW_20261029_app_s3-lcd7-tpms-check.ru.md)
- [`REVIEW_20261030_ui_radio-lcd7-direct`](reviews/REVIEW_20261030_ui_radio-lcd7-direct.md) · [RU](reviews/REVIEW_20261030_ui_radio-lcd7-direct.ru.md)
- [`REVIEW_20261030-2_wifi_nawfstore-integration`](reviews/REVIEW_20261030-2_wifi_nawfstore-integration.md) · [RU](reviews/REVIEW_20261030-2_wifi_nawfstore-integration.ru.md)
- [`REVIEW_20261102_web_tcp-recovery-lifecycle`](reviews/REVIEW_20261102_web_tcp-recovery-lifecycle.md) · [RU](reviews/REVIEW_20261102_web_tcp-recovery-lifecycle.ru.md)

## Ideas & Preserved Legacy Notes (`ideas/`, `images/`)

- [`IDEA_20261030_tpms_rf433-smarttag-research`](ideas/IDEA_20261030_tpms_rf433-smarttag-research.md) · [RU](ideas/IDEA_20261030_tpms_rf433-smarttag-research.ru.md)
- [`IDEA_20261030_ble_espidf-scanning-notes`](ideas/IDEA_20261030_ble_espidf-scanning-notes.md) · [RU](ideas/IDEA_20261030_ble_espidf-scanning-notes.ru.md)
- [`IDEA_20261030_web_cbor-embedded-scripting`](ideas/IDEA_20261030_web_cbor-embedded-scripting.md) · [RU](ideas/IDEA_20261030_web_cbor-embedded-scripting.ru.md)
- Legacy diagrams: [`legacy-ble-flow.drawio.svg`](images/legacy-ble-flow.drawio.svg) · [`legacy-web-draft.drawio.svg`](images/legacy-web-draft.drawio.svg)

## Agent Rules (`agents/`, English-only)

- [documentation.md](../agents/documentation.md) · [architecture.md](../agents/architecture.md) · [ui-principles.md](../agents/ui-principles.md) · [code_style.md](../agents/code_style.md)
