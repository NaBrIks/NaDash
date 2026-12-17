# IDEA_20261030_ble: Справочные заметки по классическому и расширенному BLE в ESP-IDF

[English](IDEA_20261030_ble_espidf-scanning-notes.md)

Исторические заметки по API сканирования BLE в ESP-IDF и ранняя схема потоков BLE, сохранённые из `Doc/`.

> **Историческое примечание:** в актуальном `NaDash` инициализация GAP ESP-IDF, настройка классического и расширенного сканирования и разбор рекламных пакетов инкапсулированы в библиотеке **[`NaBTools`](https://github.com/NaBrIks/NaBTools)** (`NaBTools::runtime`), а `src/modules/ble/ble.cpp` выступает только прикладным адаптером.

Ранняя схема потоков BLE: [`legacy-ble-flow.drawio.svg`](../images/legacy-ble-flow.drawio.svg).

## Классическое сканирование BLE (`esp_gap_ble_api.h`)

Основные события GAP:
- `ESP_GAP_BLE_SCAN_PARAM_SET_COMPLETE_EVT` (`scan_param_cmpl.status`) — завершение установки параметров (`esp_ble_gap_set_scan_params`).
- `ESP_GAP_BLE_SCAN_START_COMPLETE_EVT` (`scan_start_cmpl.status`) — завершение запуска (`esp_ble_gap_start_scanning`).
- `ESP_GAP_BLE_SCAN_RESULT_EVT` (`scan_rst`: `bda`, `dev_type`, `ble_addr_type`, `ble_evt_type`, `rssi`, `ble_adv`, `adv_data_len`, `flag`, `num_resps`, `search_evt`).
- `ESP_GAP_BLE_SCAN_STOP_COMPLETE_EVT` (`scan_stop_cmpl.status`).
- `ESP_GAP_BLE_UPDATE_CONN_PARAMS_EVT` (`update_conn_params`).

Основные константы:
- Типы сканирования (`esp_ble_scan_type_t`): `BLE_SCAN_TYPE_PASSIVE` (только приём рекламы), `BLE_SCAN_TYPE_ACTIVE` (с запросом Scan Request).
- Типы адресов (`esp_ble_addr_type_t`): `BLE_ADDR_TYPE_PUBLIC`, `BLE_ADDR_TYPE_RANDOM`, `BLE_ADDR_TYPE_RPA_PUBLIC`, `BLE_ADDR_TYPE_RPA_RANDOM`.
- Фильтры (`esp_ble_scan_filter_t`): `BLE_SCAN_FILTER_ALLOW_ALL`, `BLE_SCAN_FILTER_ALLOW_ONLY_WLST`, `BLE_SCAN_FILTER_ALLOW_UND_RPA_DIR`, `BLE_SCAN_FILTER_ALLOW_WLIST_RPA_DIR`.
- Типы событий рекламы (`esp_ble_evt_type_t`): `ESP_BLE_EVT_CONN_ADV`, `ESP_BLE_EVT_CONN_DIR`, `ESP_BLE_EVT_DISC_ADV`, `ESP_BLE_EVT_NON_CONN_IND`, `ESP_BLE_EVT_SCAN_RSP`.

## Расширенное сканирование BLE 5.0+ (`esp_gap_ble_api.h`)

Основные события GAP:
- `ESP_GAP_BLE_EXT_SCAN_PARAM_SET_COMPLETE_EVT` (`ext_scan_param_set_cmpl.status`).
- `ESP_GAP_BLE_EXT_SCAN_START_COMPLETE_EVT` (`ext_scan_start_cmpl.status`).
- `ESP_GAP_BLE_EXT_ADV_REPORT_EVT` (`ext_adv_report`: `addr_type`, `addr`, `primary_phy`, `secondary_phy`, `sid`, `tx_power`, `rssi`, `peri_adv_interval`, `direct_addr`, `adv_type`, `data_status`, `adv_data_len`, `adv_data`).
- `ESP_GAP_BLE_PERIODIC_ADV_REPORT_EVT` (`periodic_adv_report`: `sync_handle`, `tx_power`, `rssi`, `data_status`, `data_len`, `data`).
- `ESP_GAP_BLE_EXT_SCAN_STOP_COMPLETE_EVT`, `ESP_GAP_BLE_PERIODIC_ADV_SYNC_ESTAB_EVT`, `ESP_GAP_BLE_PERIODIC_ADV_CREATE_SYNC_CANCEL_EVT`.

Основные константы:
- PHY (`esp_ble_gap_phy_t`): `ESP_BLE_GAP_PHY_1M` (BLE 4.x), `ESP_BLE_GAP_PHY_2M` (BLE 5.0), `ESP_BLE_GAP_PHY_CODED` (дальнобойный режим BLE 5.0).
- Свойства расширенной рекламы (`esp_ble_gap_set_ext_adv_prop_t`): `CONNECTABLE`, `SCANNABLE`, `DIRECTED`, `NONCONN`, `ANON`, `TX_PWR`.
- Статус данных (`esp_ble_gap_data_status_t`): `COMPLETE`, `INCOMPLETE`, `TRUNCATED`.
- Маски конфигурации: `ESP_BLE_GAP_EXT_SCAN_CFG_UNCODE_MASK`, `ESP_BLE_GAP_EXT_SCAN_CFG_CODE_MASK`.

Минимальный прототип из ранних экспериментов:

```cpp
#include "esp_bt.h"
#include "esp_bt_main.h"
#include "esp_gap_ble_api.h"
#include "esp_log.h"

static const char *TAG = "EXT_BLE_SCAN";

static void gap_cb(esp_gap_ble_cb_event_t event, esp_ble_gap_cb_param_t *param) {
    switch (event) {
        case ESP_GAP_BLE_EXT_SCAN_PARAM_SET_COMPLETE_EVT:
            if (param->ext_scan_param_set_cmpl.status == ESP_BT_STATUS_SUCCESS) {
                esp_ble_gap_start_ext_scan(0, 0);
            }
            break;
        case ESP_GAP_BLE_EXT_ADV_REPORT_EVT: {
            const auto *report = &param->ext_adv_report;
            ESP_LOGI(TAG, "Extended Adv Report RSSI: %d", report->rssi);
            ESP_LOG_BUFFER_HEX(TAG, report->adv_data, report->adv_data_len);
            break;
        }
        default:
            break;
    }
}
```
