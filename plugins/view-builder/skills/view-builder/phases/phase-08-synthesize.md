# Phase 8 — Synthesize the view (produce the artifact)

Write the view to `<user-workspace>/view-<topic-slug>.md`.

**Citation discipline (strict):** Preserve inline citations from subagent returns. Every numeric claim, dated event, named entity, study, or specific company/person reference in the lens-by-lens findings, cross-lens synthesis, what-edges-out, and what-to-watch-for sections MUST have an inline markdown link `[short label](url)` to its source. If a subagent returned a number without a source, either find the source before including it or drop the claim. Vague phrasing like "studies show" or "reports indicate" without a link is not allowed. The bottom `## Sources` section is in addition to inline links, not a replacement for them.

## Artifact structure

```
# A view on [topic]

## The question
[Restate topic and goal. 1-3 sentences.]

## TL;DR
[3-5 sentences. What edges out, with uncertainty preserved. Non-dogmatic.]

## The shape of the uncertainty
[Locally persistent zones vs. humanistic zones. What data is thick vs. thin. How much weight to put on what follows.]

## Lens catalog (summary)
[List of lenses run, one line each, with a bolded takeaway per lens. This gives the reader the full map at a glance.]

## Lens-by-lens findings

### [Lens 1 name]
[2-4 paragraphs. Base rate / data points / what it suggests / where it's weak. Use subagent returns as source material but synthesize, don't just paste. Every specific number, dated event, named entity, or study reference must carry an inline `[label](url)` link.]

### [Lens 2, 3, ...]
[Same shape for each prioritized lens.]

## Cross-lens synthesis
[Where do lenses agree? Where do they conflict? Which conflicts matter? This section is where the view actually happens.]

## What edges out
[Non-dogmatic recommendation. "Given everything, X slightly edges out because..." Preserve uncertainty.]

## What to watch for
[Forward-looking. Specific variables, frontier shifts, small sensitivities. Concrete things, not vague categories.]

## Where I'd be wrong
[If the view is wrong, probably because X. What evidence would flip it. Which lens am I most over-anchored on.]

## Sources
[Full bibliography as markdown links, grouped loosely by lens. This is in addition to the inline citations above, not a replacement. Every URL referenced inline should appear here at least once.]

---
*Lenses run:* [comma-separated list, for library tracking]
*New lenses discovered:* [any novel lenses from meta-research or mid-research that should join the library]
```

Do not compress uncertainty out. If something is a guess, label it. If sources conflict, show both sides.

**Next:** proceed to `phase-09-source-analysis.md`.
