---
name: ui-visual-craft
description: Use when designing, reviewing, or implementing user-facing UI — pages, marketing sites, app chrome, components, or visual polish — especially when an agent is generating interfaces and must avoid generic "AI slop." Trigger on layout, typography, color, spacing, visual hierarchy, component styling, or "make it look better."
---

# UI visual craft

Default to a calm, deliberate interface. Beauty comes from spacing, hierarchy, and a few precise details — not from extra labels, decoration, or a generic AI aesthetic.

## Layout and spacing

- If a screen feels "off" and the reason is unclear, fix spacing first: padding, gaps, alignment, and density. Do not add new chrome or color until the rhythm is even.
- Use a consistent spacing scale (e.g. 4/8 px). Related elements sit closer; distinct sections get a clearly larger gap.
- Let the layout explain the structure. Do not add unnecessary secondary labels, helper captions, or descriptive filler under every heading or metric.
- Prefer a clean, quiet sidebar and frame. Navigation should recede so content can lead.
- Alignment and visual weight should make the primary action obvious without a supporting paragraph.

## Typography

- Establish a tight hierarchy: one display/title style, one body style, one meta/label style. Do not invent a new size or weight for each block.
- Pair Latin and CJK on purpose. If the Latin face is technical or geometric (e.g. a DIN-like grotesque), use a CJK companion designed to match it — not the system default.
- Give titles enough size contrast against body text. Labels should be smaller and quieter, not bolder copies of the title.
- Keep line length readable (~45–75 characters for body). Do not set dense paragraphs full-bleed on a wide canvas.

- When a short heading leaves one word alone on its last line, use `text-wrap: balance`. When a short description ends in an awkward last line, use `text-wrap: pretty`. Do not hard-code line breaks that only work at one width.
- When bold text or a large display face looks clipped, check fixed heights and line-height before shrinking the size. Do not apply display tracking to body copy, and keep tracking no tighter than -0.04em.
- On macOS, compare default rendering with `-webkit-font-smoothing: antialiased` at the intended size before switching. Antialiasing can make thin strokes harder to read.

## Color

- Commit to one coherent palette per surface. Balance intense accents against softer, deeper fields so neither fights the other.
- Use a family of related hues (for example a disciplined range of blues) rather than a new hue for every category.
- Accents are scarce: one strong color for the primary action or the single most important state. Neutral surfaces do the rest of the work.
- Check contrast for text and key controls. Decorative color that fails contrast is not a palette, it is noise.

- On a colored surface, tint secondary text from that surface's hue or the foreground color. Do not put gray text on a colored surface.

## Components and finish

- When choosing between two treatments, prefer the cleaner one.
- Quality often lives in small material cues: a 1px stroke, a tight inner glow at the top of a card, and layered (not blob-like) shadows. Use them sparingly and consistently.
- Buttons, inputs, and cards should share radius, stroke, and shadow language. Do not mix soft glass, hard bevels, and flat fills in the same view.
- Use a consistent icon set (shared stroke width and optical size). Prefer a real icon library over improvised SVGs or generic emoji.
- Micrographics and ornamental marks are optional emphasis, not a background texture for every panel.

### Optical alignment and nested corners

- When a rounded element sits inside another rounded element with an even inset up to about 24px, set `outer radius = inner radius + padding + outer border width`. Do not give both layers the same radius. When the inset is larger or deliberately asymmetric, choose each radius on its own.
- When an icon still looks off-center after its box is centered, compare the empty space on each side at the rendered size. A trailing icon with extra whitespace can take about 2px less padding on that side (use logical padding). Shift a play triangle 1-2px toward its point, and keep the button and hit area centered. If one glyph looks wrong everywhere, fix its SVG viewBox instead of offsetting every instance.
- Match an icon's stroke to the weight of the text beside it, and size inline icons to the text's cap height (about 1em-1.25em). Test icons at the smallest size they render, often 16px.
- When a photo blends into its background, add a 1px inset outline: black at about 10% in light mode, white at about 10% in dark mode. Skip it on transparent logos and cut-out art.

### Keeping the layout still

- When a button label changes between states (Save / Saving..., Copy / Copied!), stack every label in one grid cell (`display: inline-grid`, each label `grid-area: 1 / 1`) and hide the inactive ones with `visibility: hidden`, so the button keeps the width of its longest label and its neighbors do not move. Size for the longest translation.
- When a label turns bold on hover, selection, or the active tab, reserve the bold width with a hidden bold copy (`::after { content: attr(data-text); font-weight: 600; visibility: hidden; height: 0; }`).
- When a state adds a border on hover, focus, or selection, keep a transparent border in every state, or use `outline` or `box-shadow`, so the element does not nudge 1-2px.
- Reserve one line under each form input for its validation message, so an error does not push the submit button.
- When a dialog or menu locks page scroll, keep the scrollbar gutter (`scrollbar-gutter: stable` on `html`) so the page does not jump sideways.
- In a flex row, put `min-width: 0` on the text column and `flex-shrink: 0` on its action, so a long filename truncates instead of pushing the action off screen. If the end of the text is what tells items apart, keep the suffix or allow wrapping.
- Content that moves because the user asked for it (opening an accordion, expanding a row) is expected. Content that moves on its own (data arriving, a font swapping, a banner appearing, a result landing a second after the click) is a layout shift: reserve the final space instead of hiding, fading, or delaying the content.

### States to check

- Follow each control through hover, focus-visible, pressed, disabled, loading, empty, error, and success. A control that appears on hover must also appear on keyboard focus and be reachable on touch.
- Aim for hit areas of 44x44px on touch and at least 40x40px in dense desktop UI. Extend a small icon button's target with an invisible pseudo-element without moving its neighbors, and check that adjacent targets do not overlap.
- If a decorative fade, glow, or gradient covers the edge of a control, give the decoration `pointer-events: none`.
- Theme text selection, caret, scrollbars, focus rings, and underline offset from the palette instead of leaving browser defaults.

## Copy

- Cut words that the layout already communicates. A clear structure beats a subtitle under every title.
- Name actions as verbs the user will do. Error and empty states should say what happened and what to do next — once.

## AI-slop tells to refuse

These are defaults, not laws. A brief or a committed style that asks for one wins, except where marked ban. Unchosen, replace the element.

- An eyebrow or kicker label above a heading (ban: delete the label).
- Section numbers (01 / 02 / 03) unless the sequence carries needed information.
- Same-size icon + heading + text card grids used as page structure. Nested cards are always wrong.
- The hero-metric template: one big number, a small label, supporting stats, and an accent.
- Gradient text. Use weight or size for emphasis.
- Glass and blur as decoration rather than a specific effect.
- A colored bar down one side of a rounded box, in any color or state. Use a full border, a tint, or a leading icon.
- Hard offset shadows (`box-shadow: 4px 4px 0`) outside a deliberately neobrutalist or pixel style such as [`1-bit-pixel-style`](../1-bit-pixel-style/SKILL.md).
- Sparklines, progress rings, and soft-shadowed rounded rectangles standing in for real content.
- Monospace as a "technical" costume rather than for code, data, or measurement.
- A 1px border plus a wide soft shadow on the same card. Declare elevation once.
- Stripe or grid backgrounds (`repeating-linear-gradient`) unless the surface is really a canvas, map, blueprint, or measuring tool.
- Light or dark chosen by product category instead of the real use scene (who, where, ambient light).
- A modal for a task that needs neither interruption nor protected focus.

## Do / don't

- Do: fix uneven padding and alignment before changing colors or adding illustrations.
- Do: one primary button per region; secondary actions visually quieter.
- Do: leave empty space around the main content so the eye can rest.
- Don't: stack badges, helper text, icons, and tooltips on the same control "for clarity."
- Don't: default to the usual AI-generated look (inter-like type everywhere, purple gradients, glassmorphism on every card, sparkle icons, evenly mediocre spacing).
- Don't: invent a second accent color to "add interest" when the hierarchy is still weak.
- Don't: let a state change (label swap, bold, error message, border) move neighboring elements.
- Don't: "fix" a layout shift by hiding, fading, or delaying the content that moves.

## Review checklist

- [ ] Spacing is consistent; nothing feels accidentally cramped or stranded.
- [ ] Hierarchy is readable in a 3-second squint test (title, body, meta).
- [ ] No redundant secondary labels or captions.
- [ ] Palette is coherent; accent color is used rarely and on purpose.
- [ ] Text contrast is sufficient on all surfaces, including hover/disabled states.
- [ ] Sidebar, header, and chrome are quieter than the content.
- [ ] Components share radius, stroke, and shadow rules.
- [ ] The screen does not look like generic AI UI, and none of the unchosen AI-slop tells above remain.
- [ ] Nested rounded corners are concentric; icons are optically centered and match the text weight.
- [ ] Label changes, bold states, errors, and state borders do not move neighbors.
- [ ] Hover, focus, pressed, disabled, loading, empty, and error states were checked; hit areas are large enough.

## Sources

Principles above are grounded in these bookmarked posts, plus standard typography, spacing, and contrast practice.

- Spacing as the usual reason a UI feels off: https://x.com/MichaelFilipiuk/status/2111383736243859714 and https://x.com/slashui/status/2111804005504422276
- Cut secondary labels; let the layout explain (and avoid AI slop): https://x.com/luinlee/status/2113085361836744764
- Prefer the cleaner option: https://x.com/sucodeee/status/2126657120846393834
- Sidebars should stay clean: https://x.com/volkanakielle/status/2125313963537596787
- Card finish (inner glow, 1px stroke, layered shadows): https://x.com/Kubai087/status/2116365715943170184
- Palette: balance vivid accents with soft, deep tones: https://x.com/AlexCristache/status/2123104679982760092
- Related hues as a family: https://x.com/aestheticwabi/status/2126329243172839705
- Pair a technical Latin face with a matching CJK companion: https://x.com/Jackywine/status/2117880259546862061
- Agent-ready icon libraries beat one-off icons: https://x.com/dingyi/status/2120079767814996447
- AI-generated sites often look the same unless a design skill constrains them: https://x.com/yihui_indie/status/2119052258629341520
- AI-slop tells and the craft floor: https://github.com/pbakaus/impeccable (skill/reference/craft-floor.md)
- Concentric radii, optical alignment, image outlines, icon weight: https://github.com/jakubkrehel/make-interfaces-feel-better
- Layout shift from labels, numbers, borders, and scrollbars: https://github.com/emilkowalski/skills (skills/fix-layout-shift)
- Capturing a project's look as DESIGN.md: see [`design-style-capture`](../design-style-capture/SKILL.md)
