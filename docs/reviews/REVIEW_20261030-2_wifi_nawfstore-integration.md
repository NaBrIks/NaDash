# REVIEW_20261030-2_wifi: NaWFstore Integration and Hardware Verification

[Русский](REVIEW_20261030-2_wifi_nawfstore-integration.ru.md)

Point-in-time host and hardware verification snapshot recorded on 2026-10-30.

## Host & Build Checks

- Portable core, one-profile configuration, NVS corruption/commit/readback failure handling, and console tests: **4/4 PASS** under WSL GCC/CMake.
- CBOR/web generators, JavaScript syntax, and `node tools/check-wifi-ui.mjs`: **PASS**.
- `s3-lcd7` application build with ESP-IDF 5.5.6: **PASS**.

## On-Device Verification (Identified S3 LCD7)

- Flashed only the application at `0x10000` (115200 baud) with verified write hash. Before first boot, `esptool` verified the complete 4 MiB filesystem digest against backup (exact match). No FS image, NVS image, or partition table was written.
- UART VFS was found translating CR before the portable console parser; the application adapter now passes raw CR/LF and disables echo. Interactive CRLF input saved a temporary profile, adjusted priority, disabled it, survived a hardware reset, and was then removed to restore the original profile list. Passwords never appeared in serial output.
- Saved station network reconnected across restart. Unauthenticated configuration requests returned HTTP `401`; the public display registry omitted local AP credentials.
- Dispatched the native Settings CBOR `AP 5 min` button through its actual LVGL event handler (`AP` transitioned off → on with 300 s lifetime). Authenticated `/setup` returned HTTP `200`, and the RGB565 framebuffer was inspected (verifies rendered memory and handlers, not physical touch acceptance).
- CH343 intermittently reported USB write timeouts after console AP start while the device continued running and answering over Wi-Fi. Evidence and original FS backup remain in ignored `local/device-recovery`.
