# Chapter 3 — The AI-Confabulation Risk Register and Per-Category Verification Depth

> *Not every AI-produced fact carries the same confabulation risk. Spend verification effort where the category is dangerous, not uniformly across the page.*

## Motivation

The verification loop in [Chapter 2](02-source-triangulation-and-the-verification-loop.md) has a budget problem. Running the full five-step loop on every AI-sourced fact in a diagnostic memo is defensible but slow. Running the loop on none of them is cheap and ends careers. The middle move — *run the full loop where the confabulation category is high; run a lighter check where the category is low* — is the one that keeps the engagement economics honest and the deliverable accurate.

This chapter is the discipline for setting that middle move explicitly, up front, and in writing. The artifact is a **confabulation risk register** — a one-page table that names the claim categories in play on the engagement, sets a per-category verification depth, and gives a partner or a hostile reviewer a shared vocabulary for *what you are claiming to have checked how hard.*

The failure mode this exists to prevent is the uniform-effort fallacy: treating a general-knowledge paraphrase of the Pythagorean theorem with the same depth as a specific quarterly revenue figure from a private competitor. The uniform-effort move either overspends on cheap claims (and runs out of budget for the dangerous ones) or underspends on everything (and lets a fabricated competitor-revenue figure reach a slide). The risk register is what makes the allocation deliberate.

## Core concepts

### Why models confabulate — the short version

Confabulation here is the specific behaviour of an LLM producing a plausible, fluent, seemingly cited claim that is wrong in a way the surface text does not reveal. It is not a defect you can prompt your way out of entirely; it is a structural feature of how these models generate text. Three mechanisms matter for the consultant:

1. **Next-token fluency bias.** Models are optimised to produce a probable next token given the context. The most probable next token in a cited claim is a plausibly-shaped citation (right author pattern, right journal pattern, right URL shape), not necessarily a *real* one. This is why fabricated URLs and fabricated author–paper pairings are a predictable category of error, not a random one.
2. **Training-distribution staleness and sparsity.** Any fact post-dating training, or under-represented in training, is more likely to be reconstructed by interpolation than retrieved. Current browse-equipped assistants reduce but do not eliminate this — they can retrieve, but they still paraphrase, and the paraphrase step reinserts fluency bias.
3. **Sycophancy and user-framed answers.** Models shaped by RLHF tend toward responses that match the user's apparent desired framing. If you prompt *"tell me about the growth in X"*, the response will more readily emphasise growth than decline; if you prompt *"give me a confident figure for X"*, you will get a confident figure whether one exists or not. This interacts badly with time-pressed consultants whose prompts carry their framings.

You cannot eliminate these. You can characterise which *categories* of claim they bite hardest, and allocate verification effort accordingly.

### The high-confabulation-risk categories

The learning objective names four categories as high-risk. Each has a specific mechanism:

#### Recent numbers

Any quantitative figure referring to a time period near or after the model's training cutoff, or a figure that moves quickly over time. Examples: quarterly revenues, current market cap, employee count this month, YTD regulatory enforcement count, model-benchmark results from the last few months, current prices or valuations.

*Why high-risk.* Training-distribution staleness is the dominant mechanism. Browse-equipped assistants partially close this gap, but their retrieval may hit stale aggregator pages; and the paraphrase step can modernise an old figure's wording into something that reads current. A model will confidently report "Q4 2025 revenue" with a figure that is actually Q4 2024, or will cite an aggregator's old estimate as if it were a current disclosure.

*Verification depth.* Full five-step loop in [Chapter 2](02-source-triangulation-and-the-verification-loop.md). Primary source (regulator filing, earnings release, central bank publication) is required. If the figure is more than one quarter old at the deliverable date, note the age in the footnote.

#### Quotes

Any verbatim attribution — "the CEO said X", "the regulator wrote Y", "the paper concludes Z". The quote-with-attribution pattern is high-fluency and the model's default reflex is to produce it when prompted, whether or not the attribution is real.

*Why high-risk.* Fluency bias and sycophancy both push toward producing a plausible-sounding quote. Specific quotes are easy to misattribute (right speaker, wrong occasion; right paper, wrong author; right phrase, wrong year). A paraphrase that *reads* as a quote in the AI report may be the model's summary rather than the speaker's words.

*Verification depth.* Full five-step loop, with explicit transcript / text retrieval and *verbatim* match against the source. If you cannot match the quote verbatim, discard the quote; a paraphrase in the deck is fine, with the paraphrased attribution (*As the CEO described on the Q3 call, …*) and a citation to the transcript, but a quote-mark-bounded string must match the source character-for-character.

#### Private data

Facts the model could not have seen: non-public competitor revenue, unlaunched product details, internal client figures, un-filed regulatory posture, unreleased benchmark results. The model will nevertheless produce figures when asked — generated by interpolation from adjacent public data or outright hallucination.

*Why high-risk.* No retrievable primary source exists on the public web. Every "answer" is an invention or a reasoned guess. The model has no way to know this itself and will not reliably flag the category.

*Verification depth.* Private-data claims do not reach a client deliverable via an AI research assistant. The correct source is always: the client's data room (NotebookLM / bespoke RAG), a targeted interview ([`mod-104`](../../mod-104-ai-augmented-interviews-and-qualitative-synthesis/)), an analyst-firm report that explicitly cites a non-public source and whose source-methodology is named, or a direct-ask to the entity. A Perplexity / Gemini / Claude estimate of a private competitor's revenue is a hypothesis to be verified elsewhere; it does not become a deck sentence on its own evidence.

#### Projections

Forecasts of the future — market size in five years, demand for a product line next quarter, workforce-impact numbers from AI deployment, adoption rates. The AI report will often produce a projection with confident-looking precision.

*Why high-risk.* Projections are inherently uncertain and the model has no epistemic machinery for surfacing that uncertainty honestly. The paraphrase step collapses what was probably a range or a scenario in the source into a point estimate. A projection from a vendor or analyst report is also often an advocacy artifact (tier 4 in [Chapter 2](02-source-triangulation-and-the-verification-loop.md)).

*Verification depth.* Trace to a primary source and preserve its *methodology* and *range*. A projection in a deliverable always cites the method (bottom-up / top-down / analogy / scenario), the source, and the confidence band if the source gives one. If the source does not give a band, carry a qualitative range ("directional, not forecast") in the exhibit.

### The lower-risk categories

Not every AI-produced fact is high-risk. The register also calls out categories where a lighter-weight check is defensible, so the verification budget concentrates where it matters.

#### Well-established general knowledge, paraphrased

Facts of the form "X is a widely-accepted technique first described by Y in year Z", "the DORA metrics are deployment frequency, lead time for changes, change failure rate, and time to restore", "Minto's pyramid principle argues for grouping ideas under a governing thought". These are stable across sources and the model usually produces them reliably.

*Verification depth.* Spot-check — confirm with a single authoritative reference. If the paraphrase diverges materially from the standard framing, escalate.

*Caveat.* "Well-established" is a bar the consultant sets, not the model. A fact feels well-established because *you* have seen it ten times, not because the model has; if you have not, treat the category as higher-risk until you have anchored it.

#### Definitions and taxonomies from stable standards

Clauses from NIST AI RMF, ISO/IEC standards, EU AI Act articles, OWASP top-tens, Kotter's eight steps. These are documents that do not move quickly and whose authoritative text is directly consultable.

*Verification depth.* Read the clause in the standard for any client-facing paraphrase. The confabulation risk here is *rewording*: the model's paraphrase may drift from the clause's actual scope. For a client-facing policy exhibit, you quote the clause; you do not rely on the paraphrase.

#### Historical facts in widely-reported events

"The 2008 financial crisis", "the launch of ChatGPT in November 2022", "the AWS us-east-1 outage in December 2021". Common historical facts the model has seen many times.

*Verification depth.* Spot-check with one authoritative reference per fact. Elevate to full loop if the deliverable depends on *specific detail* (exact date, exact time, exact outage duration).

#### Internally-generated structure

Issue trees, frameworks, taxonomies, option lists — content the model produces structurally, not as a fact retrieval. Not confabulation risk at the fact level; structural risk at the MECE / completeness level, which is managed in [`mod-102`](../../mod-102-hypothesis-driven-consulting-with-ai-copilots/01-issue-trees-and-driver-trees-with-ai-generated-candidate-branches.md).

*Verification depth.* MECE audit, not source verification. The output of a widen-pass is not a *claim*; it is a *candidate list*.

### The register itself — the one-page artifact

A confabulation risk register is a short table you build at the start of an engagement's desktop phase and update as new claim types enter. It has five columns:

| Column | What goes in it |
|---|---|
| Category | The claim category this row governs (recent numbers / quotes / private data / projections / general paraphrase / standard-clause paraphrase / etc.) |
| Why high-or-low risk | One-line mechanism (training staleness / fluency bias / private data / interpolation / stability of source) |
| Verification depth | *Full loop* (Ch. 2 five steps), *source-match* (steps 1–3 only), *spot-check* (confirm with one authoritative ref), or *no-AI source permitted* (goes through interviews / client data room) |
| Required source tier | Which of the five tiers from [Chapter 2](02-source-triangulation-and-the-verification-loop.md) is the minimum acceptable for this category |
| Specific notes for this engagement | Client-specific or sector-specific addenda — e.g., *"regulatory enforcement counts for this client's jurisdiction change monthly; refresh weekly during the active desk-research window."* |

A small worked register for the retailer merchandising engagement might look like:

| Category | Why high-or-low | Verification depth | Min source tier | Notes |
|---|---|---|---|---|
| Peer-retailer disclosed figures | Recent numbers; can be scoped narrowly | Full loop | 1 (regulator / earnings) | Only cite figures that match the earnings transcript verbatim in scope |
| Peer-retailer private results | Private data | No-AI source permitted | Interview or targeted analyst-firm methodology | Perplexity / Gemini estimates do not enter the deck |
| AI-forecasting vendor claims | Vendor advocacy | Source-match; label as vendor | 4 with label | Prefer peer-reviewed or primary deployment case; cite vendor only when nothing more primary |
| Peer-reviewed research on AI in retail | Stable primary | Source-match | 1 (DOI) | Read the methodology; confirm effect size and scope |
| Regulator statistics (sector) | Stable primary | Source-match | 1 (agency release) | Pull from agency, not an aggregator |
| EU AI Act clauses relevant to retail AI | Standard-clause paraphrase | Read the clause | 1 (OJ text) | Quote; do not paraphrase in client-facing exhibits |
| Projections of retailer AI adoption | Projections | Full loop; preserve method and range | 1 or 3 with method labelled | No point-estimate projections without a range or scenario spread |
| Framework & method paraphrases (MECE, SCQA) | General paraphrase from stable canon | Spot-check | 2+ | One anchor reference per concept |

The register is one page. It is in the engagement workpaper alongside the research charter ([Chapter 5](05-the-research-charter-and-the-research-log.md)) and is reviewed at the kickoff of the desk-research phase.

### Fitting depth to engagement economics

A well-scoped register is also a budget. For a two-week desktop phase with ~50 claims across categories, a plausible allocation is:

- 20% of claims are high-risk (recent numbers + quotes + projections) → full loop, ~30-60 min each → ~5-10 hours of verification.
- 50% are standard-paraphrase or stable-canon → spot-check or source-match → ~5-10 min each → ~3-4 hours.
- 20% are private-data → routed off-AI to interviews / data-room → not AI-verification hours; those are interview or NotebookLM hours.
- 10% are internally-generated structure → MECE audit, not fact-verification.

That is around 10-15 hours of pure verification per 50-claim desk-research phase, which is defensible against the engagement's AI-leveraged economics ([`mod-110`](../../mod-110-engagement-economics-and-ai-leverage/)). Running the full loop on all 50 would be ~25-50 hours; running no verification would be ~0 hours and one blown steering committee.

The register is what makes that allocation visible and defensible, not an attempt to game it downward.

### Updating the register as the engagement moves

The register is not static. Three triggers cause a row to tighten:

- **A hostile-reviewer prompt ([`mod-102/04`](../../mod-102-hypothesis-driven-consulting-with-ai-copilots/04-the-model-as-sceptic-disconfirming-evidence-and-counter-hypothesis-prompting.md)) surfaces a specific confabulation risk you had under-weighted.** Example: the sceptic flags that your paraphrase of the Dell'Acqua paper's finding does not match its conclusion exactly. The row for "peer-reviewed research" tightens from source-match to full loop for the critical paragraph.
- **A verification run turns up a fabricated citation.** The row covering that category tightens for the rest of the engagement, and you note the tool and the pattern in the research log — these inform your tool choices next engagement.
- **The deliverable rises in stakes.** A fact that was going into an internal-to-firm diagnostic deck has now been promoted to a board-ready steering-committee deck. Every row in the register that touches a deck-visible fact rises one depth level.

A row loosening is rare and happens only when a category empirically holds across many verification cycles. Default is to tighten, not to loosen.

### Linking to the sign-off chain

[`mod-109`](../../mod-109-honest-uncertainty-and-anti-hallucination/) specialises the engagement-team sign-off chain — who checked what, at what depth, before the client saw it. The risk register is the *per-category* input to that chain. The sign-off chain is the *per-claim* instantiation: this specific chart, this specific paragraph, signed off by this specific reviewer, at the depth the register specifies.

The two artifacts have to agree. A sign-off chain that says "verified" on a deck sentence whose category requires the full loop, but whose research log shows only an AI-report paraphrase, is a sign-off that will not hold under audit. This is the honesty-at-the-team-scale discipline Chapter 5 operates in artifact form.

## Example: when the register saved the deliverable

A worked case, in the shape of what the register catches.

The retailer memo's draft body paragraph read: *"Industry analysis suggests mid-market retailers deploying AI demand-forecasting typically achieve 5-8 percent margin improvement within 18 months."* The citation (Perplexity + Gemini had agreed) resolved to a widely-circulated vendor whitepaper and three secondary-press stories, each citing the vendor whitepaper.

**Register categorisation.**

- *Peer-reviewed research*: none found.
- *Peer-retailer disclosed figures*: one retailer disclosed category-scoped markdown figures (the [Chapter 2](02-source-triangulation-and-the-verification-loop.md) example); no retailer disclosed retailer-wide margin improvements.
- *Vendor advocacy*: the whitepaper. Tier 4 with label.
- *Projection*: the "typical" framing was a projection without a stated method or range.

**Depth applied.** The *projection* row says preserve method and range; the *vendor advocacy* row says cite only when nothing more primary exists, with label. The claim fails both: it has no stated method, no range, and the only primary-adjacent source is tier 4.

**What the register dictates.** The sentence does not reach the deliverable in that shape. The honest replacement is a scoped, labelled statement — *"In the limited public evidence base, one retailer disclosed category-scoped markdown reductions of ~200–300 bps in a specific pilot; a vendor whitepaper claims broader margin improvements of 5–8%, which we have not independently verified against a primary disclosure"* — with the two citations distinguished by tier, and the range carried honestly.

The register is what turned *"industry analysis suggests 5-8%"* into *"one retailer disclosed … one vendor claims …"* — a less dramatic sentence, a defensible sentence, and the one that a hostile reviewer would not break open in the first five minutes of partner pre-read.

## Summary

- Confabulation risk is not uniform across AI-produced claims. The three mechanisms that matter are next-token fluency bias (fabricated-but-plausible citations), training-distribution staleness and sparsity (recent and private data), and sycophancy / user-framed answers (confident figures to match confident prompts).
- The high-confabulation-risk categories — recent numbers, quotes, private data, projections — each have a distinct mechanism. Verify at full-loop depth; private-data claims do not come from AI research assistants at all.
- The lower-risk categories — well-established general knowledge, standard-clause definitions, widely-reported historical facts, internally-generated structure — are checked more lightly. "Well-established" is a bar the consultant sets, not the model.
- The confabulation risk register is a one-page table on the engagement workpaper with columns for category, mechanism, verification depth, minimum source tier, and engagement-specific notes.
- The register is also a budget: it allocates verification effort deliberately across ~50-claim desk-research phases, keeping the engagement economics defensible and the dangerous categories covered.
- Rows tighten under three triggers: hostile-reviewer prompts surface under-weighted risks; a verification run reveals a fabricated citation; the deliverable rises in stakes. Rows loosen rarely.
- The register is the per-category input to the per-claim sign-off chain operated in [`mod-109`](../../mod-109-honest-uncertainty-and-anti-hallucination/); the two artifacts have to agree.
- [Chapter 4](04-competitive-landscape-sweep-widen-with-ai-prune-with-judgement.md) applies this discipline to a specific research artifact — the competitive landscape — where the widen move is essentially a factory for AI-produced candidates and the prune move is where the register gets its first real workout.
