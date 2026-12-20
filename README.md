# Design skills

Reusable design skills for AI agents. They encode layout, typography, color, data visualization, motion, and label and interactive-element rules, with review checklists. The principles are grounded in bookmarked design references, plus standard practice.

## Skills

| Skill | When to use |
|-------|-------------|
| [`ui-visual-craft`](ui-visual-craft/SKILL.md) | Designing or reviewing user-facing UI: spacing, hierarchy, typography, color, and avoiding generic AI aesthetics |
| [`data-viz-dashboard`](data-viz-dashboard/SKILL.md) | Dashboards, charts, cell charts, metric grids, and data-dense tools |
| [`motion-micro-interactions`](motion-micro-interactions/SKILL.md) | UI motion, gestures, toasts, progress, toggles, and micro-interactions |
| [`1-bit-pixel-style`](1-bit-pixel-style/SKILL.md) | Pages or UIs in the 1-bit black-and-white pixel style: pixel fonts, black-bordered window panels with hard offset shadows, dither patterns, retro-game charts, stepped motion |
| [`ui-labels-interactive-elements`](ui-labels-interactive-elements/SKILL.md) | Labels, tags, chips, status pills, tooltips, segmented controls, cursors, buttons, floating form labels, and interactive footers |
| [`design-style-capture`](design-style-capture/SKILL.md) | Saving a good design as a reusable `DESIGN.md` style pack, and turning design corrections into rules |

Each skill is a `SKILL.md` with YAML frontmatter (`name`, `description`), actionable rules, do/don't examples, a review checklist, and source links.

## Live examples

The visual craft, data viz, and motion skills each have a working example page built by following their rules. Browse them at **[design.echan.work](https://design.echan.work/)**.

### [UI visual craft](https://design.echan.work/ui-visual-craft/)

Spacing, hierarchy, a restrained palette, and paired Latin/CJK type, with no decorative filler.

[![UI visual craft example](examples/ui-visual-craft/screenshot.png)](https://design.echan.work/ui-visual-craft/)

### [Data viz dashboard](https://design.echan.work/data-viz-dashboard/)

A cell-chart dashboard: related metrics in one view, a shared scale, and tabular numbers.

[![Data viz dashboard example](examples/data-viz-dashboard/screenshot.png)](https://design.echan.work/data-viz-dashboard/)

### [Motion micro-interactions](https://design.echan.work/motion-micro-interactions/)

Motion that explains the action: upload, toggle, and gesture feedback with physical feel. [Watch the demo video](examples/motion-micro-interactions/demo.mp4).

[![Motion micro-interactions example](examples/motion-micro-interactions/screenshot.png)](https://design.echan.work/motion-micro-interactions/)

The example sources live in [`examples/`](examples/). They are static HTML, served by a Cloudflare Worker with static assets.
