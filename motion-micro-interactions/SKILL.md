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

## Physicality and metaphor

- Let the object's motion match its meaning. An upload control can stretch around a file as it passes through; a calendar can feel like a sheet, not a flat grid.
- Soft, "alive" UI is welcome when it stays precise. Stretch, fold, and fabric-like motion should still snap to a clear rest state.
- Gestures need physical follow-through: rubber banding at edges, velocity-aware dragging, and momentum that decays. A drag that dies under the finger feels broken.
- Materials can change with state (frosted glass, a highlight that travels the edge, particles that resolve into a new icon) as long as the control still reads as the same control at rest.

## Timing and restraint

- Use short, decisive durations for small UI (roughly 150–300ms for color/opacity, slightly longer for large spatial moves). Ease-out on enter, a hint of ease-in on exit.
- One hero motion per moment. Accompanying elements may fade or shift slightly; they should not run a second story.
- Respect reduced-motion preferences: keep the state change, drop or shorten the flourish.
- Looping motion is for progress or live status only. Idle decorations should not loop forever.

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

## Review checklist

- [ ] Each animation has a job (feedback, orientation, or progress).
- [ ] Resting states are clear without motion.
- [ ] Timing is short and easing feels physical, not linear or bouncy-everywhere.
- [ ] Gestures support rubber banding, velocity, and momentum where dragging exists.
- [ ] Reduced-motion is respected.
- [ ] Toasts/progress/toggles are readable as status even if the flourish is ignored.
- [ ] Nothing loops without a live reason.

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
