# Chapter 4 — Competitive Landscape Sweeps: Widen with AI, Prune with Judgement

> *The AI assistant is a widening instrument for the landscape. The consultant decides which players are in the chart.*

## Motivation

The competitive landscape exhibit is one of the most recognisable consulting artifacts and one of the easiest to get wrong under AI leverage. Historically it was constructed by an analyst who spent two weeks reading trade press, poring over annual reports, and triangulating names with the client. The modern short-cut is thirty seconds in Perplexity Deep Research for "competitors of {client} in {sector}" and a bullet list on a slide. The bullet list is often fluent, often cited, and frequently wrong in load-bearing ways — missing the adjacent-player that is about to eat the client's lunch, including an irrelevant global behemoth that does not actually compete in the client's geography, or treating an analogue in another industry as a direct competitor.

The discipline for building a competitive landscape under AI leverage is a specific case of the widen-and-prune shape from [`mod-102/01`](../../mod-102-hypothesis-driven-consulting-with-ai-copilots/01-issue-trees-and-driver-trees-with-ai-generated-candidate-branches.md). The AI widens across three categories — direct competitors, adjacent players, analogues in other industries. The consultant prunes against the engagement's governing thought and the client's lived reality. The output is a landscape exhibit that answers the client's actual competitive question, not a generic Perplexity list of logos.

## Core concepts

### The three bands of a landscape

Three bands matter, and they do different jobs on the deck. Separate them on the workpaper even when they end up on the same slide.

- **Direct competitors.** Entities that *this client* will *lose business to* if they lose. Same buyer, same substitutable offer, same geography / segment. Direct competitors have the strongest claim on the slide and the strictest bar for inclusion: the client's own commercial team should recognise every logo.
- **Adjacent players.** Entities that are not currently direct competitors but are *one product move away* from being so. Verticalised SaaS pivoting horizontal; horizontal platform adding a vertical module; a supplier integrating forward; a distributor integrating backward. The adjacency chart is where surprise comes from in a strategy diagnostic; it is also where the AI widen-pass earns most of its keep, because adjacents are by definition not top-of-mind.
- **Analogues in other industries.** Entities facing a *structurally similar* problem in a different sector, whose playbook may be portable. A retailer studying AI-driven demand forecasting may analogise to a logistics player; a bank studying AI in compliance may analogise to a pharma company's regulatory posture. Analogues inform the "what should we do" more than the "who is coming for us" — they belong on the deck when the engagement is about method, not market.

Mixing these bands on a single slide without naming the bands is a presentation error that reads to a sharp C-suite as "the consultant does not understand the question." Keep the bands explicit.

### The widen pass — three sweeps, one tool each (with a second for triangulation)

The widening move is not a single prompt. It is three deliberate sweeps, each targeted at one band, each using a widening-sweep prompt (Shape C from [Chapter 1](01-commissioning-the-ai-research-assistant-stack.md)). Running them as separate sweeps — rather than asking one prompt for "all competitors adjacent players and analogues" — produces much better coverage, because the framing traditions differ.

#### Sweep 1 — direct competitors

Prompt the assistant with the client's offer, buyer, and geography; ask for candidate direct competitors drawn from distinct framing traditions (incumbents / insurgents / regional players / private competitors not well-covered in the public press / strategic buyers' portfolio companies). The widening ask is *"flat list of 20-30 candidates, each with a one-line description, geography, and the closest primary source."*

The failure mode here is reaching for a generic competitor list that would fit any player in the sector. The counter is client-specificity in the context block — specify the client's business model (DTC vs. wholesale; SaaS tier; service model; price point), not just the sector. A specific context produces specific competitor candidates.

#### Sweep 2 — adjacent players

Prompt with the client's offer and buyer; ask for candidate adjacents drawn from distinct adjacency framings (verticalising horizontal platforms; horizontalising vertical specialists; forward-integrating suppliers; backward-integrating distributors; private-equity roll-ups building neighbouring capability; large platforms with sector-adjacent modules). The widening ask includes *"for each candidate, the single plausible move they would need to make to become a direct competitor to the client, in one sentence."*

This sweep is where the AI's breadth is hardest to replicate manually. Spend prompt-engineering effort here; it will produce candidates you would not have surfaced by reading trade press. Prune hard — the hit-rate from adjacency sweeps is low on count, high on strategic value.

#### Sweep 3 — analogues in other industries

Prompt with the *structural* problem the engagement is about (e.g., *"deploying AI-driven forecasting to reduce stockouts and markdowns in a multi-SKU, multi-location, multi-season business"*), not the client's sector. Ask for candidate analogues from distinct sectors that face the same structural problem. The widening ask includes *"for each analogue, the dimension along which the problem is structurally similar, and the dimension along which it is critically different."*

The trap in this sweep is the model's reflex to analogise too readily. Every retailer "analogue" in logistics looks similar on the surface and may be useless in substance — the forecasting time-scale, the SKU heterogeneity, the perishability, and the demand signal all matter. The *critically different* one-liner forces the model to surface the asymmetry; you prune on it.

### Triangulation for landscapes

Each of the three sweeps gets a second independent-tool run, as in [Chapter 1](01-commissioning-the-ai-research-assistant-stack.md). The two outputs are *not* summed — if you sum, you get 40 candidates and the prune becomes untenable. You *merge with deduplication* — same entity named in both goes to the retained list; entity named in only one goes to a *review-further* list; entity named in neither is simply absent.

Where an entity appears in both and the two tools agree on *scale, geography, and business model*, you have a strong prima facie candidate. Where they agree on the entity but disagree on which band (one tool lists Acme as a direct competitor; another as an adjacent), the disagreement is informative — adjudicate from primary sources on what the entity actually offers today vs. what they are signalling they will offer next.

### The prune — six questions, applied per candidate

The widen pass produces 20-30 candidates per band, each with a one-liner. Running the full combined list is too many for a slide; the discipline is the prune. For each candidate, ask six questions:

1. **Is this entity actually in the market the client is in?** Geography, segment, buyer. A global-scale competitor who does not play in the client's region is not a direct competitor; move it to adjacency with the geography-entry risk note, or out entirely.
2. **What is the governing-thought impact?** From [`mod-102/01`](../../mod-102-hypothesis-driven-consulting-with-ai-copilots/01-issue-trees-and-driver-trees-with-ai-generated-candidate-branches.md): would investigating this entity *change your view of the root question*? If it would not — if their inclusion does not shift your recommendation to the client — they belong in a parking lot, not on the slide.
3. **Is the public evidence base real?** Does the entity's described competitive posture resolve to primary sources (their filings, their product pages, their customer announcements)? Or does it resolve to a single vendor-aligned blog post and three AI-paraphrased repeats of it? The [Chapter 3](03-the-ai-confabulation-risk-register.md) register for "peer competitor private results" applies — if the entity is private and the AI sources are thin, you downgrade or verify via interview.
4. **Does the client's own commercial team recognise this entity?** For direct competitors, sales and account management are the ground truth. Adjacents are where the AI sweep may find things they have not seen; direct competitors they have not seen is a flag that *one of you is wrong*.
5. **Does the entity merit deck real estate?** A competitive-landscape exhibit that lists 15 logos communicates nothing about where to focus. A sharp exhibit lists 5-8 and groups the rest. The pruning bar: would removing this entity change the deck's conclusion?
6. **Are there landmines the model missed?** Specific private competitors, in-market strategic buyers, regulatory entrants, international players with a stated expansion intention. These usually come from intake and client conversation, not the AI sweep. Add them explicitly before accepting the pruned list.

The output of the prune is typically 5-8 direct competitors, 3-5 adjacent players, and 2-4 analogues — numbers a slide can carry while still being honest about who is on the board.

### The matrix and the two-axis trap

Once pruned, the landscape is usually plotted on a two-axis chart. The temptation is to let the AI assistant suggest the axes; this is almost always wrong. Axes are the sharpest editorial move on the slide and should come from the consultant's judgement about *what the client needs to see*, not from a generic 2×2 from the training distribution.

Good axes:

- Name a *strategic tension* the client is reasoning about (buy vs. build; scale vs. specialisation; integrated-suite vs. best-of-breed; vertical depth vs. horizontal breadth).
- Place the client's current position explicitly on the chart.
- Show one or two meaningful rough magnitudes (revenue, market share, customer count) via bubble size — with a note on the source if the sizing comes from private-data estimates.

Bad axes:

- "Capability maturity" vs. "innovation" with no operational definition — these read as flattery axes and partners spot them.
- Any axis the AI assistant produced without the consultant questioning what it means for *this* client.

The matrix is a slide that lives or dies on the axes. Spend the thought there.

### Private competitors and the "known unknown" annotation

For private competitors where the AI sources are thin and no interview evidence has yet surfaced, the honest exhibit move is to show the entity and explicitly annotate it as a *known unknown* — "we have identified Entity X as a likely direct competitor; private-company status means we have not independently sized them; this is a candidate for primary interview in the next phase." This preserves the information for the client while signalling the limit of evidence, per the [`mod-109`](../../mod-109-honest-uncertainty-and-anti-hallucination/) honest-uncertainty norm.

The failure mode is to *drop* the private competitor because you cannot verify, and then have the client ask about them in review. Honest acknowledgement with a next-step is better than silent omission.

### Updating as the engagement runs

The landscape is a living artifact across the engagement, not a one-shot slide. Three re-runs matter:

- **After the kickoff / stakeholder interviews.** Names the client mentions get added; names on the AI sweep that nobody at the client recognises get re-examined (sometimes rightly dropped, sometimes rightly kept as adjacents the client has not yet noticed).
- **After the first partner review.** Partners usually name one or two entities the sweep missed because they have longer-tenure sector memory than the AI's training distribution contains.
- **At the end-of-phase sanity check against the client's stated problem** ([`mod-102/05`](../../mod-102-hypothesis-driven-consulting-with-ai-copilots/05-the-daily-hypothesis-cadence-with-an-ai-co-pilot.md)). Any entity that no longer earns its place on the chart gets moved to the appendix or dropped.

The research log ([Chapter 5](05-the-research-charter-and-the-research-log.md)) records each of these re-runs so an auditor can see how the exhibit evolved.

### A worked widen-prompt skeleton for adjacency

The adjacency sweep is the one that benefits most from a well-shaped prompt. A skeleton you can adapt:

```
Role: competitive-landscape researcher, adjacency sweep.

Context:
- Client: {sector, size, geography, business model, named offer}
- Core competitive question the engagement is answering:
  "{verbatim one-line}"
- Known direct competitors (do NOT repeat these):
  {list of ~5-10 entity names}

Task:
Give me a flat list of 20 candidate ADJACENT players - entities that
are not currently direct competitors to the client but are plausibly
one product move away from being so.

Draw candidates from distinct adjacency framings:
- Verticalising horizontal platforms
- Horizontalising vertical specialists
- Forward-integrating suppliers
- Backward-integrating distributors
- PE roll-ups building neighbouring capability
- Large platforms with sector-adjacent modules
- International players signalling geographic expansion
Pick at least 5 of these framings so the mix is forced.

For each candidate:
- Name
- Which adjacency framing it falls under
- One-line description of what they do today
- ONE SENTENCE on the single plausible product / market move that
  would make them a direct competitor to the client
- A pointer to the most primary public source for their current
  position

Negative constraints:
- Do not include the client or the already-named direct competitors.
- Do not include entities whose "adjacency" depends on a move that
  the entity has not publicly signalled or taken (keep the move
  plausible from public evidence).
- Flag candidates whose business model you cannot verify from
  primary sources - do not invent product lines or market positions.
- Flat list. Do not rank or group.
```

The prompt looks pedestrian, deliberately. It is a widening instrument.

### What the AI will not do for you

Three things the AI assistant will reliably fail at on landscape work, and that the consultant has to hold:

- **Scale and recency of private-company signals.** Private competitors' revenue, customer count, and growth rate are precisely the data category the model cannot source. Any figure it gives is an interpolation. Verification is via interview or analyst-firm methodology with explicit source citation.
- **Local regulatory / geography-specific landmines.** A region-specific licensing regime that gates competitor entry; a regulator that just blocked a cross-border deal; a specific procurement rule that advantages domestic players. These emerge from intake and sector depth, not from Perplexity.
- **The client's lived competitive narrative.** Sales conversations the client is having today, named accounts in play, incumbent sentiment. This is the commercial team's ground truth, surfaced in interviews ([`mod-104`](../../mod-104-ai-augmented-interviews-and-qualitative-synthesis/)).

The consultant's role is to keep these three holes explicitly in mind while pruning. Items the AI could not have known are not errors of the AI; they are the parts of the landscape the consultant adds.

## Example: the retailer's AI-forecasting landscape, widened and pruned

Return to the retailer. The client's competitive question is: *"Who else is moving on AI-forecasting in mid-market grocery / general merchandise retail, and where do they put us at risk?"*

**Sweep 1 — direct competitors.** Perplexity prompt (Shape C, competitor-targeted). Returns 25 candidates. Gemini triangulation returns 23. Merged dedup: ~30 unique names, from large peers (several Fortune 500 retailers), to similar-sized mid-market peers, to private regional players.

**Sweep 2 — adjacent players.** Adjacency prompt (above). Perplexity returns 20 candidates. Gemini returns 18. Merged: ~25 unique names, including (illustrative, not inventions):

- Grocery-tech vertical SaaS with assortment modules edging into forecasting.
- Enterprise analytics platforms (horizontal) adding retail modules.
- Logistics providers forward-integrating into demand planning.
- AI foundation-model vendors with retail reference architectures.
- PE-backed roll-ups in retail-tech signalling broader footprint.

**Sweep 3 — analogues.** Problem-framed prompt. Perplexity returns 15 candidates; Gemini 17. Merged: ~22 names across logistics, pharma supply chain, apparel, QSR, and B2B distribution. The *critically different* one-liner surfaced that most logistics analogues differ on forecast horizon (minutes-to-hours vs. days-to-weeks), making only a subset useful.

**Prune — direct competitors.** Apply the six questions. Keep the peers in the client's geography and segment with public evidence of AI-forecasting investment; move global-scale peers who do not play in the client's region to adjacents; remove regional players with no public AI-forecasting signal. Final direct-competitor count: 6.

**Prune — adjacents.** Apply the six questions, especially "does their inclusion change our view?". The vertical-SaaS adjacent whose next-release notes signal forecasting modules survives; the horizontal analytics platform without a stated retail-forecasting module is parked. The logistics-forward adjacent survives because it has already publicly announced a pilot with a peer retailer. Final adjacent count: 4.

**Prune — analogues.** Keep only those whose structural similarity resolves to the same forecast horizon and demand-signal shape. Final analogue count: 2 — one pharma supply-chain case, one apparel case.

**Landmines added by the consultant.** Two private regional competitors the client's commercial team flagged in intake, not surfaced by the AI sweeps. One international player who has publicly signalled entry into the client's region in the next 12 months (surfaced by Gemini, pruned early as "too speculative", but reinstated after the commercial-team interview confirmed this is on their radar).

**Final exhibit.** Six direct competitors, four adjacents, two analogues. Two-axis plot with axes chosen by the consultant — *vertical specialisation* (x-axis: grocery-only ← → full-assortment) × *AI-forecasting maturity* (y-axis: no public signal ← → multiple peer-retailer deployments). Client's position marked. Bubble size = disclosed FY revenue or stated range for private players. Two *known unknown* annotations on private regional competitors. One footnote per logo to the primary-source document that supports its placement. The research log records both sweeps' raw outputs, the prune decisions, and the sources consulted.

**What this is not.** A list of 25 logos from a single Perplexity report pasted onto a slide.

## Summary

- A competitive landscape built under AI leverage has three bands — direct competitors, adjacent players, analogues in other industries — that do different jobs. Name the bands explicitly on the workpaper and on the slide.
- Run the widen pass as three targeted sweeps, each using a Shape C prompt specialised for that band; each gets a second independent-tool run for triangulation.
- Merge triangulated outputs with deduplication; agreement on entity-plus-attributes is a strong candidate, disagreement on band is adjudicated from primary sources.
- Prune every candidate through six questions: in-market reality; governing-thought relevance; public evidence base; client-commercial recognition; deck-real-estate merit; landmines the model missed.
- Final counts: usually 5-8 direct, 3-5 adjacent, 2-4 analogues. More than that on a slide communicates less.
- Axes on the two-axis matrix are the sharpest editorial move; they come from the consultant's judgement about what the client needs to see, not from the model's generic framing.
- Private competitors with thin AI sourcing get a *known unknown* annotation and a next-phase interview target, rather than silent omission.
- The three categories the AI will reliably fail at — private-company specifics, local regulatory / geography landmines, the client's lived narrative — are exactly the parts the consultant adds.
- [Chapter 5](05-the-research-charter-and-the-research-log.md) captures all of this in the research charter and research log so the engagement partner can audit how each entity reached the chart.
