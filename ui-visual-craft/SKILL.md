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

## Color

- Commit to one coherent palette per surface. Balance intense accents against softer, deeper fields so neither fights the other.
- Use a family of related hues (for example a disciplined range of blues) rather than a new hue for every category.
- Accents are scarce: one strong color for the primary action or the single most important state. Neutral surfaces do the rest of the work.
- Check contrast for text and key controls. Decorative color that fails contrast is not a palette, it is noise.

## Components and finish

- When choosing between two treatments, prefer the cleaner one.
- Quality often lives in small material cues: a 1px stroke, a tight inner glow at the top of a card, and layered (not blob-like) shadows. Use them sparingly and consistently.
- Buttons, inputs, and cards should share radius, stroke, and shadow language. Do not mix soft glass, hard bevels, and flat fills in the same view.
- Use a consistent icon set (shared stroke width and optical size). Prefer a real icon library over improvised SVGs or generic emoji.
- Micrographics and ornamental marks are optional emphasis, not a background texture for every panel.

## Copy

- Cut words that the layout already communicates. A clear structure beats a subtitle under every title.
- Name actions as verbs the user will do. Error and empty states should say what happened and what to do next — once.

## Do / don't

- Do: fix uneven padding and alignment before changing colors or adding illustrations.
- Do: one primary button per region; secondary actions visually quieter.
- Do: leave empty space around the main content so the eye can rest.
- Don't: stack badges, helper text, icons, and tooltips on the same control "for clarity."
- Don't: default to the usual AI-generated look (inter-like type everywhere, purple gradients, glassmorphism on every card, sparkle icons, evenly mediocre spacing).
- Don't: invent a second accent color to "add interest" when the hierarchy is still weak.

## Review checklist

- [ ] Spacing is consistent; nothing feels accidentally cramped or stranded.
- [ ] Hierarchy is readable in a 3-second squint test (title, body, meta).
- [ ] No redundant secondary labels or captions.
- [ ] Palette is coherent; accent color is used rarely and on purpose.
- [ ] Text contrast is sufficient on all surfaces, including hover/disabled states.
- [ ] Sidebar, header, and chrome are quieter than the content.
- [ ] Components share radius, stroke, and shadow rules.
- [ ] The screen does not look like generic AI UI.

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
