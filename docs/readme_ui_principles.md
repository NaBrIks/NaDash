# Mandatory UI Principles

[Русский](readme_ui_principles.ru.md)

This document records the owner's unified UI standard for TechnicalShell-based projects. Authoritative `AGENTS.md` and `agents/ui-principles.md` rules direct work to this file; project-specific specifications refine outcomes without relaxing the standard.

Main goal: a dense, logical technical interface with minimal row height and rapid vertical visual comparison.

## Core Principles

1. **Coherent Workspace Overview:** Group related metrics, controls, and diagnostics needed for a single workflow on one compact screen instead of creating separate pages or tabs for every chart, table, or technical component. Place shared headers, filters, and actions once per overview; open detailed breakdowns on explicit request.
2. **Tabular Structure & Fixed Positions:** Show homogeneous objects as single-line rows in shared aligned columns rather than stacked cards, decorative blocks, or inline explanations. Place independently comparable parameters in dedicated columns or fixed positions that never shift on value updates, missing values, or status changes. Preserve comparison on narrow screens via horizontal scrolling or controlled column visibility rather than collapsing into multi-line cards.
3. **Numbers, Time, Codecs & Resolutions:** Right-align numbers and align decimals (`tabular-nums` / monospace for technical fields). Use consistent units and precision within each column (hoisting shared units into headers). Align hours/minutes/seconds (`HH:mm:ss`) and `X × Y` resolutions vertically. Represent missing values consistently without changing column widths or row heights.
4. **Minimum Row Height:** Minimize vertical padding, margin, and line-height. Controls, inputs, icons, and counters must not inflate row height. Never auto-stack secondary lines (captions under names, addresses under titles, dates under counters), and avoid arbitrary line wrapping.
5. **Color, Status, Labels & Details:** Use color on an existing label or value before adding separate status badges, pills, or bordered chips; never duplicate the same state simultaneously via color, icon, badge, and prose. Put verbose state details and long identifiers in tooltips or explicit detail panels while keeping comparison columns directly visible.
6. **Zero Banners or Layout Jumps (Owner directive 2026-10-29):** Auto-appearing toast/snackbar popups, banners, and wide alert bars for errors, warnings, or success results are forbidden. Showing, updating, or clearing a status message must never alter row heights, panel sizes, scroll offsets, or overlap active data. Indicate brief state inline via existing element color or a pre-allocated slot; open full diagnostics only on explicit user action (`ⓘ` / button).
7. **Shared Styles & Template Reuse:** Centralize dimensions, spacing, typography, and colors via shared tokens and components (`UI.TechnicalShell`). Avoid hero blocks, oversized counter cards, decorative gradients, shadows, or gratuitous animations.
8. **Visual Acceptance:** Inspect rendered layouts on short/long names, varying digit counts and decimals, missing values, statuses, and narrow/wide viewports. Build success alone never verifies UI correctness.
9. **Self-Sufficient Action Icons (Owner directive 2026-10-29):** Obvious standalone action icons (`ⓘ`, `×`/`✕`, `+`, delete, download) must not be styled as boxed buttons with visible borders, rectangular backgrounds, or shadows, while preserving comfortable hit targets, accessible names, tooltips, and compact hover/focus cues. Standard text buttons, inputs, and theme/density selectors keep their normal control styling.
