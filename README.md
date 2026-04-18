# view-builder-skill

A Claude Code marketplace that hosts the **view-builder** skill — a 12-phase, multi-lens, parallel-research workflow for building opinionated, uncertainty-honest views on any topic.

## Install

```
/plugin marketplace add ahmadzaidi12/view-builder-skill
/plugin install view-builder
```

Then trigger it in Claude Code with prompts like *"build me a view on X"*, *"develop a thesis on Y"*, or *"what's your take on Z"*.

## What's inside

- [`plugins/view-builder`](plugins/view-builder) — the skill itself (12-phase workflow + persistent lens library).
- [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json) — marketplace manifest.

See [plugins/view-builder/README.md](plugins/view-builder/README.md) for the full write-up.

## License

MIT
