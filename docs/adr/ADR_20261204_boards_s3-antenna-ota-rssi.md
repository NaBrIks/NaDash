# ADR_20261204_boards: s3-antenna Headless Profile, NaBootloader OTA, and RSSI Journal

[Русский](ADR_20261204_boards_s3-antenna-ota-rssi.ru.md)

Status: **accepted**

In the context of comparing external-antenna ESP32-S3 DevKitC N16R8 reception in road tests without losing over-the-air updates or shared storage, we decided to add the `s3-antenna` headless profile on NaBootloader's service/OTA partition map with an upload guard against PlatformIO factory overwrites, gate OTA health confirmation solely on BLE scanning and writable storage, and record every parsed TomTom report in a rotating JSONL journal (`tpms.rssi.0`–`.3`) anchored to SNTP wall time.

## Context

Evaluating external antennas requires an unencumbered headless receiver that can be updated via Wi-Fi in the vehicle (even over a phone hotspot), confirms boot health without requiring live internet or NTP, indicates state via GPIO48 WS2812 RGB, and preserves every received TomTom packet with RSSI and timestamps across reboots without disturbing the 4 MiB shared storage reserve.

## Decision

1. **`s3-antenna` profile (`platformio.ini`, `partitions.s3-ota.csv`):** Targets ESP32-S3 DevKitC N16R8 (16 MiB flash, 8 MiB octal PSRAM, verified GPIO48 WS2812) using NaBootloader layout (`service` factory 2 MiB at `0x10000`, `firmware` OTA0 5 MiB at `0x210000`, `otadata` 8 KiB at `0x710000`, NVS at `0x9000`, `/project` SPIFFS 4 MiB at `0xC00000`).
2. **Upload guard (`tools/service-upload-guard.py`):** Blocks ordinary `pio run -t upload` on `s3-antenna` so the factory `service` partition is never overwritten; firmware updates use NaBootloader's `/bootloader` route (triggered from Settings or `POST /api/bootloader` / `wifi web bootloader`).
3. **Offline-safe OTA confirmation (`src/modules/boot_service.cpp`):** Pending OTA boots confirm once BLE reaches `scanning` and `/project` is writable. Wi-Fi and NTP availability do not gate confirmation, preserving offline vehicle use; unconfirmed resets roll back to `service`.
4. **Rotating `tpms.rssi.0`–`.3` JSONL journal (`src/modules/signal.cpp`):** Queues every valid TomTom advertising report (128-record queue, 1 s flush batches on the storage worker, 4 × 256 KiB rotating files, no 6-hour cutoff) alongside a free-text **Run** label and per-run RAM RSSI statistics. SNTP `clock-anchor` records bind monotonic milliseconds to UTC Unix milliseconds (`unixMs`) after actual SNTP sync without trusting unverified RTC retention.
5. **Visual feedback (`src/boards/headless.cpp`):** 25% brightness status LED (blue = waiting Wi-Fi, amber = waiting time, green = time valid, red = storage unavailable) with a 100% white 100 ms flash on parsed TomTom reports from known registered sensors.

## Consequences

- Antenna experiments can be updated wirelessly in the field and retain settings and logs across updates.
- Every packet's monotonic time can be mapped to wall time retroactively within a boot once SNTP synchronizes (`signal.syncCount`).
- Trade-off: abrupt power loss can leave up to one 1-second batch un-flushed or the final JSONL line incomplete.

## Rejected Alternatives

- **Flash `s3-antenna` directly to `0x10000` like `s3-lcd7`:** Rejected because it overwrites NaBootloader's recovery `service` partition.
- **Require Wi-Fi and NTP before confirming OTA rollback:** Rejected because vehicle drives often operate offline without internet access.
- **Reuse `tpms.diag.*` for antenna RSSI logs:** Rejected because `tpms.diag.*` enforces a 6-hour deadline and per-second rate limits that would discard burst/RSSI comparisons.
