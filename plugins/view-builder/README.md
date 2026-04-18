# view-builder

A Claude Code skill that turns a topic into a **calibrated, multi-lens, uncertainty-honest view** — not a neutral summary.

## What it does

The skill runs a 12-phase workflow:

1. **Orient** — understand the user's real question
2. **Brainstorm** — exhaustive first-principles lens enumeration
3. **Lens library** — pull & extend a persistent library of reusable lenses
4. **Meta-research** — scout the information landscape
5. **Prioritize** — pick the lenses that matter
6. **Parallel research** — one subagent per lens, in parallel
7. **Mid check-in** — course-correct before synthesis
8. **Synthesize** — stitch lenses into a coherent, opinionated view
9. **Source analysis** — quality & bias of what fed the view
10. **Metacognitive** — what might we be getting wrong?
11. **Update library** — grow the lens library for next time
12. **Deliver** — output the view and what to notice going forward

## Edge over a generic take

- **Exhaustive first-principles enumeration** of lenses *before* any research. Search results don't anchor the frame.
- **Persistent lens library** that compounds across every view you build.
- **Parallel multi-agent research** — breadth is cheap, depth per lens stays high.

## Install

```
/plugin marketplace add ahmadzaidi12/view-builder-skill
/plugin install view-builder
```

## Trigger

Say things like:

- "Build me a view on X"
- "Help me think through Y"
- "What's your take on Z"
- "Develop a thesis on…"
- "Dig into this space"
- "Help me understand the real dynamics of…"

Works across tech, markets, macro, policy, culture, personal decisions, and scientific questions.

## Layout

```
skills/view-builder/
├── SKILL.md                  # entry point
├── phases/                   # 12 phase playbooks
└── references/
    └── lens-library-seed.md  # starter lens library
```

## License

MIT
