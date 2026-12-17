# REVIEW_20261030_ui: BLE Window Controls, Night Palette, and LCD7 DIRECT Rendering

[Русский](REVIEW_20261030_ui_radio-lcd7-direct.ru.md)

Point-in-time hardware verification snapshot recorded on 2026-10-30.

## BLE Window, Wi-Fi Session, and Palette Check

- Built `s3-lcd7` and `s3-headless`. After identifying the S3 chip/MAC and byte-comparing the installed partition table, flashed only the application region with verified write hash. Garage, known instruments, active vehicle, and radio parameters remained intact; SHA-256 of the five foreign UI catalog files matched before and after the update.
- BLE remained continuously scanning. Verified SDK application of `80/40`, `100/100`, and `80/80` ms interval/window pairs, rejection of invalid pairs, and CBOR buttons on the device. In the final check, Wi-Fi turned off after its 5-second session timer; three consecutive 10-second journal records showed `scanning` with Wi-Fi off and received 946 more advertisements between the first and third record. Normal reboot restored Wi-Fi from saved startup policy. (Verifies radio control, not vehicle TPMS packet reception.)
- All five appearance schemes were selected via native CBOR buttons and persisted across reboot: neutral row/tab backgrounds, 2 px inset outline selection on the active tab, unchanged bounds, and zero binding errors.
- Per owner clarification of 2026-10-30, the Night palette was converted entirely to red shades over black (`#000000` canvas, red pressure `indicator` numerals, darker red captions/borders). All 31 color properties of compiled roles had zero green and blue channels. Verified actual LVGL colors and web LCD-scheme selector; framebuffer inspection does not verify physical backlight comfort or live bench sensors.

## LCD7 Flicker and DIRECT Dual-Buffer Check

- Compared the active RGB adapter against `NaCBORUIforLVGL` `s3_style_lab`: restored 16-line bounce buffers (from 8) and enabled LVGL `DIRECT` rendering with two full RGB565 framebuffers, publishing only on the final flush area and waiting for RGB completion/VSYNC before reuse. Pixel clock, pinout, CBOR layout, and UI core library were unchanged.
- Built `s3-lcd7` and `s3-headless` and flashed only the application region after MAC/partition checks (verified write hash). Checked all four pages with zero binding errors. Over the TPMS control window: 44 updates drew 471,504 dirty pixels instead of 16,896,000 under `FULL` (97.209375% reduction). BLE stayed scanning (2,336 advertisements, `dropped=0`). Internal free heap remained ~53 KiB (~31 KiB largest free block).
- Recorded the physical panel with a USB camera before and after (including 20 seconds of concurrent LCD/BLE/Wi-Fi); inspected TPMS frames at 1/5/10/15/19 s with no layout jumps. Autofocus/camera motion precludes claiming proof against rare hardware glitches; extended vehicle testing remains separate. Evidence and private addresses remain in ignored `local/radio-controls-2026-10-30`.
