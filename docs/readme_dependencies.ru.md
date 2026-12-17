# Зависимости сборки

[English](readme_dependencies.md)

ESP-IDF Component Manager загружает указанные ревизии из корня каждого Git-репозитория. Манифест приложения — `src/idf_component.yml`, зафиксированные ревизии и хеши — `dependencies.lock`.

| Ключ компонента | Git-репозиторий | Коммит |
| --- | --- | --- |
| `nabtools` | https://github.com/NaBrIks/NaBTools.git | `a9a821b6408309fa260b78524ffd79db9456aa35` |
| `nacboruiforlvgl` | https://github.com/NaBrIks/NaCBORUIforLVGL.git | `533c2df4f6caf4b7ee0165cf55901c9b6770afd3` |
| `nawserver` | https://github.com/NaBrIks/NaWServer.git | `318732c3aca99d8af36f0b9373d126a9e339ef8e` |

Все три ревизии публично доступны. Приложение включает `CONFIG_NABTOOLS_SIG_OFF=y`, поэтому сборка использует `NaBTools` без опциональных таблиц имён Bluetooth SIG. Если сгенерированный `sdkconfig` сохранил прежний выбор SIG, выберите `OFF` в `pio run -e <environment> -t menuconfig`. Закреплённые версии реестра: LVGL 9.6.0, TinyCBOR `0.6.1~4`, `esp_lcd_touch` 1.2.1 и `esp_lcd_touch_gt911` 1.1.3.

## Сборка прошивки

`NaWFstore` — отдельный публичный репозиторий, подключаемый через `EXTRA_COMPONENT_DIRS`, а не локальная копия в `lib`. Клонируйте его рядом с `NaDash` и выберите проверенный коммит перед сборкой:

```powershell
git clone https://github.com/NaBrIks/NaWFstore.git ../NaWFstore
git -C ../NaWFstore checkout d03f28c8d8c753a77d795047134c0469020c1c01
```

Путь к копии в другом каталоге задаётся параметром CMake `NAWFSTORE_COMPONENT_DIR`. Кодек `NWF1` в этой ревизии сохраняет существующий формат хранения; нативные Debug-тесты покрывают переносимое ядро, консоль и поколения NVS.

Корневой `platformio.ini` закрепляет `Espressif32 8.0.0` и тулчейны. Запись `symlink://` требует установленный пакет ESP-IDF 5.5.6 по пути `${platformio.packages_dir}/framework-espidf-v5.5.6`. Подготовьте этот SDK перед сборкой на другой машине. Для проверки использовался Component Manager 2.5.2.

```powershell
pio run -e s3-lcd7
```

Первая сборка загружает компоненты в `managed_components` и использует отслеживаемые CBOR-файлы из `src/ui` и веб-ресурсы из `src/www`. `NaWServer` предоставляет API HTTP, WebSocket и SSE; приложение встраивает собственные ресурсы.

## Перегенерация ресурсов

После первой сборки установите зафиксированные Node-зависимости загруженной UI-библиотеки и запустите генераторы:

```powershell
npm ci --prefix managed_components/nacboruiforlvgl --ignore-scripts
node tools/encode-screen.mjs
node tools/build-web.mjs
pio run -e s3-lcd7
```

И прошивка, и Node-генератор читают общий модуль оформления из той же ревизии. Каталог `managed_components`, его `node_modules` и журналы сборок остаются вне контроля версий.

Все четыре репозитория разделяют утверждённый владельцем профиль Uncrustify `0.83.0_f`. Его SHA-256 в Git (UTF-8, переводы строк LF): `3be39942f18335d9a89956cc2c710de872f3372db5b3c8e172f4c66c8cc2a457`. Сторонние материалы и сгенерированные файлы исключены; см. [руководство по стилю кода](readme_code_style.ru.md) и [область лицензий](../LICENSES.md).

## Автономная пересборка

После загрузки компонентов в `managed_components` можно пересобирать проект без обращения к менеджеру компонентов:

```powershell
$env:IDF_COMPONENT_MANAGER = '0'
pio run -e s3-lcd7
```

Удалите переменную среды процесса для возврата разрешения зависимостей.

## Проверка от 2026-11-13

Изолированная копия `4e97f7e` с актуальными правками собрала `s3-lcd7` с закреплёнными Git- и реестровыми зависимостями: 2 656 201 байт Flash и 63 588 байт статической RAM. Генераторы побайтно воспроизвели отслеживаемые `project.cbor`, `appearance.cbor` и встроенный HTML. Проверка охватывала компиляцию, линковку и генерацию ресурсов.

## Проверка от 2026-12-04

Прошивка `s3-antenna` собрана с ESP-IDF 5.5.6, закреплёнными компонентами и `NaWFstore` указанной ревизии (подтверждённое подключение LED GPIO48 и таблица разделов сервиса/приложения NaBootloader). Три хост-теста MAIN и все четыре Debug-теста `NaWFstore` пройдены; отладочный веб-сервер Windows также собрался под .NET 11 с прежними предупреждениями. Эти проверки не доказывают качество радиоприёма и не валидируют все профили плат; см. [ограничения антенного теста](readme_antenna_test.ru.md).

## Заметки разработчика (шрифты, отладка и ссылки по платам)

Исторические рабочие заметки по настройке окружения, перенесённые из ранних черновиков:

- **Генерация кириллических/латинских шрифтов LVGL (`src/ui/fonts/`):** используется `lv_font_conv` (`npm install -g lv_font_conv`; пример `lv_font_conv -r 0x20-0x7F -s 20 -o my_font_20.c path/to/Roboto-Regular.ttf`). Сгенерированные C-файлы содержат точные аргументы воспроизведения; см. [PROVENANCE.md](../PROVENANCE.md).
- **Отладка в ESP-IDF (`menuconfig`):** `Component config -> ESP System Settings -> Channel for console output` (при необходимости Custom UART) и `OpenOCD debug stubs` (`[*]`).
- **Справочник LilyGO T-Display-S3:** официальные примеры LVGL производителя — <https://github.com/Xinyuan-LilyGO/T-Display-S3>.
- **Отладка Python-скриптов:** стандартная конфигурация VS Code `launch.json` для `debugpy` (`"program": "${file}"`, `"console": "integratedTerminal"`).
