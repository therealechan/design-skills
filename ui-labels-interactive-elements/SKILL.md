---
name: ui-labels-interactive-elements
description: >-
  Use when designing, reviewing, or building labels, tags, chips, status pills,
  tooltips, segmented controls, live cursors, buttons, floating form labels, or
  an interactive footer. Trigger on badge, pill, chip, tooltip, status, tab
  switch, magnetic button, or a signature footer moment.
---

# Labels and interactive elements

Start small. Status pills, a sliding segmented control, and native tooltips are low effort and belong in every project. Use a physics footer once, as the memorable part of a studio, portfolio, or launch page, and build it so the footer still works with reduced motion, keyboard, and touch.

Spacing, type, one accent, and component finish come from [`ui-visual-craft`](../ui-visual-craft/SKILL.md). Duration, easing, gesture mass, and one hero motion per moment come from [`motion-micro-interactions`](../motion-micro-interactions/SKILL.md). Ink, paper, pixel type, dither, and stepped motion come from [`1-bit-pixel-style`](../1-bit-pixel-style/SKILL.md). This skill only says which control to pick, and the rules that keep a label from pretending to be a control.

## Follow this order

1. Name the job: a state, a choice, a description, a secondary hint, a switch, a form label, presence, or one signature moment.
2. Pick the matching pattern below. If two could fit, take the lower-effort one. A physics footer is once per site. A magnetic button is the one primary call to action on a page.
3. Apply that pattern's rules, then the shared rules.
4. On a 1-bit surface, apply the variant and the 1-bit skill.
5. Run the review checklist before handing off.

## Pick a pattern

| Job | Pattern | Use when |
|-----|---------|----------|
| State in a table, list, board, or record header | Status pill | The thing is a state, not a choice |
| Filter, facet, or removable token | Chip | The user selects, filters, or removes |
| Category that only describes | Static tag | Nothing happens on click |
| Extra detail on an icon, link, or avatar | Tooltip | The info is secondary; the control already has a name |
| View, range, or theme switch | Segmented control | A small set of mutually exclusive options |
| One hero call to action | Magnetic or stretchy button | Once per page, pointer devices only |
| Dense dashboard, team grid, card list, or chart legend | Sibling dimming | Focusing one item should quiet the rest |
| Live activity, composer, notification, or now-playing | Morphing pill | One element must grow from a compact label |
| Short sign-in, checkout, or settings form | Floating label | The label must stay visible once the field is filled |
| Studio, portfolio, or launch-page footer | Physics footer | Once per site |
| Collaborative tool or multiplayer demo | Live cursor labels | Skip on a solo portfolio. Meaningless on touch |

## Status pills

A tinted rounded pill, a small line icon, and a one or two word label. The reference set is Pending, In Review, In Progress, Not started, Cancelled, and Approved, each with its own icon, in a mono face.

- Always pair the icon and the text. State never depends on color alone.
- A static pill is not focusable and has no hover or focus style. If it can be clicked, it is a button or a chip.
- Keep the hue count small. Too many tints turn a table into a rainbow. Pastel text on a tint can miss contrast.
- Define semantic state tokens — neutral, info, pending, warning, success, danger — each with background, text, border, and icon values in light and dark. Define them in OKLCH so lightness stays even across hues.
- Pills use the full radius from the shared radius scale. Labels stay the quiet meta style from ui-visual-craft, not a bolder title.
- Animate only a live state, such as a pulsing dot. Anything else stays still.

Daniel Arbabian reports 6.99:1 to 9.07:1 text contrast across light and dark with OKLCH tints, using 12px icons in 20px pills.

## Tags and chips

The same pill shape does two jobs. They must not look the same, or people click what is not clickable.

- A tag only describes. A chip filters, selects, or removes. They must look different: a tag never takes a hover, focus, or selected style.
- A selectable chip needs a visible selected state beyond color.
- Chip label contrast is at least 3:1. Do not apply compact density by default; targets should not go under 48 by 48 CSS px.
- Long sets reflow through a Show all button or a menu.
- Use a status pill when the item is a state, not a choice.

## Tooltips

A tooltip is secondary information. The page must work with every tooltip removed. Icon buttons get a real accessible name; a tooltip is not that name.

- Prefer the platform path: `interestfor` with `popover=hint`, and CSS anchor positioning for placement. The default open delay is 0.5s.
- Treat `interestfor` as Chromium-first. Check current browser support. Ship a fallback or polyfill, and test Chromium, Safari, and Firefox.
- The touch-screen behavior is still unsettled. Do not depend on hover-only disclosure for anything the user must reach on a phone.
- Escape dismisses. Do not trap focus inside a decorative popover.
- Test with a screen reader and check focus order.
- Scope any `:has()` selector to the smallest container.

## Segmented control

One indicator pill travels between options through a shared layout animation. The selected option must still be obvious with the motion removed (weight or contrast).

- Build it as `role="tablist"` with `role="tab"` buttons, and support arrow keys.
- Give each instance its own layout id. Two controls that share an id fight.
- Test wrapping and resize. The resting frame has to survive both.
- Motion timing and easing follow motion-micro-interactions. The travel is a transform.

## Magnetic and stretchy buttons

One primary call to action per page. The button may lean toward a fine pointer inside a radius and spring back, or stretch on press. Novelty fades if every button does it.

- Gate the effect behind `(hover: hover)` and `(pointer: fine)`, and drop it under `prefers-reduced-motion`.
- Keep the real hit area stable. A target that moves away from the pointer is harder to click.
- Animate `transform` only. A documented starting point is strength 0.3 with radius falloff, on one or two buttons, not a page of them.

## Sibling dimming

Hover or focus one item and the others step back. Use it on dashboards, team grids, card lists, and chart legends.

- Run the effect on keyboard focus as well as hover. Count hover only on devices that can hover.
- Dimmed text stays readable.
- Prefer opacity and scale. Blur costs more, and the cost grows with the blurred area.
- A zero-JS version is a scoped `:has()` rule. One shipped example is 0 B of JavaScript and 4.9 kB of CSS, with `:has()` as Baseline.

## Morphing pill

One element reshapes from a compact label into an expanded view. Use it for live activity, composers, notifications, or now-playing. The compact form must already say the state.

- The compact trigger has an expand and collapse name. Escape collapses. Reduced motion skips the reshape and still changes state.
- Do not lose focus when the layout changes.
- Keep the expanded content light. Layout animation measures on every change.

## Floating form labels

The label sits in the field and moves above the value on focus or when the field is filled. Use it on short sign-in, checkout, and settings forms.

- Keep a real `<label>` with a matching `for`. A placeholder is never the only name.
- Put the input before the label. Move the label with `:focus` and `:not(:placeholder-shown)`.
- Turn the transition off under `prefers-reduced-motion`.
- Check large text (the label must not clip), autofill, and prefilled values.

## Physics footer

Footer items fall, stack, and can be thrown. Once per site. It needs a calm resting state; otherwise it is a gimmick.

- Keep real elements so links and text stay readable and keyboard focus still works.
- Under reduced motion, render the pile already settled.
- Never take vertical scroll. On draggable regions set `touch-action: pan-y pinch-zoom` and register no wheel listener. A vertical swipe always scrolls.
- Start the simulation only when the footer scrolls into view. Let it sleep once settled. At rest it reads and writes nothing.
- Cap the object count. Lazy-load the physics library.

## Live cursor labels

A small name tag follows each remote cursor. Colour plus name keeps people distinguishable. Use it in collaborative tools and multiplayer demos only.

- Treat the labels as decoration. They never carry unique information.
- Let people opt out of showing their cursor. Ease cursor motion down under reduced motion.
- Throttle pointer updates. Render only cursors that are on screen (drop null or off-screen cursors).
- Decide the privacy story before adding a realtime backend. Skip the pattern on touch.

## Shared rules

These apply to every pattern above. General motion and visual rules stay in the other skills.

- Design the resting frame first. Every pattern reads correctly with no motion.
- Interactive pieces cover default, hover, focus-visible, pressed, selected, disabled, loading, and error. Static labels skip hover and focus.
- Use native `button` and `a` elements. A visible focus ring stays on every interactive element.
- Target 44 to 48 px for anything tappable.
- Text contrast is at least 4.5:1. Chip labels and UI components are at least 3:1. Recheck hover, selected, and disabled, in both themes.
- Never use color alone. Pair state with an icon, a shape, or text.
- Under `prefers-reduced-motion`, keep the state change and drop the flourish.
- Gate hover-only effects (magnetic buttons, sibling dimming) behind `(hover: hover)` and `(pointer: fine)`.
- Prefer opacity and scale to blur. Scope `:has()`. Lazy-load animation and physics libraries. Test on a mid-range phone, not only a laptop.

If you need named motion tokens for these controls: fast 150ms, base 250ms, slow 400ms, one ease-out for enter, one gentle ease-in for exit, one non-bouncy spring. Small color and opacity changes stay in the 150–300ms range from motion-micro-interactions. Loop only for live status.

## 1-bit variant

On a 1-bit surface, state moves to shape and pattern, which is why several of these get clearer. Follow [`1-bit-pixel-style`](../1-bit-pixel-style/SKILL.md) for ink, paper, pixel type, hard offset shadows, and stepped easing. For these patterns specifically:

- Status pills: a 1px black border and a hard offset shadow. State is a glyph plus a dither fill, not a tint. Pending is dotted, Approved is solid, Not started is empty.
- Physics footer: pixel bricks or tags in two colors, no soft shadows.
- Tooltips and chips: square corners, a mono or pixel face, and step-based easing so motion ticks instead of gliding.
- Cursor labels: black-on-white name boxes. Distinguish people by cursor shape, not by color.
- Sibling dimming: a dither overlay on the dimmed items, not a blur.

## Do / don't

- Do: pair a status icon with a short text label, and keep static pills out of the tab order.
- Do: make a tag and a chip look like different objects.
- Do: put the accessible name on the control. Use a tooltip only for something the user can live without.
- Do: leave the physics asleep at rest, and leave vertical scroll alone.
- Don't: give a static label a hover or focus style.
- Don't: hide the only label for an icon button inside a tooltip.
- Don't: rely on `interestfor` or anchor positioning without a fallback and a cross-browser check.
- Don't: run a magnetic effect, a blur, or a physics simulation on every element, or while it is off screen.

## Review checklist

- [ ] The pattern matches the job. A physics footer appears at most once on the site. A magnetic or stretchy treatment is limited to one primary call to action.
- [ ] Status pills use an icon and text. Static pills are not focusable.
- [ ] Tags and chips are visually distinct. Selection is visible beyond color. Default density does not push chip targets under 48 by 48 CSS px.
- [ ] Text is at least 4.5:1. Chip labels and UI parts are at least 3:1, including hover, selected, disabled, light, and dark.
- [ ] Tooltips are secondary. Icon buttons have real names. Escape dismisses. `interestfor` has a fallback.
- [ ] Segmented controls are a tablist with arrow keys. The selected state reads without the sliding pill. Each control has its own layout id.
- [ ] Magnetic buttons and sibling dimming are gated on `(hover: hover)` and `(pointer: fine)`. Keyboard focus is covered where the effect matters. The hit area does not move.
- [ ] Reduced motion keeps the state and drops the flourish. A physics footer renders already settled, sleeps at rest, and does not register a wheel listener. Draggable regions use `touch-action: pan-y pinch-zoom`.
- [ ] Cursor labels are decorative, opt-out, throttled, and limited to on-screen cursors.
- [ ] Floating labels use a real label with `for`. The placeholder is not the name. The transition is off under reduced motion. Large text, autofill, and prefilled values still show the label.
- [ ] Focus rings are visible. Focus is never trapped in a decorative effect.
- [ ] `:has()` is scoped. Large areas are not blurred. Animation and physics libraries are lazy-loaded.
- [ ] Checked with keyboard only, a screen reader, 200% zoom, large text, reduced motion, and a touch scroll through any effect. `interestfor` and anchor positioning are checked in Chromium, Safari, and Firefox.
- [ ] On a 1-bit theme, state is glyph and dither, tooltips and chips are square, cursors differ by shape, and dimming is a dither overlay.

## Sources

Distilled from the 2026 patterns report: https://cursor.com/canvas/store-796f78df-b66c-4e4f-8eaa-62fc4f58db5c/48f55a9a-fa7d-4ca6-97ac-3c40e9c14691

The notes above are grounded in these sources. Ratings of effort and delight in the report are judgement, not measured benchmarks. Two Figma community kits turned up in search and were not opened, so they are not listed here.

- Clean labels (the status-pill reference): https://x.com/AdityaSur11/status/2129146262712615411
- Interactive lego footer: https://x.com/AdityaSur11/status/2130927999658959268
- Brickyard footer demo: https://brickyard-footer.vercel.app/
- Interactive Lego brick footer: https://vibrant.design/feed/iu7nbpq-interactive-lego-brick-footer
- Falling tag pile: https://www.madeforaward.com/ui/interactions/falling-tag-pile
- Gravity footer (touch-safe): https://movingparts.supply/components/gravity-footer/
- physics-footer (vanilla JS and Matter.js): https://github.com/tahabakri/physics-footer
- Pastel status badges and the contrast figures: https://www.danielarbabian.com/crafts/status-badges
- Status badge set: https://ref.theseeker.io/en/r/12717
- Status badges, light and dark (pointer only; the page did not return the design): https://dribbble.com/shots/27313053-UI-status-badges-made-in-Framer-Light-dark-mode-tags
- Status pill and live variants: https://bds.base.org/docs/product/status
- Badge component: https://ui.shadcn.com/docs/components/base/badge
- Chips accessibility (3:1 label contrast, 48 by 48 CSS px): https://m3.material.io/components/chips/accessibility
- Pills, tags, and chips collection: https://dribbble.com/matildakingoriah/collections/7766938-Pills-Tags-Chips
- Interest invokers: https://web.dev/articles/taking-interest
- CSS anchor positioning: https://developer.chrome.com/docs/css-ui/anchor-positioning-api
- Tooltip guidance: https://developer.chrome.com/docs/modern-web-guidance/guides/ui-components/tooltip
- Animated tooltip: https://goodui.dev/components/overlays/tooltip-animated
- Live cursors: https://liveblocks.io/docs/tutorial/react/getting-started/live-cursors
- Presence: https://liveblocks.io/docs/products/sync/presence
- Sliding tabs: https://motion.dev/examples/react-smooth-tabs
- Segmented control anatomy: https://godui.design/docs/lab/navigation/segmented-control/learn
- Color-adaptive tab bar: https://x.com/trymarked/status/2131103459273298108
- Theme switcher: https://x.com/AdityaSur11/status/2129070762279752069
- Magnetic button (strength 0.3, pointer and reduced-motion gates): https://smoothui.dev/blog/building-magnetic-button
- Magnetic buttons: https://tympanus.net/codrops/2020/08/05/magnetic-buttons/
- Stretchy button: https://x.com/AdityaSur11/status/2129599245430714638
- Sibling blur on a dashboard: https://x.com/sonia_axion/status/2127104439731573036
- Blurred quick-action menu: https://x.com/trymarked/status/2127479571427606785
- Focus siblings (zero JS): https://moonarc.dev/components/focus-siblings/
- Morphing reply bar: https://x.com/trymarked/status/2130983408058736750
- Dynamic island: https://easeui.dev/components/motion/dynamic-island
- Dynamic island (shadcn registry): https://spark-ui-olive.vercel.app/docs/components/dynamic-island
- Floating labels in CSS: https://www.itechguides.com/float-labels-with-css-a-css-only-pattern-that-keeps-forms-accessible/
- Text fields accessibility: https://md3.io/components/text-field/accessibility/
- Floating label component: https://swishui.dev/p/floating-label
- 1-bit CSS library: https://1bit-ui.wavebeem.com/docs/
- 1-bit homepage source: https://github.com/xinrui-z/xinrui-z.github.io
- Pixel-sphere thinking states: https://x.com/trymarked/status/2130621019073229225
