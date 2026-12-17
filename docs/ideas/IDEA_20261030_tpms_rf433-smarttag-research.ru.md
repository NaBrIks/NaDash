# IDEA_20261030_tpms: Исследование протоколов — TomTom BLE, SmartTag EI-T5300 и 433 МГц

[English](IDEA_20261030_tpms_rf433-smarttag-research.md)

Исторические заметки по исследованию протоколов, сохранённые из прежней рабочей области `ESP32-BLETPMS-and-more` (`Doc/`).

> **Историческое примечание:** разбор BLE-рекламы, таблицы Bluetooth SIG и модули устройств TomTom/SmartTag теперь реализованы и сопровождаются в отдельной библиотеке **[`NaBTools`](https://github.com/NaBrIks/NaBTools)** (`NaBTools::runtime`, в `NaDash` используется `CONFIG_NABTOOLS_SIG_OFF=y`). Приёмник 433 МГц остаётся нереализованным направлением на будущее; текущая прошивка `NaDash` включает только драйвер `APP_TPMS_BLE_TOMTOM`.

## 1. Bluetooth SIG и формат пакета TomTom BLE TPMS

Опорные источники, использованные при разборе пакетов TPMS:

- Публичные YAML Bluetooth SIG (UUID): <https://bitbucket.org/bluetooth-SIG/public/src/main/assigned_numbers/uuids/>
- Эталон Heart Rate Measurement: <https://bitbucket.org/bluetooth-SIG/public/src/main/gss/org.bluetooth.characteristic.heart_rate_measurement.yaml>
- Коды производителей Bluetooth SIG (`0x0100` TomTom International BV): <https://bitbucket.org/bluetooth-SIG/public/src/main/assigned_numbers/company_identifiers/company_identifiers.yaml>
- Обзор BLE Direct TPMS: <https://www.instructables.com/BLE-Direct-Tire-Pressure-Monitoring-System-TPMS-Di/>

Разбор `manufacturer data` датчиков TomTom BLE (пример `000180eaca108a78e36d0000e60a00005b00`):

```text
000180eaca108a78e36d0000e60a00005b00
0001                                    Производитель (0x0100 little-endian: TomTom)
    80                                  Номер датчика (80:1, 81:2, 82:3, 83:4, ...)
    80eaca108a78                        Адрес / код датчика
                e36d0000                Давление (little-endian)
                        e60a0000        Температура (little-endian)
                                5b      Заряд батареи (%)
                                  00    Флаг тревоги (00: OK, 01: No Pressure Alarm)
```

## 2. Материалы по 433 МГц TPMS

Ранние ссылки для изучения приёма датчиков на 433 МГц (в текущей версии прошивки `NaDash` не реализовано):

- Статья на Хабре о декодировании 433 МГц TPMS: <https://habr.com/ru/articles/516460/>
- Декодеры `rtl_433`: <https://github.com/merbanan/rtl_433>

## 3. Шпаргалка по Samsung Galaxy SmartTag (`EI-T5300`)

Неофициальная сводка из реверс-исследований для общего BLE-сканера и справочника `NaBTools`:

- **Реклама (`Service UUID 0xFD5A`):** `0000FD5A-0000-1000-8000-00805F9B34FB` (тип AD `0x16` Service Data).
- **Поля Service Data (`0xFD5A`, пример `5AFD1043150004427F9A0E6220071001`):**
  - Байты `0–1`: `5A FD` — Service UUID `0xFD5A`
  - Байт `2`: `10` — версия протокола / маркер заголовка
  - Байт `3`: `43` — Tag State (`01` Premature, `02` Offline, `03` Overmature, `04–06` Connected)
  - Байт `4`: `15` — Ageing counter (счётчик времени жизни / защиты от replay)
  - Байт `5`: `00` — уровень батареи (`00` Very Low, `01` Low, `02` Medium, `03` Full)
  - Байт `6`: `04` — флаги (E2E-шифрование, UWB, режим утери, датчик движения)
  - Байты `7–8`: `42 7F` — Region ID / подтип
  - Байты `9–11`: `9A 0E 62` — ротируемый Privacy ID (раз в ~15 минут, в режиме Overmature раз в 24 ч; MAC-адрес меняется синхронно)
  - Байты `12–15+`: `20 07 10 01` — подпись / контрольная сумма / расширенные поля
- **Неофициальные характеристики GATT (`DEE3xxxx-...`):**
  - `DEE30001`: Alarm / Ring (W/R/Ind/Notify, `0x01`/`0x00` — требует авторизованной сессии)
  - `DEE30002`: Audio Volume (`0x01` low / `0x02` high)
  - `DEE30003`: Button events / config
  - `DEE30004`: Battery level (`00..03`)
  - `DEE3000B`: Firmware version
- **Источники:** исследования сообщества `uTag` / SmartThings Find.
