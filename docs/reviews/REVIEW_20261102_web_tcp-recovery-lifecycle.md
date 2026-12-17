# REVIEW_20261102_web: TCP Recovery, Wi-Fi Cycling, and Web Memory Release

[Русский](REVIEW_20261102_web_tcp-recovery-lifecycle.ru.md)

Point-in-time host and hardware verification snapshot recorded on 2026-11-02.

## TCP Listener Recovery and Wi-Fi Cycling

- Built `s3-lcd7` with portable `NaWServer` listener recovery and diagnostic snapshots. Coordinated library host tests passed **54/54** on Windows and **57/57** on Linux (injected listener failures, same-port recovery, HTTP after recovery, concurrent diagnostic sampling, retained cleanup ownership; RP Pico 2 W not validated here).
- Identified S3 flashed app-only at `0x10000` (2,692,768 bytes, verified write hash; bootloader, partition table, NVS, and project FS untouched; all 9 FS entries preserved and settings unchanged before/after).
- Three Wi-Fi off/on cycles passed 8 bounded loopback HTTP probes on the final firmware (`radio stopped` while off, reconnected when on, listener errors = 0; socket recovery is covered separately by host fault-injection tests). Authenticated LAN requests to main page, settings, state, files, and Wi-Fi setup returned HTTP `200`. Earlier LAN unreachability had been caused by client/board SSID mismatch rather than listener failure.

## Notification-Driven Web Lifecycle and Memory Release

- Integrated the asynchronous notification-driven web lifecycle owner task (`s3-lcd7` app-only flash at `0x10000`: 2,697,168 bytes, verified write hash). All 9 FS files were downloaded before deployment; both TPMS config slots and all 5 foreign UI/catalog files were byte-identical afterwards.
- **12 hardware states/probes passed:** initial running, 3 manual off/on cycles, all networks off, station on, AP only (`wifi off` then `wifi ap start`), AP + station off, and station restored. Off probes saw listener stopped; on probes passed real loopback HTTP; final LAN settings/state returned HTTP `200` (Ethernet intent bit has no physical Ethernet adapter tested here).
- **Memory & stack measurements:** With Wi-Fi initially active, 3 manual stops released **13,608 internal-heap bytes** each. Whole-heap PSRAM deltas were 297,880 / 65,936 / 180,396 bytes (including concurrent BLE/storage activity). Exact tracked TCP buffer allocations dropped from **78,780 bytes to 0** on every stop (included within heap deltas, not additive). The lifecycle owner retained its 6 KiB sleeping stack with minimum observed stack high-water mark **2,852** and restarted without allocation failures.
- `NaWServer` independently passed 12 coupled REST/WS/SSE stop/start cycles on Windows and Linux with zero retained SSE/TCP allocations. An earlier S3 run closed an open SSE client cleanly; additional WS/SSE clients were not exercised in this final hardware run. Private evidence (`web-power-results.json`, `web-power-verification.json`, serial logs, backups) remains in ignored `local/trip-2026-11-02`.
