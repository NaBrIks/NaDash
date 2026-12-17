# REVIEW_20261029_app: S3 LCD7, TPMS Schema v2, and Web/CBOR Verification

[Русский](REVIEW_20261029_app_s3-lcd7-tpms-check.ru.md)

Point-in-time hardware and host verification snapshot recorded on 2026-10-29.

## Build and Flash Integrity

- Built the final `s3-lcd7` firmware and flashed only the application partition via `esptool`; write verification succeeded.
- Verified target chip/MAC and existing partition table beforehand; NVS and the shared 4 MiB filesystem were preserved with zero formatting.
- Migrated settings schema `1 -> 2` through the verified inactive slot; all system IDs, internal protocol IDs, garage layouts, and wheel assignments were preserved and revision incremented through migration and verification transactions.
- Built `s3-headless` after registry, tag, and vehicle-selection changes; `lilygo-t-display-s3` (320×170) built at the previous integration stage. Neither of those two boards was physically flashed or tested here (common logic does not require a display, and a build does not validate arbitrary board revisions).

## Automated Device & Host Checks

- `node tools/check-device.mjs` — 7 groups passed on the live device: HTTP Basic login, JSON and CBOR state equivalence, retained asset routes, two simultaneous WebSocket sessions with Unicode/binary echo, SSE alongside WS, and continuous BLE/main-loop execution (re-run after final web edits).
- `node tools/check-settings.mjs` — 11 groups passed on the live device: immutable IDs without sensor names, rejection of manual edits (`known.put`) and fabricated discoveries (`known.bind`), compiled driver catalog and search start/stop, free-form Unicode tags and malformed-tag rejection, atomic geometry + default-vehicle commit, assignment/reference/revision guards, variable wheel counts, two persistent slots with independent CRC/length/generation verification, path-traversal rejection, `passive`/`active` scan application, and garage restoration. Five foreign UI catalog files matched byte-for-byte. A temporary default single-wheel vehicle survived a hardware reset before restoring the original active vehicle. Power-loss mid-write and raw FS corruption were not simulated.
- `tests/tpms_probe.cpp` and `tests/tpms_discovery.cpp` passed natively on Windows against the real tracker and `NaBTools` parser with `APP_TPMS_BLE_TOMTOM` both enabled and disabled (exact 10,000 Pa threshold, small delta accumulation, pressure drops, latched markers until reset, out-of-order/duplicate timestamp handling, stable ID across SID changes, preserved imported ID, observation cap protecting registered sensors). No forged RF packets were injected into live hardware.
- `node tests/wheel-assignment.mjs` verified the shared assignment helper (swapping occupied slots, moving across axles, emptying source slots, assigning from pool, and vehicle isolation).

## UI, LCD CBOR, and Remaining Limits

- All three LCD receiver pages switched via existing on-device CBOR button handlers with zero binding or navigation errors. Full RGB565 framebuffer captures visually verified inherited text color, Cyrillic rendering, and field alignment (proves rendered memory, not physical LCD/touch hardware acceptance).
- Real browser checks covered Cream/Nano, Dark, RU/EN, 390 px mobile and desktop widths, full raw/AD/radio details, Escape/focus return, zero layout jumps on save success/error, zero automatic banners, borderless standalone action icons, and the 3 px edge menu (☰, swipe open/close, Escape, backdrop). Physical phone touch/long-press drag was not tested separately.
- The `tpms-sensor` tire component, read-only identity registry, Cyrillic tags editor, arrow-marked top-down vehicle block (288 px at 2200 px viewport; ~239 px at 390 px without horizontal overflow), Home default route (`/`), and `/#tpms` deep link were verified on live firmware.
- Dynamic TPMS and top status labels were switched to LVGL `CLIP` (21 large TPMS labels, 16 compact TPMS labels) while keeping explicit newlines in wheel titles/notes; physical absence of raster jitter requires owner panel observation.
- In an earlier vehicle run, the owner reported receiving 2 of 4 sensors; root cause remained open because live bench sensors were absent after these changes. Private build/flash logs, API dumps, and captures remain in ignored `local/`.
