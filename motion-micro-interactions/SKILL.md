---
name: motion-micro-interactions
description: Use when designing or implementing UI motion, micro-interactions, gestures, toasts, progress, toggles, drag-and-drop, or onboarding animation. Trigger on animation, motion, gesture, "this feels dead," or when a control should explain itself through movement.
---

# Motion and micro-interactions

Motion should explain what just happened and feel a little physical. A single well-timed detail beats animation on every element.

## Purpose

- Animate to communicate cause and effect: a file is absorbed, a mode is switched, a task advances, an agent event arrives. Do not animate to decorate.
- Put experience into the interaction detail, not into an extra screen of explanation.
- If the user would not notice the motion in real use, remove it.

- Before animating, check how often the action happens. Keyboard shortcuts, command palettes, and anything used 100+ times a day get no animation. Actions used tens of times a day (hover, list navigation, row changes) get instant or barely visible feedback. Occasional surfaces (modals, drawers, toasts) get standard motion. Rare or first-time moments (onboarding, success) are where delight belongs.
- Name the purpose before building: feedback, spatial consistency, state indication, preventing a jarring change, explanation (marketing or onboarding only), or delight (rare moments only). If none fits, do not animate.

## Physicality and metaphor

- Let the object's motion match its meaning. An upload control can stretch around a file as it passes through; a calendar can feel like a sheet, not a flat grid.
- Soft, "alive" UI is welcome when it stays precise. Stretch, fold, and fabric-like motion should still snap to a clear rest state.
- Gestures need physical follow-through: rubber banding at edges, velocity-aware dragging, and momentum that decays. A drag that dies under the finger feels broken.
- Materials can change with state (frosted glass, a highlight that travels the edge, particles that resolve into a new icon) as long as the control still reads as the same control at rest.

## Timing and restraint

- Use short, decisive durations for small UI (roughly 150–300ms for color/opacity, slightly longer for large spatial moves). Ease-out on enter and on exit.
- One hero motion per moment. Accompanying elements may fade or shift slightly; they should not run a second story.
- Respect reduced-motion preferences: keep the state change, drop or shorten the flourish.
- Looping motion is for progress or live status only. Idle decorations should not loop forever.

- Durations by element: button press 100-160ms; tooltips and small popovers 125-200ms; dropdowns and selects 150-250ms; modals, drawers, and toasts 200-500ms. Keep other UI motion under 300ms.
- Ease-out for entering and exiting, ease-in-out for movement on screen, ease for hover and color, linear only for constant motion such as progress or a marquee. Never use ease-in on UI: it starts slow at the moment the user is watching.
- Built-in CSS easings are weak for deliberate motion. Use the project's motion tokens; if none exist, add `--ease-out: cubic-bezier(0.23, 1, 0.32, 1)` and `--ease-in-out: cubic-bezier(0.77, 0, 0.175, 1)` rather than a parallel set.
- Animate `transform` and `opacity` (plus `clip-path` where it fits). Do not animate `width`, `height`, `margin`, `padding`, `top`, or `left`, except accordion height, which has no transform equivalent. Never use `transition: all`.
- Never enter from `scale(0)`. Start from `scale(0.9-0.97)` with `opacity: 0`.
- Use CSS transitions, not keyframes, for anything the user can trigger twice quickly (toasts, toggles, menus), so a reversal continues from the current position. Use springs for gestures, because they carry velocity through an interruption. Keep bounce at 0.1-0.3 and mostly out of UI.
- Popovers, menus, and tooltips scale from their trigger (`transform-origin` from the positioning primitive, for example `var(--radix-popover-content-transform-origin)`), including when the popup flips sides. Centered modals are exempt.
- Exit along the path of entry: a toast that slides in from the bottom leaves through the bottom. Use a short fixed exit distance (for example `translateY(-12px)`) rather than a percentage of the element's height.
- Use the cheapest tool that works: CSS transitions for hover, press, and toggles; CSS `@starting-style` for mount; CSS animation for predetermined motion that must stay smooth while the page loads; a motion library only for springs, layout or exit animations, and gestures.
- Gate hover motion behind `@media (hover: hover) and (pointer: fine)`, because touch fires false hovers on tap.
- For an occasional button press, a scale to 0.96 over about 150ms is enough, with a static pressed cue kept for reduced motion. Skip press scaling on repeated toolbar actions and large rows.
- Stagger only when order matters, about 30-100ms between groups, and only for occasional introductions. Keep routine screens, long lists, and frequently reopened menus immediate.
- A closed panel at zero opacity can still take keyboard focus. Use the primitive's focus handling, or set `inert` while closed and clear it on reopen. Never delay dismissal to finish an exit animation.
- For a meaningful icon swap (copy to checkmark), stack both glyphs in one fixed-size slot and keep the button's name and focus. Skip choreography for a toolbar icon that only changes color on hover.
- When feel is uncertain, replay at normal speed, then at 10% speed or 2-5x duration, to find jumps and out-of-sync properties.

## Feedback patterns

- Progress can be delightful and still clear (a smile that fills, a checklist that ticks). The indicator must still be readable as progress if the metaphor is ignored.
- Toggles and mode switches deserve a finished micro-interaction: the thumb, the icon, and the surface should all arrive together.
- Toasts and transient banners fit agent or system events. They should enter/exit quietly, stack, and never block the primary task.
- Onboarding checklists can use light motion to show remaining vs done; do not turn first-run into a cinematic every visit.

## Do / don't

- Do: make the motion describe the verb (upload, complete, switch, dismiss).
- Do: give gestures mass — velocity, overscroll, and a defined end.
- Do: design the resting frame first, then add the in-between.
- Don't: add bounce or parallax to every card and hover.
- Don't: start several long animations at once on page load.
- Don't: rely on motion alone to convey a state the user must understand at a glance.
- Don't: use `ease-in`, `scale(0)` entrances, `transition: all`, or keyframes on rapidly retriggered elements.
- Don't: animate keyboard shortcuts or actions used 100+ times a day.

## Review checklist

- [ ] Each animation has a job (feedback, orientation, or progress).
- [ ] Resting states are clear without motion.
- [ ] Timing is short and easing feels physical, not linear or bouncy-everywhere.
- [ ] Gestures support rubber banding, velocity, and momentum where dragging exists.
- [ ] Reduced-motion is respected.
- [ ] Toasts/progress/toggles are readable as status even if the flourish is ignored.
- [ ] Nothing loops without a live reason.
- [ ] Frequent and keyboard-triggered actions are instant or nearly so.
- [ ] No `ease-in`, `scale(0)`, or `transition: all`; durations fit the element and stay under 300ms outside modals, drawers, and toasts.
- [ ] Anchored popups scale from their trigger; exits follow the entry path and reverse cleanly.
- [ ] Hover motion is gated to hover-capable fine pointers.

## Sources

Principles above are grounded in these bookmarked posts, plus common motion practice (short durations, reduced motion, one purpose per animation).

- Motion that explains the action (upload button stretches around a file): https://x.com/matteodotsui/status/2126360345434587350
- Tactile material metaphor (calendar as fabric): https://x.com/AdityaSur11/status/2126700140891451530
- Fine-grained toggle feedback (frosted thumb, particles resolving into a moon, traveling highlight): https://x.com/ianneo_ai/status/2119400622961426699
- Progress as a characterful but readable indicator: https://x.com/BenLouisX/status/2123868987180384642
- Gestures with rubber banding, velocity, and momentum: https://x.com/emilkowalski/status/2119406396160540738
- UX belongs in interaction details: https://x.com/yyyole/status/2119438365435253159
- Onboarding checklist motion: https://x.com/dev_ya/status/2125424559474286937
- Agentic toasts: https://x.com/pitus_/status/2125619571705196849
- File-upload animation reference: https://x.com/dev_TEMITAYO/status/2118775706914353203
- Simple motion tools for non-specialists: https://x.com/abduzeedo/status/2115976186711134655
- Frequency gate, easing and duration tables, interruption and exit rules: https://github.com/emilkowalski/skills (skills/animate, skills/review-animations)
- Popup origins, press feedback, icon swaps, hover gating: https://github.com/jakubkrehel/make-interfaces-feel-better
