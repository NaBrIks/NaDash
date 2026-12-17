# ADR_20261030_app: Sibling Library Composition and Single Owner Loop

[Русский](ADR_20261030_app_sibling-libs-owner-loop.ru.md)

Status: **accepted**

In the context of transitioning `NaDash` (formerly `ESP32-BLETPMS-and-more`) from monolithic local components to public reusable **NaBrIks** libraries (`NaBTools`, `NaCBORUIforLVGL`, `NaWServer`, `NaWFstore`), we decided to remove all vendored library copies from the application, fetch them as external dependencies, and coordinate Bluetooth, settings snapshots, DataRegistry, and LVGL inside a single serialized owner task, so application policy stays cleanly separated from library runtimes without lock contention across LVGL and BLE state.

## Context

Earlier application snapshots mixed Bluetooth SIG tables, custom HTTP/WebSocket handlers, Wi-Fi storage, and hand-coded LVGL screens inside one repository. Extracting `NaBTools`, `NaCBORUIforLVGL`, `NaWServer`, and `NaWFstore` as independent public repositories required strict dependency boundaries and clear thread ownership across asynchronous BLE/Wi-Fi/HTTP callbacks and LVGL rendering.

## Decision

1. **No local library copies:** `NaBTools`, `NaCBORUIforLVGL`, and `NaWServer` are pinned by commit in `src/idf_component.yml` (`dependencies.lock`), and `NaWFstore` is linked as an external component (`NAWFSTORE_COMPONENT_DIR`). Local `lib/` library clones and legacy compatibility wrappers are prohibited.
2. **Single application/UI owner loop (`src/modules/composition_root.cpp`):** One FreeRTOS task owns `application::State`, polls `NaBTools::runtime`, applies committed `Settings` snapshots on revision change, drives `dashboard_update`/`dashboard_poll` (LVGL), and publishes read-only `web` snapshots.
3. **Bounded boundary queues:** GAP callbacks, Wi-Fi events, HTTP handlers, and CBOR UI actions never mutate `application::State` or LVGL objects directly; they submit bounded commands or read mutex-protected snapshots.
4. **Declarative CBOR UI (`src/ui/project.json`):** Product screens, bindings, and styles are authored as `NaCBORUIforLVGL` JSON documents compiled to `project.cbor` and `appearance.cbor` via `tools/encode-screen.mjs`, reusing shared Appearance roles with product-specific Night red-on-black tokens (`tools/native-appearance.mjs`).
5. **CMake-selected board adapters (`src/boards/`):** Common runtime modules remain display- and GPIO-agnostic; `APP_BOARD` (`lcd7`, `lilygo`, `headless`) selects board initialization, LCD7 `DIRECT` dual-buffering, or headless stubs at build time.

## Consequences

- Each public library can evolve and be tested independently with zero back-references to `NaDash`.
- LVGL and BLE state require no complex fine-grained locking inside UI rendering.
- Trade-off: regenerating CBOR/UI assets requires provisioning `managed_components/nacboruiforlvgl` and installing its Node codec dependencies (`npm ci --ignore-scripts`).

## Rejected Alternatives

- **Keep local forks of BT/web/UI code under `lib/`:** Rejected because bug fixes diverge across projects and violate NaBrIks public library isolation.
- **Hand-code LVGL widgets and per-label C++ event handlers:** Rejected in favor of declarative CBOR projects that share tooling and live Appearance switching.
- **Mutate `application::State` directly from HTTP or GAP callbacks:** Rejected due to race conditions with LVGL rendering and storage transactions.
