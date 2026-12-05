# UI Design System

Status: proposed baseline; existing BG interface uses inline CSS and blue/navy styling, not a unified system. Do not change runtime merely because this file exists. Adopt tokens incrementally as approved. Medical clarity over decoration; no visual diagnosis.

## Tokens (initial light theme)

| Token | Value / use |
| --- | --- |
| --brand-900 | #102C45 header/nav |
| --action | #116DAA primary CTA, white foreground (verify contrast) |
| --surface | #FFFFFF cards/dialog |
| --canvas | #F2F6FA app body |
| --text | #18324A body |
| --muted | #526575 secondary/labels |
| --border | #C6D6E2 decorative; use darker border for interactive controls |
| --focus | #1757A6 2px outline with offset |
| --normal-bg / fg | #E5F4E9 / #176638 in-reference |
| --outside-bg / fg | #FDE8E7 / #9C1C1C outside reference |
| --unknown-bg / fg | #E8EDF2 / #415569 missing/unknown |
| --attention-bg / fg | #FFF3D4 / #775200 review/conflict, not clinical severity |

Normal/low/high/missing and source flags have text+icon, never color alone. Red not necessarily emergency or diagnosis. Separate destructive actions (red label+confirmation). Test actual combinations WCAG contrast >=4.5:1 normal text, >=3:1 large text and essential non-text controls; don't rely on palette alone.

Typography: system UI, 16px base, 14px secondary, headings 24/20/18, 1.5 line height. Tabular numerals for measurements, don't truncate values or units; original medical terms untranslated when required. Spacing scale 4/8/12/16/24/32px, radius 8–12, modest elevation, consistent border/labels. Touch target aim >=44x44px, WCAG minimum constraints; explicit focus rings, disabled vs loading distinct. Icons from one accessible set, labels or accessible name; no emoji-only indicators.

## Shell and layout

- Desktop 1400px: compact header, persistent dossier context, navigation, readable content; tables full width.
- Tablet 900px: wrap controls and grids, no hidden essential actions.
- Phone 390/320px: single column, stacked labeled filters/actions, full-screen or inset dialog with internal scroll and sticky actions; no page-level overflow. Tables may scroll locally with indicator label and units preserved; alternate readable per-test list if needed.
- Responsive at content breakpoints, not device detection. No fixed desktop-only widths, allow 200% zoom/reflow. Avoid sticky overlap; test long BG labels.
- Dialog: title/context, body, actions, Esc/cancel unless irreversible operation pending, focus trap then restoration; confirm destructive actions with exact dossier/operation, no accidental enter.
- Feedback states: loading, empty, error, no access, offline/read-only, conflict, saved/retry; accessible live status, sanitized safe error. Do not show previous dossier content while loading.

## Medical tables and graphs

Numeric data right aligned with unit visible; date column newest first (current convention), sticky header/identifier where feasible; sortable/filters identify active state and count, accessible headers/caption; dash for not measured distinct from zero. Show historical lab-specific interval and source per observation; flag Low/High/In range/No reference, including inequality and method; imported unconfirmed values distinctly marked. No fallback reference band for missing source. Trend axes/date/unit and only compatible series, missing gaps, visible data table alternative, per-point reference (no attached most-recent bounds across history), explain unit changes. Qualitative results plain text/source flags, no numeric conversion. Print/export show current authorized dossier and date range, warn about shared devices.

EN default, BG option, persist locale not medical state; shared translation IDs, proper lang attribute, format date/number by locale (ISO stored), no translate source raw text. WCAG 2.2 AA target: label/control associations, keyboard order, focus trap/return, reduced motion, non-color statuses, descriptive links and chart alt/table. See [WCAG](https://www.w3.org/TR/WCAG22/) and [UX](UX-SPECIFICATION.md).
