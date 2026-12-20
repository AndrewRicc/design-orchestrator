---
name: design-orchestrator
description: Umbrella design skill that routes to the best installed design skills (impeccable, artifact-design, canvas-design, dataviz, humanizer) and enforces an anti-slop checklist plus motion rules. Use it whenever you design, build, redesign, critique or polish any UI, landing page, dashboard, component, artifact, poster, chart or animation, even if the user just says "make it look good", "fix the design", "it looks AI-generated" or "add animations".
---

# Design Orchestrator

This skill does not replace the specialist skills. It picks the right one, then applies three checklists every time: what to avoid, how to fix it, and how to animate. The checklists exist because AI-generated design has recognizable tells, and users notice them instantly.

## 1. Load the specialist skill first

| Task | Skill to invoke |
|------|-----------------|
| Web/app UI: build, redesign, critique, audit, polish, design system, tokens | `impeccable:impeccable` |
| Any Artifact page (HTML published via the Artifact tool) | `artifact-design` (plus `impeccable:impeccable` for complex UI) |
| Charts, dashboards, KPI tiles, any data viz | `dataviz` |
| Posters, static art, PNG/PDF visuals | `anthropic-skills:canvas-design` |
| UI copy, headlines, marketing text | `humanizer:humanizer` after drafting (English; `matematic-humanizer:humanizer-pl` / `-pt` for Polish/Portuguese). For other languages, e.g. Italian, there is no humanizer: apply the same principles by hand (no filler, no triads, no slogans, no em-dash overuse) |

If a listed skill is not installed, skip it and apply the checklists below.

Use more than one when the task spans them (e.g. a dashboard artifact = `artifact-design` + `dataviz`). Then apply the checklists below on top of what those skills say. If they conflict, the specialist wins on its own domain; these checklists win on "does this look AI-made".

**Scale the specialist's process to the request.** `impeccable` has a full flow (interview, PRODUCT.md, direction picker, mock images, reviewer agent, DESIGN.md). Run it fully only for real product work the user wants to steer. For a quick single-file page or a component, or when the user said not to ask questions, keep its judgment (context check, direction choice, its anti-pattern checker) and skip the heavy steps: make the assumptions yourself and state them in the reply. Don't spawn reviewer agents unless the user asked for them.

**Fonts:** use the project's fonts if it has any. For a standalone page, Google Fonts is fine (Artifacts only allow Google Fonts). Mention that it needs a network connection.

## 2. Slop indicators: avoid these

Each one alone is fine in context. Several together scream "AI made this". Before shipping, scan for them and justify any that remain.

1. **Tags & pills** everywhere (status chips, "New", category pills nobody needs)
2. **Excessive italics** on random words for "emphasis"
3. **Instrument Serif** (and similar trendy display serif) as the default "elegant" headline font
4. **Negative letter-spacing** on everything, not just large display type
5. **Over-the-top detailed UI**: fake metrics, fake activity feeds, micro-details that add noise
6. **Overused dividers** between every block
7. **Many shades & opacities** of the same color instead of a real palette
8. **Containers with borders** wrapping every group (card-in-card-in-card)
9. **Overly detailed diagrams** that explain less than a sentence would
10. **Verbose, redundant text**: labels that repeat headings, subtitles that repeat titles
11. **Code breadcrumbs** (`~/app/section`, `// comments`, `<tags>`) as decoration
12. **Section numbering** (01 / 02 / 03) with no real sequence
13. **Eyebrows**: small labels above every heading
14. **Dithering** effects as decoration
15. **ASCII images/art** as decoration
16. **Squircles** everywhere
17. **Excessive monospace** fonts outside code and numbers
18. **ALL CAPS subtitles**
19. **Gradient backgrounds** (especially purple/blue mesh)
20. **Periods at the end of titles.**

## 3. Unslop: what to do instead

1. Delete filler badges.
2. Drop redundant labels: if the content explains itself, no label.
3. Un-italicize random words; emphasis only where meaning needs it.
4. Mono only where needed: code, IDs, tabular data.
5. Use a design system: one type scale, one spacing scale, defined color tokens. Reuse the project's if it has one.
6. Show the actual product, not abstract decoration or fake screenshots.
7. Enlarge the main feature; hierarchy comes from size contrast.
8. Group with spacing, not borders and dividers.
9. Make headlines specific: say what it does, for whom. No generic slogans.
10. Emphasize the CTA: one primary action per view, visually dominant.
11. Add one accent color and use it sparingly for what matters.
12. Keep icons consistent: one set, one stroke weight, one size scale.
13. Remove embellishments that don't carry information.
14. Nested radius: **inner radius = outer radius − padding**.
15. Improve text contrast (WCAG AA at minimum; no gray-on-gray body text).
16. Wrap headlines properly: `text-wrap: balance` for headings, `text-wrap: pretty` for paragraphs; no orphans.
17. Align by eye, not pixels: optically center icons, play buttons, rounded shapes.
18. Use tabular numbers (`font-variant-numeric: tabular-nums`) for any changing or aligned figures.
19. Add loading states (skeletons, spinners, disabled buttons while pending) for anything async.
20. Animate useful feedback: motion should confirm, orient or explain, never just decorate.

## 4. Motion rules

Timing and easing:
1. **Ease-out** for entrances (things arriving should decelerate).
2. Dropdowns and menus: **150–250ms**.
3. Stagger list rows by **~30ms** each.
4. On press, scale to **0.97**.
5. Stretch moving knobs/thumbs (toggles, sliders) by ~**12%** along the motion axis while moving.
6. Stagger details as they settle: container first, then content.
7. Move objects along **arcs**, not straight lines, for large movements.
8. A short **pulse** to confirm success.
9. **Ease-in-out** for elements moving from A to B on screen.
10. Popovers start at **scale 0.95**, not 0.

Spatial logic:
11. Enter **from the trigger** (transform-origin at the button that opened it).
12. Exit **to the trigger**.
13. **No bounce** on everyday UI; save spring overshoot for playful moments.
14. **Don't tween while held**: during drag, follow the pointer 1:1; animate only on release.
15. Make exits **~20% shorter** than entrances.
16. **Overlap** old and new states (crossfade), don't wait for one to finish before the next starts.
17. Use **masks/clip-path** for reveals and color transitions.
18. Swap icons with a **crossfade + slight blur** (and small scale).
19. **Rubber-band** past bounds: resistance, then spring back.
20. Shared elements across views: **reuse the same `layoutId`** (Framer Motion / Motion) so they morph instead of cut.

Always respect `prefers-reduced-motion`: replace movement with opacity changes or nothing.

## 5. Final pass before delivering

- Count the slop indicators from section 2 still present. Remove each or keep it on purpose.
- Check contrast, tabular numbers, headline wrapping, nested radii, loading states.
- Check every animation against section 4 durations and easings, and reduced motion.
- Run the copy through `humanizer:humanizer` if there's meaningful prose.
