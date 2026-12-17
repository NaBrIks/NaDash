# IDEA_20261030_web: Ранние заметки по CBOR-транспорту, веб-сообщениям и встраиваемым скриптам

[English](IDEA_20261030_web_cbor-embedded-scripting.md)

Исторические заметки по выбору CBOR-кодека, черновику веб-сообщений и встраиваемому JS, сохранённые из `Doc/`.

> **Историческое примечание — что реализовано и что отклонено:**
> - **Бинарный CBOR:** реализовано на базе `espressif/cbor` (`TinyCBOR`) для `/api/state.cbor` и `NaCBORUIforLVGL` (`src/ui/project.cbor`, `src/ui/appearance.cbor`). Варианты `QCBOR`, `zcbor` и `cJSON + CBOR` не применялись.
> - **Веб-сервер и интерфейс:** реализовано через `NaWServer` (HTTP/WS/SSE) и встроенную SPA на базе TechnicalShell (`src/www/`) без конструктора Mongoose Wizard и без встраиваемых JS-движков (`muJS`/`mJS`/`elk`).

Ранний черновик веб-схемы: [`legacy-web-draft.drawio.svg`](../images/legacy-web-draft.drawio.svg).

## 1. Сравнение библиотек CBOR и прототип WebSocket в браузере

В ранних заметках сравнивались `QCBOR` (JSON-подобный API), `zcbor` (компактный, ближе к Zephyr) и слой `cJSON + CBOR`, а также набросок бинарного клиента WebSocket на `cbor-x`:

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

*(Примечание: в актуальном `NaDash` WebSocket работает на порту `80` по пути `/ws` для JSON-снимков и эхо-диагностики, бинарное состояние отдаётся на `/api/state.cbor`, а изменение настроек выполняется только через авторизованный HTTP `POST /api/settings`.)*

## 2. Ранняя таблица типов JSON-сообщений

| `msgType` | `msgSource` | Примечание |
|---|---|---|
| `diagnostic` | — | Диагностическое сообщение о процессах и CPU |
| `tpms` | `ble` | Событие TPMS, полученное по BLE |

## 3. Рассматривавшиеся конструкторы веба и встраиваемый JS

- Конструктор веб-интерфейса Mongoose Wizard: <https://mongoose.ws/wizard/#/>
- Обзор Mongoose OS (видео-справка)
- Встраиваемые JS-движки: `muJS`, `mJS` (<https://github.com/cesanta/mjs>), `elk` (один `.c` + `.h` файл)
