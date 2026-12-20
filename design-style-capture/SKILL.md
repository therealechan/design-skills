---
name: design-style-capture
description: Use when a project, page, or component ends up looking good and should be kept as a reusable style, when the user corrects a design choice and wants it remembered, or when asked to write, refresh, or check a DESIGN.md or style pack. Trigger on "save this style," "capture the design," "write DESIGN.md," "remember this design rule," or starting a new project that should match an earlier one.
---

# Design style capture

A good design that is not written down gets rebuilt from memory, and the agent repeats the same mistakes. Capture it as one `DESIGN.md` per project or style: exact tokens plus the reasoning behind them, in Google's DESIGN.md format. Rules come from what the user chose or confirmed, not from generic best practice.

Use [`ui-visual-craft`](../ui-visual-craft/SKILL.md), [`motion-micro-interactions`](../motion-micro-interactions/SKILL.md), and the other design skills for how to build. This skill only says how to record a style so the next build matches it.

## When to capture

- When a project or screen is finished and the user calls the design good, offer to write or refresh its `DESIGN.md`.
- When the user corrects a design choice during a build (a value, a treatment, a rejection), collect it as a candidate rule (see "Turn corrections into rules").
- When a new project should match an earlier one, start from that project's `DESIGN.md` instead of describing the style again.

## Where it lives

- Project style: `DESIGN.md` at the project root. If the project has a `CLAUDE.md` or `AGENTS.md`, add the line `Before building or changing UI, read DESIGN.md.` so agents load it.
- Reusable style shared across projects (for example the 1-bit pixel style): a style pack in the design-skills repo, with its `DESIGN.md`, 5-8 primitive component examples, and 1-2 screenshots, next to the skill that describes it.

## DESIGN.md format

Follow the section order of the Google DESIGN.md spec. Omit sections that do not apply. Do not reorder them.

1. `Overview`
2. `Colors`
3. `Typography`
4. `Layout`
5. `Elevation & Depth`
6. `Shapes`
7. `Motion & Micro-interaction`
8. `Voice & Content Strategy`
9. `Components`
10. `Do's and Don'ts`

- Put machine-readable tokens in YAML frontmatter: `name`, `description`, `colors`, `typography`, `rounded`, `spacing`, `components`. Components may reference tokens with `{colors.primary}`-style paths. Put motion, shadow, and breakpoint tokens in their prose sections as a fenced `yaml` block.
- Tokens hold the values. The prose says where and why each one is used, and where it must never appear.
- Give each color a descriptive name (`paper`, `ink`) and one line on its role and limits.
- In `Overview`, anchor the style to one specific reference (for example "a 1970s university lecture handout" or "a 1-bit Game Boy screen"), not a list of adjectives. "Modern, clean, premium" describes a region and produces generic output.
- Keep `Do's and Don'ts` short and specific. A long list usually means the overview was too vague.
- When a component or example lives in a file, point to it with an external reference written as a code span, for example `@components/button.html`, resolved from the folder that holds `DESIGN.md`.
- Record only tokens and components the project actually uses. Do not invent values.

## Write or refresh from code

1. Scan in this order: CSS custom properties, Tailwind theme, CSS-in-JS theme, token files, core components, global stylesheet, then computed styles in the browser.
2. Map what you find to color roles, type roles, spacing, radii, shadows (or state that the design is flat), and recurring components with their states.
3. Ask the user for what code cannot show: the reference or north star, the mood, and visual rejections. Ask at most a few questions.
4. If `DESIGN.md` already exists, do not overwrite it. Show it and offer refresh, merge, or overwrite.
5. Run `npx @google/design.md lint DESIGN.md` and fix errors and warnings (broken token references, component color pairs under 4.5:1, sections out of order, colors without a `primary`, missing typography).
6. When changing an existing `DESIGN.md`, run `npx @google/design.md diff DESIGN.md.old DESIGN.md` to show token-level changes. The command exits 1 if lint errors or warnings increased.

## Turn corrections into rules

1. Collect corrections from the conversation: explicit corrections, silent edits the user made to your output, repeated nudges (record where they landed, not each step), reverts or rejected variants, and confirmed non-obvious choices. Skip functional bugs and content specific to one screen.
2. Keep a correction only if a fresh agent building a different component in the same project would make the same mistake.
3. If an existing rule already covers it and failed, make that rule stricter (a value, a token, "never") instead of adding a duplicate. If it contradicts, show both and let the user choose.
4. Write the rule at the class level ("raised surfaces use `shadow-raised`, never a solid border"), not for one instance and not as a blanket ban.
5. Record the why in the user's words. If the user gave no reason, mark your proposed reason *inferred* and get it confirmed.
6. Only the user's taste becomes a rule. Do not add rules because they seem like good practice.
7. Propose the rules in a table (what the user said, rule, why, where) and write only what the user approves.

Entry format:

```md
## Surfaces

- **Raised surfaces (cards, popovers, menus) use `shadow-raised`, never a solid border.**
  Why: a solid border makes a raised surface look flat and heavy.
  <!-- 2026-12-20: "no, semi-transparent shadow, not a border" -->
```

- When a violation can be found by matching code (a banned value, a raw hex instead of a token), propose a lint rule, token restriction, or test as well as the one-line rule.
- Write each rule so an agent that was not in the conversation understands it. Name the component class, value, token, or file. No "like we discussed."

## Review checklist

- [ ] `DESIGN.md` follows the spec section order and lints without errors.
- [ ] Every token in prose matches the frontmatter value.
- [ ] Overview names a specific reference, not only adjectives.
- [ ] Each rule traces to a user choice or the built design, and carries a why.
- [ ] Do's and Don'ts are short, specific, and use real values.
- [ ] Existing `DESIGN.md` was shown before any overwrite.
- [ ] Agents are pointed to `DESIGN.md` from `CLAUDE.md` or `AGENTS.md` when those exist.

## Sources

- DESIGN.md format, section order, lint, diff, and export: https://github.com/google-labs-code/design.md (docs/spec.md)
- Specific references over adjectives, and negative constraints: https://github.com/google-labs-code/design.md (PHILOSOPHY.md)
- Generating DESIGN.md from code, and asking for qualitative language: https://github.com/pbakaus/impeccable (skill/reference/document.md)
- Turning session corrections into rules with their why: https://github.com/emilkowalski/skills (skills/learn-taste)
