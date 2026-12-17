# ADR_20261102_web: Notification-Driven Web Lifecycle and Header Auth

[Русский](ADR_20261102_web_lifecycle-memory-release.ru.md)

Status: **accepted**

In the context of conserving internal heap and PSRAM on ESP32-S3 when Wi-Fi is disabled during road operation, we decided to run a dedicated notification-driven web lifecycle owner task that reconciles manual override intent against an explicit network-enabled bitmask and cleanly stops SSE, HTTP/WS, and TCP transport when no network interface is enabled, while moving HTTP Basic authentication into `NaWServer`'s header pipeline (`makeHeaderChain`).

## Context

Leaving the web server and TCP buffers active when all network interfaces are turned off wastes ~13.6 KiB of internal heap and ~78.8 KiB of TCP buffers/PSRAM. Conversely, stopping or joining server tasks directly from the BLE/LVGL loop or an HTTP callback risks deadlocks or disrupts BLE scanning. In addition, body-phase authentication allowed large/unauthenticated requests to enter body admission before rejection.

## Decision

1. **Web lifecycle owner task (`src/modules/web/web.cpp`):** Sleeps on FreeRTOS task notifications while stable and reconciles a session-only manual override (`wifi web on` / `wifi web off`) with `web_network_enabled` bits (Wi-Fi station intent, active SoftAP, and a reserved Ethernet bit).
2. **Quiesced teardown and memory release:** When all network bits are disabled or manual override is off, snapshot publication is quiesced before stopping SSE, HTTP/WS, and the underlying transport, releasing web snapshots and TCP buffers. Temporary station link drops keep the server alive while station intent remains enabled; failed cleanup retains ownership for retry without suspending the system TCP/IP stack.
3. **Header-pipeline Basic authentication:** Protected HTTP and SSE routes install Basic auth checks in `makeHeaderChain` so requests are authorized before body admission. WebSocket retains its prior session behavior and rejects mutating configuration commands.

## Consequences

- Disabling Wi-Fi deterministically frees ~13.6 KiB internal heap and zeroes tracked TCP buffer allocations while preserving continuous BLE scanning.
- Console diagnostics (`wifi web state`, `wifi web status`) inspect lifecycle state, memory deltas, and loopback health independently of LAN client routing.
- Trade-off: the lifecycle owner task retains a dedicated 6 KiB stack while sleeping.

## Rejected Alternatives

- **Keep HTTP/WS/SSE permanently running regardless of Wi-Fi state:** Rejected because it retains ~78.8 KiB of TCP buffers and heap allocations when Wi-Fi is off.
- **Stop server tasks synchronously inside the BLE/LVGL loop or HTTP handler:** Rejected due to blocking/deadlock risks on the main application task.
- **Authorize requests after body parsing:** Rejected because unauthenticated clients should fail in the header pipeline before body allocation.
