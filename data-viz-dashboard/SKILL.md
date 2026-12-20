---
name: data-viz-dashboard
description: Use when designing or reviewing dashboards, data-dense tools, charts, watchlists, admin/finance screens, or operational overviews — including cell charts, metric grids, sidebars, tab bars, and status feedback. Trigger on chart, dashboard, table, metrics, typography for data, or "make this data easier to read."
---

# Data visualization and dashboards

A dashboard's job is to make the next decision obvious. Related numbers belong in one calm view. Spacing and typography do more than decoration.

## Information architecture

- Put related operational facts in one clear view (for example balances, inflows, outflows, and failures together) instead of scattering them across disconnected widgets.
- One primary question per screen or panel. Secondary questions go to drill-down, not to another equally loud card.
- Lead with status and change (now, vs prior, vs expected). Do not make the user hunt for the unit, the period, or the direction of change.
- Navigation should be quiet and stable. Sidebars stay clean; tab bars are consistent in structure even if the visual style varies.

## Layout and spacing

- In data UI, spacing is a readability tool. Even gaps, aligned columns, and consistent card padding matter more than a new chart type.
- If a dashboard feels messy, tighten alignment to a grid and increase separation between unrelated groups before adding color or ornaments.
- Dense is allowed; cramped is not. Tables and cell grids can be compact, but labels, axes, and hit targets still need a minimum breathing room.
- Keep chrome (filters, sidebars, toolbars) visually lighter than the data itself.

## Charts and cell grids

- Prefer the simplest chart that answers the question. Use small multiples or cell-chart treatments when the user needs to scan many similar series on a shared scale.
- Shared scales, baselines, and time windows across comparable cells. Do not let each sparkline autoscale in a way that hides magnitude.
- Label the moment that matters (latest value, breach, event) rather than decorating every point.
- Keep grid lines, ticks, and legends quiet. A legend that competes with the series has failed.
- Micrographics or illustrative marks are optional and rare; never use them as a busy background behind numbers.
- Color in charts encodes meaning (category, sentiment, threshold). Do not assign a new hue to every series if position or grouping already distinguishes them. In finance UIs, respect local conventions for up/down colors and do not rely on color alone.

## Typography for data

- Numbers should be tabular (equal-width figures) and aligned by decimal or right edge in columns.
- Pair a clear, technical Latin numeric face with a matching CJK face when the UI is bilingual, so headers and figures share one rhythm.
- Use size and weight, not color alone, to rank KPI vs supporting text. A metric label is meta; the value is the title.
- `tabular-nums` keeps digits equal width but not strings of different lengths. When a count, timer, or price can gain a digit or change unit (9 to 10, 9:59 to 10:00), reserve the widest realistic format with a hidden sample in the same grid cell, or place the number where growth pushes nothing (right-aligned at the end of a row).

## States, feedback, and onboarding

- Empty, loading, and error states must stay on the same layout grid as the populated view, with one next action.
- First-run or setup flows can use a short animated checklist so progress is visible without a lecture.
- Transient system feedback (toasts, banners) should be reserved for agent or system events the user might otherwise miss. Do not toast routine filter changes.
- Status should be glanceable: success, warning, and failure are distinct in both color and shape/icon.

- Size skeleton bars to the text line-height, not the font-size, and give the skeleton the same padding, gaps, and row count as the typical loaded content. Prefer rendering the real component in a loading state (`<Row loading />`) so the skeleton cannot drift from it.
- During a refresh, keep usable results visible when they still apply, and mark them as stale rather than blanking the view.
- If a late result arrives after a click, show the pending state at the final size immediately, then fill it.

## Do / don't

- Do: group "what happened / what is stuck / what to do" in one scan line.
- Do: make comparison easy (same scale, same period, aligned cells).
- Do: keep the sidebar and filters boring so the chart can be sharp.
- Don't: give every KPI its own gradient card, icon, and subtitle.
- Don't: mix chart types in a single row without a reason.
- Don't: hide the unit, the as-of time, or the definition of a metric in a distant tooltip only.

## Review checklist

- [ ] Related metrics can be read in one view without hopping pages.
- [ ] Spacing and alignment are even; the grid is obvious.
- [ ] Comparable charts share scale, period, and baseline.
- [ ] Figures are tabular and aligned; CJK/Latin pairing is consistent if both appear.
- [ ] Color is meaningful and not the only signal.
- [ ] Sidebar, tabs, and filters are quieter than the data.
- [ ] Loading / empty / error states are designed, not blank, and match the loaded layout's size.
- [ ] Changing numbers and counts do not shift neighboring text or controls.
- [ ] Toasts and checklists appear only when they help a real task.

## Sources

Principles above are grounded in these bookmarked posts, plus standard dashboard and visualization practice (shared scales, tabular figures, not relying on color alone).

- Unified operational view of related facts: https://x.com/nizamdesign/status/2126559504238309476
- Cell-chart visual reference: https://x.com/KelvinAdithya/status/2126434575584985157
- Dashboard spacing is the key technique: https://x.com/slashui/status/2111804005504422276
- If it feels off, it is probably spacing: https://x.com/MichaelFilipiuk/status/2111383736243859714
- Sidebars should be this clean: https://x.com/volkanakielle/status/2125313963537596787
- Tab bar structure references: https://x.com/uixamjad/status/2126296465496740127 and https://x.com/jaimintf/status/2123071132224077889
- Onboarding checklist motion: https://x.com/dev_ya/status/2125424559474286937
- Agentic toasts as system feedback: https://x.com/pitus_/status/2125619571705196849
- Technical Latin + matching CJK type: https://x.com/Jackywine/status/2117880259546862061
- Micrographics as rare emphasis: https://x.com/adeebrq/status/2126838769282334768 and https://x.com/kyleanthony/status/2122315387765231827
- Changing numbers and skeleton sizing: https://github.com/emilkowalski/skills (skills/fix-layout-shift/CATALOG.md) and https://github.com/jakubkrehel/make-interfaces-feel-better (typography.md, feedback.md)
