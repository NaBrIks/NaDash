# Документация NaDash

[English](README.md) · [Главный README](../README.ru.md) · [Лицензии](../LICENSES.md) · [Происхождение исходников](../PROVENANCE.md)

Английская и русская версии документа имеют общее базовое имя: `<stem>.md` (EN) и `<stem>.ru.md` (RU). Правила жанров и именования — в [`agents/documentation.md`](../agents/documentation.md).

## Архитектура и руководства (`readme_*`)

- **Текущая архитектура:** [RU](readme_architecture.ru.md) · [EN](readme_architecture.md)
- **Общая ФС и настройки TPMS:** [RU](readme_storage.ru.md) · [EN](readme_storage.md)
- **Зависимости сборки и заметки разработчика:** [RU](readme_dependencies.ru.md) · [EN](readme_dependencies.md)
- **Сравнение антенн TPMS (`s3-antenna`):** [RU](readme_antenna_test.ru.md) · [EN](readme_antenna_test.md)
- **Обязательные принципы интерфейса:** [RU](readme_ui_principles.ru.md) · [EN](readme_ui_principles.md)
- **Стиль исходного кода:** [RU](readme_code_style.ru.md) · [EN](readme_code_style.md)

## Архитектурные решения (`adr/`)

Неизменяемые записи о принятых решениях и отвергнутых альтернативах:

- [`ADR_20261029_storage_shared-fs-settings`](adr/ADR_20261029_storage_shared-fs-settings.ru.md) · [EN](adr/ADR_20261029_storage_shared-fs-settings.md)
- [`ADR_20261030_app_sibling-libs-owner-loop`](adr/ADR_20261030_app_sibling-libs-owner-loop.ru.md) · [EN](adr/ADR_20261030_app_sibling-libs-owner-loop.md)
- [`ADR_20261102_web_lifecycle-memory-release`](adr/ADR_20261102_web_lifecycle-memory-release.ru.md) · [EN](adr/ADR_20261102_web_lifecycle-memory-release.md)
- [`ADR_20261204_boards_s3-antenna-ota-rssi`](adr/ADR_20261204_boards_s3-antenna-ota-rssi.ru.md) · [EN](adr/ADR_20261204_boards_s3-antenna-ota-rssi.md)
- [`ADR_20261217_docs_genres-and-naming`](adr/ADR_20261217_docs_genres-and-naming.ru.md) · [EN](adr/ADR_20261217_docs_genres-and-naming.md)

## Аппаратные и интеграционные проверки (`reviews/`)

Неизменяемые датированные срезы проверок:

- [`REVIEW_20261029_app_s3-lcd7-tpms-check`](reviews/REVIEW_20261029_app_s3-lcd7-tpms-check.ru.md) · [EN](reviews/REVIEW_20261029_app_s3-lcd7-tpms-check.md)
- [`REVIEW_20261030_ui_radio-lcd7-direct`](reviews/REVIEW_20261030_ui_radio-lcd7-direct.ru.md) · [EN](reviews/REVIEW_20261030_ui_radio-lcd7-direct.md)
- [`REVIEW_20261030-2_wifi_nawfstore-integration`](reviews/REVIEW_20261030-2_wifi_nawfstore-integration.ru.md) · [EN](reviews/REVIEW_20261030-2_wifi_nawfstore-integration.md)
- [`REVIEW_20261102_web_tcp-recovery-lifecycle`](reviews/REVIEW_20261102_web_tcp-recovery-lifecycle.ru.md) · [EN](reviews/REVIEW_20261102_web_tcp-recovery-lifecycle.md)

## Идеи и сохранённые исторические заметки (`ideas/`, `images/`)

- [`IDEA_20261030_tpms_rf433-smarttag-research`](ideas/IDEA_20261030_tpms_rf433-smarttag-research.ru.md) · [EN](ideas/IDEA_20261030_tpms_rf433-smarttag-research.md)
- [`IDEA_20261030_ble_espidf-scanning-notes`](ideas/IDEA_20261030_ble_espidf-scanning-notes.ru.md) · [EN](ideas/IDEA_20261030_ble_espidf-scanning-notes.md)
- [`IDEA_20261030_web_cbor-embedded-scripting`](ideas/IDEA_20261030_web_cbor-embedded-scripting.ru.md) · [EN](ideas/IDEA_20261030_web_cbor-embedded-scripting.md)
- Исторические схемы: [`legacy-ble-flow.drawio.svg`](images/legacy-ble-flow.drawio.svg) · [`legacy-web-draft.drawio.svg`](images/legacy-web-draft.drawio.svg)

## Правила для агентов (`agents/`, только EN)

- [documentation.md](../agents/documentation.md) · [architecture.md](../agents/architecture.md) · [ui-principles.md](../agents/ui-principles.md) · [code_style.md](../agents/code_style.md)
