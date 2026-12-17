# IDEA_20261030_tpms: Protocol Research — TomTom BLE, SmartTag EI-T5300, and RF 433 MHz

[Русский](IDEA_20261030_tpms_rf433-smarttag-research.ru.md)

Historical protocol-research notes preserved from the pre-NaBrIks `ESP32-BLETPMS-and-more` workspace (`Doc/`).

> **Historical note:** BLE advertisement parsing, Bluetooth SIG tables, and TomTom/SmartTag device modules are now implemented and maintained inside the sibling **[`NaBTools`](https://github.com/NaBrIks/NaBTools)** library (`NaBTools::runtime`, `CONFIG_NABTOOLS_SIG_OFF=y` in `NaDash`). RF 433 MHz remains a future unimplemented transport option; the current `NaDash` firmware ships only the `APP_TPMS_BLE_TOMTOM` driver.

## 1. Bluetooth SIG Assigned Numbers & TomTom BLE TPMS Payload

Reference sources used when designing TPMS packet decoding:

- Bluetooth SIG public YAML (UUIDs): <https://bitbucket.org/bluetooth-SIG/public/src/main/assigned_numbers/uuids/>
- GATT Heart Rate reference: <https://bitbucket.org/bluetooth-SIG/public/src/main/gss/org.bluetooth.characteristic.heart_rate_measurement.yaml>
- Bluetooth SIG Company Identifiers (`0x0100` TomTom International BV): <https://bitbucket.org/bluetooth-SIG/public/src/main/assigned_numbers/company_identifiers/company_identifiers.yaml>
- BLE Direct TPMS overview: <https://www.instructables.com/BLE-Direct-Tire-Pressure-Monitoring-System-TPMS-Di/>

Observed TomTom BLE manufacturer-data byte layout (example payload `000180eaca108a78e36d0000e60a00005b00`):

```text
000180eaca108a78e36d0000e60a00005b00
0001                                    Manufacturer (0x0100 little-endian: TomTom)
    80                                  Sensor Number (80:1, 81:2, 82:3, 83:4, ...)
    80eaca108a78                        Sensor Address / Sticker bytes
                e36d0000                Pressure (little-endian)
                        e60a0000        Temperature (little-endian)
                                5b      Battery percentage
                                  00    Alarm Flag (00: OK, 01: No Pressure Alarm)
```

## 2. RF 433 MHz TPMS Exploration Links

Early exploration references for 433 MHz TPMS decoding (not implemented in current `NaDash` hardware/firmware):

- Habr overview on decoding 433 MHz TPMS sensors: <https://habr.com/ru/articles/516460/>
- `rtl_433` open-source RF decoder catalog: <https://github.com/merbanan/rtl_433>

## 3. Samsung Galaxy SmartTag (`EI-T5300`) BLE Cheat Sheet

Unofficial reverse-engineered notes preserved for general BLE research and `NaBTools` reference:

- **Advertising Service UUID (`0xFD5A`):** `0000FD5A-0000-1000-8000-00805F9B34FB` (`0x16` Service Data AD type).
- **Service Data fields (`0xFD5A`, example `5AFD1043150004427F9A0E6220071001`):**
  - Bytes `0–1`: `5A FD` — Service UUID `0xFD5A`
  - Byte `2`: `10` — Protocol version / header marker
  - Byte `3`: `43` — Tag State (`01` Premature, `02` Offline, `03` Overmature, `04–06` Connected)
  - Byte `4`: `15` — Ageing counter (uptime / anti-replay rotation ticks)
  - Byte `5`: `00` — Battery level (`00` Very Low, `01` Low, `02` Medium, `03` Full)
  - Byte `6`: `04` — Flags (E2E crypto, UWB, Lost mode, Motion)
  - Bytes `7–8`: `42 7F` — Region ID / variant
  - Bytes `9–11`: `9A 0E 62` — Rotating Privacy ID (~15 min normal, ~24 h in Overmature mode; MAC rotates alongside it)
  - Bytes `12–15+`: `20 07 10 01` — Signature / checksum / optional extended bytes
- **Unofficial GATT characteristics (`DEE3xxxx-...`):**
  - `DEE30001`: Alarm / Ring (W/R/Ind/Notify, `0x01` on / `0x00` off — requires session authentication)
  - `DEE30002`: Audio Volume (`0x01` low / `0x02` high)
  - `DEE30003`: Button events / config
  - `DEE30004`: Battery level read (`00..03`)
  - `DEE3000B`: Firmware version read
- **Sources:** community `uTag` / SmartThings Find reverse-engineering references.
