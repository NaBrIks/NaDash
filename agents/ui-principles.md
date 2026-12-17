# NaDash UI Principles

> **Authoritative (`STOP`):** Mandatory summary for edits to `src/www/` and `src/ui/`. Read the full owner standard in [`readme_ui_principles.md`](../docs/readme_ui_principles.md) (Russian: [`readme_ui_principles.ru.md`](../docs/readme_ui_principles.ru.md)) before creating, modifying, or assessing any UI.

## Web UI (`src/www/`, TechnicalShell Adaptation)

1. **Themes & density:** Use the shared shell CSS/themes (`Light`, `Cream`, `Emerald`, `Dark`), three padding densities (`Nano`, `Mini`, `Norm`), local Tabler icons, and shared `tooltip.inc.js`. Bundle via `node tools/build-web.mjs`. Never create parallel theme selectors or tooltip systems.
2. **Dense, fixed-geometry layout:** Show homogeneous items as single-line tabular rows with right-aligned tabular numbers, shared units in column headers, and minimal row height. Keep column widths and row heights invariant across live updates and missing values (`--`).
3. **Zero banners or layout jumps (Owner directive 2026-10-29):** Never add auto-appearing toast/snackbar banners or alert bars that shift rows, panels, or scroll positions or overlap data. Show brief status inline via existing label color or a pre-allocated slot; open detailed diagnostics only on explicit click (`ⓘ` / button).
4. **Borderless standalone action icons:** Standalone obvious icons (`ⓘ`, `×`, `✕`, `+`, `−`, `↻`) must not have heavy boxes, borders, or shadows, while preserving accessible labels, tooltips, keyboard focus outlines, and comfortable hit targets.
5. **Home & Garage invariants:** Default route (`/` or `/#home`) renders the committed `settings.active` vehicle read-only via the shared `renderVehicleDiagram` and `tpms-sensor` component; `/#tpms` retains the numeric table; navigation collapses to a 3 px edge strip on narrow viewports with hamburger/swipe control (no separate mobile dropdown).

## Native LVGL / CBOR UI (`src/ui/`, `tools/native-appearance.mjs`)

1. **CBOR documents only:** Screens, bindings, and styles live in `src/ui/project.json` (generated/encoded by `node tools/encode-screen.mjs`, with `tools/generate-ui.mjs` available for full layout regeneration). Do not hand-code product widgets or per-label event handlers in C++.
2. **Shared Appearance roles & Night palette:** Bind nodes to `global-static:ui.*` roles instead of hardcoded colors. Five schemes (`Light`, `Cream`, `Emerald`, `Dark`, `Night`) swap role values in place without recreating screens. Selection uses a 2 px inset outline (`outline_pad: -2`) preserving bounds and text positions. In `Night`, background is pure black (`#000000`) and all elements use red tones (brighter `#e00000` only on pressure `indicator` numerals).
3. **Fixed bounds & `CLIP`:** Dynamic TPMS and status bar labels must keep LVGL `CLIP` (`long_mode: 4`) so digit count changes never introduce automatic line wraps. Explicit newlines in wheel titles/notes and scrolling research details remain intentional.
