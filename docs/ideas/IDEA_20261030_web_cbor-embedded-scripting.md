# IDEA_20261030_web: Early CBOR Transport, Web Messages, and Embedded Scripting Notes

[Русский](IDEA_20261030_web_cbor-embedded-scripting.ru.md)

Historical exploration notes on binary CBOR transport, WebSocket message drafts, and embedded scripting preserved from `Doc/`.

> **Historical note — what was realized vs. retired:**
> - **Binary CBOR:** Realized using `espressif/cbor` (`TinyCBOR`) for `/api/state.cbor` and `NaCBORUIforLVGL` (`src/ui/project.cbor`, `src/ui/appearance.cbor`). `QCBOR`, `zcbor`, and `cJSON + CBOR` were not used.
> - **Web server & UI:** Realized via `NaWServer` (HTTP/WS/SSE) and a TechnicalShell-based embedded SPA (`src/www/`) rather than Mongoose Wizard or embedded JavaScript (`muJS`/`mJS`/`elk`).

Early web UI draft diagram: [`legacy-web-draft.drawio.svg`](../images/legacy-web-draft.drawio.svg).

## 1. CBOR Codec Evaluation & Browser WebSocket Sketch

Early notes compared `QCBOR` (JSON-like ergonomics), `zcbor` (compact, closer to Zephyr), and `cJSON` with a CBOR translation layer, alongside a browser `cbor-x` binary WebSocket sketch:

```html
<script type="module">
import * as CBOR from "https://cdn.jsdelivr.net/npm/cbor-x/+esm";

const ws = new WebSocket("ws://<device-address>:8080");
ws.binaryType = "arraybuffer";

ws.onmessage = (event) => {
  const data = CBOR.decode(new Uint8Array(event.data));
  console.log("Received:", data);
};

function sendData() {
  const obj = { cmd: "setMode", value: 2 };
  ws.send(CBOR.encode(obj));
}
</script>
```

*(Note: in current `NaDash`, WebSocket runs on port `80` at `/ws` for JSON snapshots and echo diagnostics, while CBOR state is served at `/api/state.cbor` and mutating commands use authenticated HTTP `POST /api/settings`.)*

## 2. Early Web JSON Message Types

| `msgType` | `msgSource` | Note |
|---|---|---|
| `diagnostic` | — | Process and CPU diagnostic message |
| `tpms` | `ble` | Event from TPMS received from BLE |

## 3. Web UI Builder & Embedded JS Alternatives Considered

- Mongoose Wizard web UI builder: <https://mongoose.ws/wizard/#/>
- Mongoose OS overview (video reference)
- Embedded JS engines considered for on-device scripting: `muJS`, `mJS` (<https://github.com/cesanta/mjs>), `elk` (single `.c` + `.h`)
