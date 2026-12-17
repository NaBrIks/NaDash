# NaDash Current Architecture

> **Authoritative (`STOP`):** Must accurately reflect the implemented codebase in `src/` and `tools/`. See [`readme_architecture.md`](../docs/readme_architecture.md) and [`readme_storage.md`](../docs/readme_storage.md) for detailed human-facing guides.

## Sibling Library Boundaries (No Local Copies)

- **NaBTools** (`nabtools` in `src/idf_component.yml`): Bluetooth GAP runtime (`NaBTools::runtime`), research collector, and TomTom TPMS packet parsing. Never restore a local Bluetooth stack or legacy driver copy.
- **NaCBORUIforLVGL** (`nacboruiforlvgl` in `src/idf_component.yml`): CBOR UI executor, `DataRegistry`, actions, and shared Appearance schemes. Product screens/styles live in `src/ui/project.json` and are compiled to `src/ui/project.cbor` and `src/ui/appearance.cbor` via `node tools/encode-screen.mjs`.
- **NaWServer** (`nawserver` in `src/idf_component.yml`): Portable HTTP, WebSocket, and SSE server. Protected routes install Basic authentication in `makeHeaderChain` header pipelines (authorizing before body admission).
- **NaWFstore** (sibling checkout or `NAWFSTORE_COMPONENT_DIR` in `CMakeLists.txt`): Portable Wi-Fi profile manager and NVS (`nawfstore` namespace, `cfg0`/`cfg1`, `NWF1` codec, max 5 added profiles, up to 8 retained).

## Concurrency & Ownership Model

- **Single application/UI owner task (`src/modules/composition_root.cpp`, `application::State`):** Polls `NaBTools` BLE engine, copies committed settings when revision changes, polls `boot_service`, `signal`, and `wifi_poll`, updates `dashboard_update`/`dashboard_poll` (LVGL), and publishes `web` snapshots.
- **Strict thread boundary:** SDK Wi-Fi/GAP callbacks and HTTP handlers never borrow mutable `application::State` or LVGL objects. HTTP reads owned mutex-protected snapshots and submits bounded commands (`submit_command`, max 4 queued, 4096 bytes each) or search flags.
- **Dedicated storage worker (`src/modules/settings.cpp`):** Serializes all SPIFFS `/project` reads/writes under a single filesystem mutex while maintaining at least **1 MiB** free-space reserve:
  - `tpms.cfg.0` / `tpms.cfg.1`: Two-slot `TPMSCFG1` settings (max 32 KiB JSON, uint64 generation = `revision + 1`, CRC32, fsync/close + readback before publishing). Schema v2 enforces immutable sensor identities (`known.put` rejected; `known.bind` requires an observed `discoveryId`).
  - `tpms.diag.0` / `tpms.diag.1`: Bounded 6-hour trip logs (2 × 128 KiB, 32-record queue).
  - `tpms.rssi.0`–`.3`: Rotating antenna-test JSONL journal (4 × 256 KiB, 128-record queue, 1 s flush batches, SNTP `clock-anchor` linking monotonic ms to UTC Unix ms).
- **Notification-driven web lifecycle task (`src/modules/web/web.cpp`):** Reconciles manual `wifi web on`/`off` override with `web_network_enabled` bits (station, SoftAP, future Ethernet). When all network bits are off, publication quiesces before stopping SSE, HTTP/WS, and transport, releasing TCP buffers and snapshots.

## Board Profiles & Hardware Safety

- `CMakeLists.txt` and `src/CMakeLists.txt` select board adapters via `APP_BOARD` (`lcd7`, `lilygo`, `headless`) and `APP_S3_N16R8`:
  - `s3-lcd7` (800×480): LVGL `DIRECT` rendering with two full RGB565 buffers, 16-line bounce buffers, and RGB completion/VSYNC wait before buffer reuse.
  - `lilygo-t-display-s3` (320×170): Compact CBOR shell/pages (`*-small`), DMA-synchronized ST7789 flushing.
  - `s3-headless` (8 MiB): No LVGL objects created (`boards/headless.cpp`).
  - `s3-antenna` (16 MiB N16R8): Uses `partitions.s3-ota.csv` (NaBootloader `service` factory at `0x10000`, `firmware` OTA0 at `0x210000`), `tools/service-upload-guard.py` (blocks `pio run -t upload` so the factory service is not overwritten), GPIO48 RGB status/packet flash, and `boot_service` OTA confirmation gated only on BLE `scanning` + writable `/project`.
- **Hardware preservation:** Always identify chip/MAC and partition table before flashing. Never auto-format `/project` on mount failure, erase NVS `0x9000`, or delete foreign UI catalog files (`catalog.0/.1`, `[01][st]NNN.cbor`).

## Key Architectural ADRs

- Shared 4 MiB FS & two-slot TPMS settings: [`ADR_20261029_storage_shared-fs-settings`](../docs/adr/ADR_20261029_storage_shared-fs-settings.md)
- Sibling library composition & single owner loop: [`ADR_20261030_app_sibling-libs-owner-loop`](../docs/adr/ADR_20261030_app_sibling-libs-owner-loop.md)
- Web lifecycle & TCP memory release: [`ADR_20261102_web_lifecycle-memory-release`](../docs/adr/ADR_20261102_web_lifecycle-memory-release.md)
- `s3-antenna` OTA layout, upload guard & RSSI journal: [`ADR_20261204_boards_s3-antenna-ota-rssi`](../docs/adr/ADR_20261204_boards_s3-antenna-ota-rssi.md)
- Documentation genres, naming & bilingual rules: [`ADR_20261217_docs_genres-and-naming`](../docs/adr/ADR_20261217_docs_genres-and-naming.md)
