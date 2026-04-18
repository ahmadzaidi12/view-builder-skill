# Phase 9 — Source-level analysis (parallel subagents)

A view rests on the sources it cites, and sources are never neutral. Phase 8's citation discipline ensures every claim has a link; this phase interrogates those links on three axes, in parallel:

- **9a — Fact-check.** Does the cited source actually support the claim?
- **9b — The Narrative.** Do other independent sources agree, and where do they diverge?
- **9c — The Actor.** Who wrote, published, and funded each source — and what incentives and biases would you expect them to carry on this specific topic?

All three run on the synthesized artifact from Phase 8 — not on raw lens subagent outputs, which already went through their own sourcing pass. All three spawn subagent batches in parallel so total latency stays ~one subagent's worth regardless of how many claims or sources are in the view. When subagents aren't available, run the three tracks serially but keep the same structure and verdict taxonomies — serial is slower, not sloppier.

The consolidated output is a single `## Source analysis` block appended to the view artifact (placed above `## Sources`), covering all three tracks.

---

## 9a — Fact-check

**What to check (in scope):**

- **Numeric and statistical claims** — percentages, counts, dollar figures, dates, growth rates. Re-fetch the cited source and confirm the number matches (exact match, or within reasonable rounding the source itself implies).
- **Named entities and events** — people, companies, dated events, quotes, studies, titles. Verify they exist, are spelled correctly, and are characterized accurately by the cited source.
- **Source quality** — flag when a load-bearing claim rests on a weak source: a random blog post on a fast-moving topic, a source older than 3 years when recency matters, an AI-generated summary site, a marketing page treated as evidence, a dead link, or a paywalled source the lens subagent couldn't actually have read.

**What NOT to check (out of scope):**

- Interpretive or causal claims ("X caused Y," "this suggests Z"). Those are the view's *job* to argue; re-checking them collapses back into redoing the view itself.
- Vague qualitative statements that have no specific numbers or named entities attached.
- Anything in `## Where I'd be wrong` or `## What to watch for` that's explicitly flagged as speculative.

**Partition the work.** Extract every atomic checkable claim from the view along with its inline citation. Batch into ~5–10 claims per subagent, or one subagent per lens section, whichever gives cleaner batches.

Subagent task template:

```
You are fact-checking specific claims from a synthesized "view" document.
Topic: [topic]. View path: [path].

Your assigned claims (each with its inline citation from the view):

1. [Claim text] — cited source: [url]
2. [Claim text] — cited source: [url]
...

For each claim:

1. Fetch the cited source with WebFetch (or parse the dataset/PDF with curl + local tools if the citation is a file). If the source is paywalled or 404s, note that explicitly.
2. Verify the specific claim against the source. Does the source actually state this number / event / entity / quote? Is the characterization accurate? Is the number within the source's own rounding?
3. Assess source quality for this specific claim. Authoritative for the question being asked? Recent enough given how fast the topic moves? Not a marketing page, SEO farm, AI-summary site, or a secondary source when a primary exists?
4. Assign exactly ONE of these four verdicts:
   - ✅ VERIFIED — source supports the claim as stated.
   - ⚠ WEAK SOURCE — source checks out but is low-quality, stale, or unauthoritative. Suggest a stronger source inline if you found one during the check.
   - ❌ WRONG — source does not support the claim, or the number / fact is different from what's stated. Provide the correct value or note the mischaracterization.
   - 🔗 BROKEN — cited URL is dead, paywalled, or returns an error. Note whether the underlying fact seems findable elsewhere.

Return a markdown table:

| # | Claim (short) | Verdict | Notes / correction / better source |
|---|---|---|---|

Be compact. Do not re-argue or re-interpret the view. Just verify the atomic claims assigned to you.
```

**Consolidate the verdicts and auto-fix:**

- ✅ VERIFIED — no action.
- ⚠ WEAK SOURCE — if the subagent suggested a stronger source, swap the citation in the view. If no replacement exists, add a brief parenthetical caveat ("(per [source]; limited corroboration)") or reduce the claim's prominence.
- ❌ WRONG — fix the claim in the view. If the correct value is known, substitute it and update the citation accordingly. If the claim can't be salvaged, remove it (and any conclusions that rested on it).
- 🔗 BROKEN — try a quick WebSearch for a live source. If findable, swap. If not findable and the claim is load-bearing, drop it; if incidental, keep with a `[dead link]` note.

---

## 9b — The Narrative (cross-source corroboration)

A claim can be accurately cited to a source that is the *only* source reporting it, or that contradicts how most other outlets characterize the same event. Fact-check catches mischaracterization; narrative analysis catches **divergence** — the places where independent accounts of the same reality don't line up, or where a claim is unique to a single outlet.

**What to check:** for every substantive factual claim in the view (specific events, numbers, named actions, dated incidents, quoted positions), find independent coverage of the same thing and compare it to the cited source.

**What NOT to check:** interpretive claims, forecasts, and things explicitly marked speculative. Narrative analysis is about the factual core, not the argument the view builds on top of it.

**Partition the work.** Group the view's claims by topic / event cluster, then assign one subagent per cluster (typically ~4–8 clusters per view).

Subagent task template:

```
You are performing narrative corroboration on claims from a synthesized "view" document.
Topic: [topic]. View path: [path].

Your assigned cluster of related claims:

1. [Claim text] — cited source: [url]
2. [Claim text] — cited source: [url]
...

For each claim, find 2–3 OTHER independent sources covering the same event / number / entity / action. "Independent" means different owner, different editorial stance, and ideally different revenue model — wire services, primary documents (filings, court records, datasets), and outlets with different political/commercial incentives. If no independent corroboration exists, that is itself the finding.

For each claim return:

1. The cited source's version (one-sentence summary of what it says).
2. 2–3 alternative sources' versions with URLs and the key facts each reports.
3. A divergence verdict — exactly ONE of:
   - 🟢 CORROBORATED — independent sources agree on the factual core.
   - 🟡 MINOR DIVERGENCE — sources agree the event happened but disagree on magnitude, timing, attribution, or framing.
   - 🔴 MAJOR DIVERGENCE — sources disagree on the factual core (did it happen, who did it, what the number is). Show both sides.
   - ⚫ SINGLE-SOURCE — only the originally cited outlet covers this; no independent corroboration found after a reasonable search.
4. A one-sentence note on what the divergence (if any) implies for the view.

Return a markdown table:

| # | Claim (short) | Verdict | Divergence notes + alt sources (with URLs) |
|---|---|---|---|

Be compact. Your job is to surface where the narrative isn't unified, not to relitigate the claim.
```

**Consolidate and act:**

- 🟢 CORROBORATED — no action, but count these in the report (they're the view's factual spine).
- 🟡 MINOR DIVERGENCE — add a brief inline caveat in the view (e.g., "(range of estimates: 8.4% per IEA, 10% per Bloomberg)") or widen a point estimate to a range. Don't pretend the divergence isn't there.
- 🔴 MAJOR DIVERGENCE — this is load-bearing feedback. Flag the claim in the view with both sides shown. If the divergence changes what the view concludes, stop and surface it to the user before proceeding to Phase 10 — synthesis may need to be revisited.
- ⚫ SINGLE-SOURCE — add an inline caveat ("(single-source; no independent corroboration)") for non-trivial claims. If the claim is load-bearing and no corroboration exists, downgrade the conclusion that rests on it.

---

## 9c — The Actor (incentive and bias profile of each source)

Every source has an author, a publication, an owner, and an incentive structure. "This came from Bloomberg" is not a credential on its own — the interesting question is always *who specifically* wrote the piece, under what commercial and editorial pressures, with what beat history, and with what stake in the topic being covered a particular way.

**What to check:** for every unique source URL cited in the view, identify the actor at the lowest resolvable level (named author > editorial team > publication > owner / funder) and characterize the incentives and biases you'd expect that actor to carry *on this specific topic*. Generic "the outlet leans left/right" is not useful — the load-bearing biases are usually topic-specific and commercial.

**Partition the work.** Dedupe source URLs from the view, then batch ~5–10 unique sources per subagent.

Subagent task template:

```
You are performing actor analysis on sources cited in a synthesized "view" document.
Topic: [topic]. View path: [path].

Your assigned sources:

1. [source URL 1]
2. [source URL 2]
...

For each source, go to the lowest level of actor you can resolve and profile incentives and biases ON THIS SPECIFIC TOPIC. "Has bias" is not useful; "Reuters' parent Thomson Reuters has a financial-data business that benefits from capital-markets coverage being taken seriously" is. Use WebFetch on the article, the author's byline/profile, the outlet's About/Masthead/ownership pages, and quick web searches on the author and publication for additional context.

For each source return:

1. **Author** — named person if identifiable; otherwise "staff" / "editorial" / "AI-generated" (flag AI-generated explicitly). Note beat, tenure on the topic, prior work on this specific topic, stated affiliations, and any past employment that creates a conflict of interest.
2. **Publication** — outlet name, type (wire service, trade press, national paper, blog, think tank, government, industry body, personal Substack, etc.), ownership (parent company / major shareholders / founder), funding model (ads / subscriptions / donations / funded research / corporate comms / billionaire owner).
3. **Incentive profile for this topic** — 1–3 specific incentives operating on this actor around this specific topic. Examples: "trade publication for the industry being covered; optimistic framing drives subscriber retention," "author previously worked at [company the article covers]," "outlet is funded by [foundation with stated position on this issue]," "Substack author's audience expects a specific political frame."
4. **Likely bias vectors** — 1–2 directional biases you'd weight-adjust for when reading this source on this topic. Examples: "will under-weight regulatory risk," "will over-weight founder narratives," "systematically pro-incumbent," "selection bias toward bad actors in the industry."
5. **Confidence** — high / medium / low. How confident are you in this profile given what you could find?

Return a markdown table:

| # | Source | Author | Publication | Incentives | Bias vectors | Conf. |
|---|---|---|---|---|---|---|

Be specific and concrete. Avoid generic ideological labels — the interesting biases are usually topic-specific and commercial. If the author or ownership is opaque, say so — opacity is itself a finding.
```

**Consolidate and act:**

- For any source flagged with a strong topic-specific bias vector that points **in the same direction** as the claim it's supporting, add a lightweight annotation in the view (footnote or parenthetical) noting the incentive — e.g., "([OutletX] is majority-owned by [actor with stake in X being true])." Don't remove the source; readers benefit from seeing it cited with its incentive disclosed.
- If a load-bearing claim rests exclusively on a source with a strong directional bias toward that claim, and cross-referencing with 9b shows no independent corroboration, **flag this prominently** — this is where views most often go quietly wrong.
- If multiple sources in the view share the same structural incentive (all tech trade press; all think-tank-funded; all sell-side analysts), note this in the consolidated report as a **monoculture risk** — the view's apparent breadth of sources may be less meaningful than it looks.
- If an author is anonymous, AI-generated, or the ownership is opaque for a load-bearing source, add a caveat.

---

## Consolidated source-analysis report

After 9a, 9b, and 9c all return, produce a single `## Source analysis` block and append it to the view artifact just above `## Sources`:

```
## Source analysis

**Fact-check (9a):** N claims audited, M auto-corrected.
- Key corrections: [1–3 bullets describing what changed and why].
- Remaining caveats: [any ⚠ WEAK SOURCE or 🔗 BROKEN that couldn't be fully resolved].

**Narrative / divergence (9b):** K claims cross-checked against independent coverage.
- Corroborated: X. Minor divergence: Y. Major divergence: Z. Single-source: W.
- Notable divergences: [1–3 bullets — what the disagreement is and what it implies].
- Single-source load-bearing claims: [list them, or "none"].

**Actor / incentives (9c):** S unique sources profiled.
- Dominant incentive patterns: [e.g., "5 of 9 sources are tech trade press dependent on ad revenue from the companies covered"].
- Monoculture risk: [yes / no, with one-sentence explanation].
- Sources to weight-adjust: [list with one-line bias note each].

**Net effect on the view:** [1–2 sentences. Did any of the three tracks materially change the view's conclusion? If yes, was it updated?]
```

If any of the three tracks turned up something that materially changes the view's conclusion (a major fact correction, a ❌ that cascades into the TL;DR, a 🔴 MAJOR DIVERGENCE on a load-bearing claim, a load-bearing claim resting on a biased single source with no corroboration), **stop and surface it to the user as a dialogue turn before proceeding to Phase 10**. The whole point of source-level analysis is to catch these before the metacognitive pass, not to paper over them.

If nothing material surfaced, the report still ships — its value is partly as an audit trail that tells the reader "this view has been interrogated at the source level."

**Next:** proceed to `phase-10-metacognitive.md`.
