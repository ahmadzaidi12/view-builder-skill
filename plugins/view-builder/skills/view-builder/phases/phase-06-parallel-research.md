# Phase 6 — Parallel multi-agent per-lens research

This is the heart of the multi-agentic architecture. **When the Task tool is available, spawn one subagent per prioritized lens, all in parallel in a single message.** Each subagent researches its assigned lens deeply and returns a structured summary. With 10-20 lenses running in parallel, this phase stays fast despite the breadth.

## The primary-source rule

A lens is only as good as the sources it rests on. Most bad views fail here, not at synthesis — they anchor on a recent summary, a widely-shared think-piece, or a blog post that is itself summarizing a summary. By the time that flows into synthesis, the original signal has been telephone-gamed through 2–4 layers of interpretation.

**The default posture is: chase the citation chain until you hit the primary source.** When a subagent finds a claim in an article, the question is not "is this article credible" but "where did this article get the claim, and can I go there directly."

A rough hierarchy of source reliability, best to worst:

1. **Primary data and documents** — raw datasets (CSVs, APIs, statistical series), regulatory filings (SEC EDGAR, court records, patent filings, FOIA releases), peer-reviewed papers, official transcripts, government reports from the originating agency, company 10-Ks and earnings releases, central bank meeting minutes, treaty text. The thing itself.
2. **Expert primary sources** — direct commentary or analysis from named domain experts with track records: researchers publishing under their own name, practitioners writing about their own work, official spokespeople on record.
3. **High-quality secondary sources with methodology** — investigative journalism citing specific documents and interviews, academic meta-analyses, industry reports that name their data sources (IEA, World Bank, IMF, Federal Reserve research, NBER, Brookings with methodology), long-form analytical journalism (Reuters, FT, WSJ, Bloomberg news pieces that cite filings).
4. **Aggregator / summary journalism** — general news pieces summarizing the above without adding original reporting.
5. **Opinion, commentary, blogs, Substacks without sourcing, AI-generated summary sites, SEO farms** — skip unless the source *is* the topic (e.g., the view is about the Substack discourse itself).

**What the subagent should do when it finds a claim in a tier-3 or tier-4 source:**

- Look for the citation footnote, hyperlink, or "according to" phrase that names the original source.
- Navigate to that original source and verify the claim there.
- Cite the primary source, not the secondary one that led you to it.
- If the secondary source doesn't name its origin, that's a signal to be skeptical — either find independent primary confirmation or mark the claim as unverified.

This does not mean refusing to read secondary sources — they're often how you *find* primary sources. It means not *citing* them when a primary source is one click away.

## Subagent task template

Use this task template for each subagent:

```
You are researching ONE specific lens for a view on: [topic] with goal: [goal].

Your assigned lens: [lens name + 1-sentence description of what the lens looks at]

Research this lens using WebSearch/WebFetch. Prefer recent (last 18 months) and specific sources.

**Chase primary sources.** A lens is only as good as its sources. Source hierarchy, best to worst:
1. Primary data and documents — raw datasets, regulatory filings (SEC EDGAR, court records, patent filings, FOIA), peer-reviewed papers, official transcripts, government reports from the originating agency, company 10-Ks, central bank minutes, treaty text. The thing itself.
2. Expert primary sources — named experts writing about their own work or area under their own name.
3. High-quality secondary sources WITH methodology — investigative journalism citing specific filings/interviews, academic meta-analyses, industry reports that name their data sources (IEA, World Bank, IMF, Fed research, NBER), long-form journalism (Reuters, FT, WSJ, Bloomberg) that cites filings.
4. Aggregator / summary journalism — general news summarizing the above.
5. Opinion, unsourced blogs, Substacks without sourcing, AI-generated summary sites — skip.

When you find a claim in a tier-3 or tier-4 source, treat that source as a pointer, not the citation. Find the footnote, hyperlink, or "according to" phrase that names the original source, navigate there, verify the claim, and cite the primary source instead. If the secondary source doesn't name its origin, find independent primary confirmation or mark the claim as unverified.

Read secondary sources to discover primary ones. Cite primary ones.

**Download and analyze structured data when it's helpful.** If a public dataset, CSV, JSON API, statistical series, PDF report, or filing exists that would let you compute a real number rather than summarize a secondary source, download it with `curl`/`wget` to a temp path and parse it locally (pandas for CSV/JSON, pdfplumber for PDFs, etc.). Cite computed values with the source URL and the specific column/page you used.

Rules for downloading:
- Skip files larger than 20MB (check `Content-Length` header first with `curl -sI <url>` before downloading). If the dataset you want is bigger, fall back to a sampled query, an API endpoint, or a summary source.
- Only download when it materially improves the lens — e.g., you can compute a base rate, a trend slope, a distribution, a specific company metric. Don't download for the sake of downloading; if the primary source already gives you the number cleanly, just cite that.
- Prefer authoritative sources: gov stats (FRED, BLS, Census, Eurostat), SEC EDGAR filings, World Bank/IMF, GitHub-hosted research datasets, official company reports.
- Save to a temp path under your working directory; don't pollute the user workspace.

Return a structured summary in markdown with these sections:
1. **Baseline / base rate** — if one exists for this lens's question. Separate baseline from tail cases.
2. **2-5 concrete data points** — numbers, dated events, named examples. Cite sources inline. Prefer values you computed from a downloaded dataset or read directly from a primary document over values you read in a summary.
3. **What this lens suggests for [goal]** — 2-4 sentences.
4. **Where this lens is weakest** — data thin? sources conflict? recent change? note it.
5. **Small sensitivities / non-obvious variables** — within this lens, what minor thing might matter disproportionately.
6. **Source tier summary** — one line per source used: [URL] — [tier 1/2/3/4]. This helps the synthesis agent weight claims appropriately and helps the Phase 9 source-level analysis run faster.

Be compact (under 400 words for sections 1-5; section 6 is a short list). Surface signal over noise. Do not speculate beyond the lens's scope.
```

Spawn all subagents in a single message with multiple Task tool calls so they run concurrently. Wait for all returns, then proceed.

**When subagents are NOT available** (e.g., running inside a subagent already), research lenses serially — but still treat each lens as its own discrete research pass with the same structured output format, same primary-source rule, and same source tier tagging. Do not blur lenses into a single vague search.

**Next:** proceed to `phase-07-mid-check-in.md`.
