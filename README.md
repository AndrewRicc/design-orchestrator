# design-orchestrator

A Claude skill that directs other design skills and stops your UI from looking AI-made.

- **Routes** each task to a specialist skill: interfaces, charts, posters, copy.
- **Flags 20 slop indicators** such as pill badges everywhere, purple gradients and cards inside cards, then gives 20 fixes.
- **Sets 20 motion rules** for durations, easing and direction, and respects `prefers-reduced-motion`.
- **Runs a final pass** before delivery.

## Install

```sh
npx skills add AndrewRicc/design-orchestrator --skill design-orchestrator -g
```

Or copy `skills/design-orchestrator/` into `~/.claude/skills/` and start a new session.

## Companion skills (optional)

Installed separately. A missing one is skipped.

| Skill | How to get it |
|---|---|
| impeccable | `npx skills add pbakaus/impeccable@impeccable -g` |
| canvas-design | `npx skills add anthropics/skills@canvas-design -g` |
| dataviz, artifact-design | Provided by Claude, not available everywhere |
| humanizer | Separate plugin |

## License

[MIT](LICENSE)
