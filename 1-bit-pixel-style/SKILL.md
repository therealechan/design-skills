---
name: 1-bit pixel style
description: >-
  Use when designing, reviewing, or building a page, site, or UI in the 1-bit
  black-and-white pixel style: pixel fonts, chunky black-bordered window panels
  with hard offset shadows, dither patterns instead of grays, retro-game charts,
  and stepped motion.
---
# 1-bit pixel style

Black ink on white paper, like an old monochrome screen. Clean, calm, and playful in a retro-game way. Tone comes from dither patterns, never from gray fills or gradients.

Reference: Xinrui Zhou's personal homepage, https://xinrui-z.github.io (source https://github.com/xinrui-z/xinrui-z.github.io, code MIT). If you build directly on that code, credit it as the author asks: "Design based on xinrui-z.github.io by Xinrui Zhou (https://github.com/xinrui-z/xinrui-z.github.io)". Never reuse the author's personal content, writing, pixel portrait, or walker sprite; draw your own.

## 1. Color

Light (default):
- paper `#ffffff`, ink `#111111`
- ink-soft `#3a3a3a` (body copy), muted `#666666` (labels, captions), faint `#c8c8c8`

Dark (follow `prefers-color-scheme`, plus a manual toggle):
- paper `#0e0e0e`, ink `#f0f0f0`
- ink-soft `#cccccc`, muted `#9b9b9b`, faint `#3c3c3c`

Rules:
- No accent colors, no colored fills, no soft shadows, no blur, no gradients, no rounded corners. Radius is 0 everywhere.
- Gray tones are allowed only for text hierarchy. Any shaded area is a dither pattern.
- Small "screen" elements (such as a portrait) may stay black-on-white in dark mode, like a lit display.
- Selection, hover and the current nav item invert: ink background, paper text.

## 2. Type

Four Google Fonts, each with one job:
- **Silkscreen** (fallback Courier New): tiny uppercase labels, wordmark, nav, panel titles, eyebrows. 10 to 13px, letter-spacing .04 to .06em.
- **Pixelify Sans** 500 (fallback Silkscreen): headings, big greeting, index row names. Hero h1 about 54px desktop, 44px tablet, 34px phone. Page h1 about 48px. Section h2 26px.
- **IBM Plex Mono** 400/500: body and reading text, 15px/1.7. Prose 16px/1.8.
- **Jersey 15**: big counters and tallies (chosen because its 5 never reads as S). Large number about 68px, secondary stats about 29px. Use tabular numerals.

For Chinese or Japanese text, these pixel fonts have no CJK glyphs. Pick a pixel CJK face or fall back to a monospace CJK font, and keep the same role split.

## 3. Layout

- Page max width 1040px, padding 28px 32px 40px (18px 16px on phones under 520px).
- Prose pages keep a narrower 656px column inside the same frame, so the masthead and footer never move between pages.
- Masthead: pixel uppercase wordmark on the left, uppercase nav on the right, 2px ink rule underneath. Current page is an inverted block.
- Home hero: two columns (about 1.3fr / .7fr). Left holds the portrait card, an eyebrow, the greeting and a short intro. Right holds a "Now" status panel.
- Below the hero, one feature panel (the "one loud thing"), then an index menu, then the footer.
- Eyebrow: uppercase pixel label in muted, preceded by a 6px ink square.

## 4. Components

**Window panel** (portrait card, timeline, globe):
- 2px solid ink border, hard offset shadow `6px 6px 0 ink` (4px on phones). No blur.
- Title bar: either a filled ink bar with paper uppercase pixel text (portrait, Now), or a plain bar with a bottom 2px rule holding a label, a striped rule, a range and a small square button.
- Striped rule: `repeating-linear-gradient(to bottom, ink 0 2px, transparent 2px 4px)`, about 10px tall, filling the gap between title and range.

**Status panel** (Now): 2px ink border, filled ink header with title left and a small date right. Rows are label (uppercase pixel, muted, about 78px) plus value, separated by `1px dashed muted`.

**Index menu**: rows divided by 1px or 2px ink lines. Each row has a hidden `>` cursor, a Pixelify name (about 24px), and a short muted description on the right. On hover or focus the whole row inverts and the `>` appears and blinks.

**Cards and groups**: 2px ink border, filled ink title bar for groups, dashed divider above notes.

**List bullets**: 6px ink squares.

**Buttons**: square, 2px ink border, invert on hover. Small icon buttons are 26px squares; touch targets at least 44px on phones.

**Links**: ink, 2px underline, 4px offset. Hover inverts.

**Focus**: `outline: 2px solid ink; outline-offset: 3px`.

## 5. Dither patterns

Use these instead of gray fills, for chart series, legends, clouds and fades:
- solid ink
- checkerboard: `repeating-conic-gradient(ink 0 25%, paper 0 50%) 0 0 / 4px 4px`
- horizontal lines: `repeating-linear-gradient(to bottom, ink 0 2px, paper 2px 4px)`
- vertical lines: `repeating-linear-gradient(to right, ink 0 2px, paper 2px 4px)`
- sparse dots: `conic-gradient(at 2px 2px, #0000 75%, ink 0) 0 0 / 4px 4px, paper`
- diagonal dots on an 8px tile

Fades (for example the bottom of a sky) dither away with an ordered Bayer 4x4 matrix rather than using opacity.

## 6. Pixel art and charts

- Everything drawn snaps to a 2 CSS px pixel grid. Use `image-rendering: pixelated` on canvas and `shape-rendering: crispEdges` on SVG.
- Art is ink and paper only: portraits, small characters, clouds, icons.
- Charts look like a retro game screen: dashed muted gridlines (`stroke-dasharray: 2 4`), 2px ink axis, dithered bars with 2px ink outlines, small pin or square markers, uppercase pixel year labels.
- A "now" cursor blinks. A small pixel character can walk along the axis to "now" when the chart plays.
- Maps and globes are dot-matrix: square dots for land, bigger squares for more of something.
- Hovering or selecting one item dims the others to about .2 opacity and thickens or underlines the selected one. Details appear in a "lens" strip under the chart; on phones it becomes a bottom sheet with a 4px shadow.
- Legends use small pattern swatches and a hint such as "Tap anything for details."

## 7. Motion

- Stepped, not smooth: `steps()` timing, for example `.2s steps(4)` for sheets, `.45s steps(3)` for staggered reveals, `.15s steps(2)` for hovers.
- Blink: `1.1s steps(1) infinite`.
- Counters flip by briefly inverting the changed digits. New log lines type in with a stepped clip-path.
- Ambient canvas animation runs at about 30 fps, calm scenes at about 10 fps.
- Honor `prefers-reduced-motion: reduce` by turning off all animation and transitions; moving characters simply stand still.

## 8. Optional live touches

- A weather sky behind the top of the front page, drawn 1-bit on canvas (rain, snow, fog, clouds, storm, stars on a clear night), dithering away at the bottom. Give visitors a small `[hide]` toggle.
- A live counter or visit log that updates in place.

## 9. Checklist before handing off

- Only ink, paper and text-hierarchy grays; shaded areas are dithered.
- Zero radius, 2px borders, hard offset shadows only.
- Pixel fonts on labels and headings, mono for body.
- Hover and current states invert; focus is visible.
- Motion is stepped and respects reduced motion.
- Dark mode swaps ink and paper and keeps the same rules.
- Works on a phone: single column, smaller shadows, 44px touch targets.
- Any borrowed code is credited; no personal art or content copied from the reference.
