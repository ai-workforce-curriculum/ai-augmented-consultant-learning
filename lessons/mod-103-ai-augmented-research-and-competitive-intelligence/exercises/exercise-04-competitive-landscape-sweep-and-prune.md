# Exercise 04 — Competitive Landscape Sweep and Prune

**Estimated effort:** 3 hours.

## Objective

Produce a defensible competitive-landscape exhibit for a specific engagement following Chapter 4: three targeted widening sweeps (direct competitors, adjacent players, analogues in other industries); independent-tool triangulation per sweep; a six-question prune applied to every candidate; consultant-added client-specific landmines; a two-axis plot with axes you — not the model — chose; and *known-unknown* annotations where primary sourcing is thin. The target output is a one-page landscape exhibit, a sources table showing how every logo on the exhibit resolved to primary evidence, and the workpaper trail (three sweep prompts, six raw tool outputs, prune log) that an engagement partner could audit in one minute.

The point is to practise the widen-then-prune move at the landscape layer and feel the difference between a 25-logo Perplexity list and a 10-logo exhibit a C-suite would actually use.

## Prerequisites

- [Chapter 4](../04-competitive-landscape-sweep-widen-with-ai-prune-with-judgement.md) of this module.
- [Chapter 1](../01-commissioning-the-ai-research-assistant-stack.md) — specifically Shape C (widening-sweep prompt).
- [Chapter 2](../02-source-triangulation-and-the-verification-loop.md) and your Exercise 03 register — the verification depth for competitor claims comes from there.
- Access to **two independent** AI research assistants with web retrieval (see Exercise 01).
- A target engagement with a competitive-landscape question. Pick from:
  - *(a)* an engagement you have already scoped in this module;
  - *(b)* a `projects/` outline where competitive context matters (strategy diagnostic especially);
  - *(c)* a sector-realistic question you build from scratch.
- A `landscape/` directory in the engagement workpaper where the sweep prompts, raw outputs, prune log, and exhibit will live.

## Steps

1. **State the competitive question verbatim.** One line, written as the client would ask it. Not "do a competitive landscape" — a specific competitive question (e.g., *"Who else is moving on AI-driven demand forecasting in mid-market grocery retail and where do they put us at risk?"*). Save in `landscape/question.md`.
2. **Define the client context block.** Sector, size, geography, business model, named offer, buyer type, known competitive posture, the engagement's governing thought. This is the context all three sweep prompts will share.
3. **Craft the three sweep prompts.** Three separate files in `prompts/`:
   - `prompts/sweep-1-direct.md` — Shape C targeted at direct competitors, with framing traditions named (incumbents / insurgents / regional / private / strategic-buyer portfolio).
   - `prompts/sweep-2-adjacent.md` — the adjacency skeleton from Chapter 4, with the "one plausible product / market move" requirement.
   - `prompts/sweep-3-analogue.md` — the problem-framed prompt (not sector-framed) with the "structurally similar vs. critically different" one-liner requirement.
   Each prompt asks for 20 candidates (flat list, not pre-structured), with per-candidate one-line description + primary-source pointer, from at least five distinct framings.
4. **Run each sweep through two independent tools.** Six raw outputs total. Save each verbatim to `runs/` with tool, model / version, date-time. Do not edit prompts between the two tool runs within a sweep; iterate across sweeps if you learn something, but iterate the prompt file and treat earlier runs as throwaways in the log.
5. **Merge each sweep with dedup.** For each sweep, build a combined candidate list. Mark each entity as *in-both* (named by both tools), *tool-1-only*, or *tool-2-only*. For *in-both* with disagreement on band (one tool says direct, other says adjacent), note the disagreement for prune Step 7.
6. **Apply the six-question prune to every candidate.** From Chapter 4: in-market reality; governing-thought relevance; public-evidence base; client-commercial recognition (where applicable); deck-real-estate merit; landmines-missed. Produce `prune-log.md` with a 2-3-sentence verdict per candidate: *keep* / *park* / *drop* with reason. Expected final counts: 5-8 direct, 3-5 adjacent, 2-4 analogues.
7. **Add client-specific landmines.** Independent of the AI sweeps, write down 2-4 entities that *always* come up for a client of this shape — private regional competitors, strategic-buyer portfolio companies, international players signalling entry, a named regulatory entrant. For each landmine, state why it merits the exhibit and which band it belongs in.
8. **Choose the two axes deliberately.** The axes come from a named *strategic tension* the client is reasoning about, not from an AI suggestion. Write one sentence per axis explaining *what tension this axis captures* for this client. Place the client's current position on the chart explicitly; use bubble size for one additional quantity (disclosed revenue; disclosed customer count; stated AI-forecasting investment) with a source for the sizing per bubble.
9. **Build the exhibit.** One slide, one page. Three bands labelled. Final 10-17 logos placed on the two-axis chart. Client marked. Bubble-size legend. Honest *known-unknown* annotation on any private competitor whose sizing is estimated rather than disclosed, with the reason for the estimate. One footnote per logo pointing to the primary source for its placement.
10. **Produce the sources table.** A table (in the appendix or workpaper) with one row per logo: entity name, band, the public-source document supporting its placement (tier 1 preferred; tier 2-3 with label), the one-line why-it-earned-the-slot, and any *known-unknown* annotation. This table is what the partner spot-audit will open.
11. **Write the half-page accompanying note.** Under the exhibit, a short note: (a) the competitive question; (b) which framing traditions dominated the direct-competitor sweep and which were under-represented; (c) the two adjacents the sweep surfaced that would not have surfaced from trade-press reading alone; (d) the client-specific landmines added after the sweep; (e) the two *known-unknowns* that should route to interview or client-commercial validation next phase.

## Starter guidance

- The sweep that is easiest to over-trust is Sweep 1 (direct competitors). The AI's "obvious competitor" list is often the aggregated trade-press view, which the client already knows. Where the sweep earns its keep is Sweep 2 (adjacents) and specific-geography players in Sweep 1 the client has not focused on.
- The sweep that is easiest to over-reach on is Sweep 3 (analogues). The model will analogise fluently to unrelated sectors. The *critically different* one-liner is what keeps the analogues honest; if an analogue's critical-difference is "nothing, really", it is not an analogue, it is a loose association. Drop.
- When two tools disagree on which band an entity belongs in, resolve from the primary source — the entity's own product / investor page, the regulator filing, the recent earnings. Do not let the sweep's framing drive the band; let the entity's actual business today drive it.
- The axis choice is where consultant judgement most visibly shows. Partners will push back on axes faster than on logo lists; invest in the sentence-per-axis explanation before you draw the chart.
- A landscape with 15+ logos is a landscape nobody will remember. If your prune leaves 15, prune further; collapse near-duplicates into a labelled cluster or push some logos to an appendix table. The slide's job is to make one strategic point sharply, not to catalogue the industry.
- For private competitors the AI sweeps surface thinly, the honest move is the *known-unknown* annotation plus a next-phase interview target, not silent omission. The client would rather see the name and a limitation than find out at steering that it was dropped quietly.
- Do not let the AI choose the axes. If a sweep output included "a suggested 2x2", ignore it; design the axes from the client's strategic tension, not the model's training-distribution default.

## Acceptance criteria

The deliverables are complete when:

- `landscape/question.md` states the specific competitive question in the client's phrasing.
- Three sweep prompts exist in `prompts/`, each following Shape C with distinct framing traditions named, flat-list output requested, and per-candidate one-line description + primary-source pointer.
- Six raw outputs exist in `runs/`, one per (sweep × tool), verbatim, with run metadata.
- For each sweep, the merged-and-deduplicated candidate list distinguishes *in-both* / *tool-1-only* / *tool-2-only* and flags band-disagreements.
- `prune-log.md` applies the six-question prune to every candidate with a *keep / park / drop* verdict and reason; final counts fit the Chapter 4 ranges (5-8 direct, 3-5 adjacent, 2-4 analogues).
- Client-specific landmines (2-4) are added explicitly, independently of the AI sweeps, with band placement and rationale.
- The two axes are named, each with a one-sentence explanation of the *strategic tension* it captures for this client; the axes were chosen by the consultant, not the model.
- The one-page exhibit has three labelled bands, final logos placed, client marked, bubble-size legend, *known-unknown* annotations where primary sourcing is thin, and a per-logo footnote.
- A sources table exists with one row per logo and a tier-labelled primary source for each placement.
- The half-page accompanying note names the dominant framing traditions, two surprising adjacents, the consultant-added landmines, and the known-unknowns routed to next phase.
- The exhibit does not contain any entity whose placement resolves only to an AI paraphrase; every logo has a defensible footnote to a tier-1 or clearly tier-2 source, or a *known-unknown* label if it does not.

## Stretch goals

- **Run the landscape through a hostile-reviewer prompt.** Paste the exhibit, bands, axes, and sources table into a fresh session with a sceptic framing: *"What entities does this exhibit miss that a thoughtful sector observer would flag? Which placements are over-confident given only the cited sources? Which axis choice would a hostile partner push back on?"* Iterate the exhibit against the real objections.
- **Rerun one sweep in a third independent tool.** The sweep that felt thinnest — often the adjacency one — benefits most from a third pass. Note which entities the third tool surfaced that the first two did not, and whether any of them earned a slot on the final exhibit after the six-question prune.
- **Walk the exhibit past an engagement neighbour.** The client-side commercial team, an analyst with sector tenure, or a partner. Capture which entities they would have added or dropped. Note whether the correction came from (a) private-market knowledge the AI could not have, (b) a specific regulatory landmine, or (c) a framing choice they would have made differently.
- **Reconcile the landscape with the risk register.** The register's rows for "peer-company disclosed figures" and "peer-company private results" determine how much weight each footnote carries. For private players with *known-unknown* annotations, state explicitly which next-phase action (interview, data-room request, analyst-firm commission) will close the gap.
- **Save everything.** The question file, prompts, raw outputs, prune log, landmines, exhibit, sources table, and accompanying note are a complete set of workpapers for the competitive-landscape slice of the engagement. They feed directly into the deliverable work in [`mod-106`](../../mod-106-ai-augmented-deliverable-craft/) and the honest-uncertainty pre-flight in [`mod-109`](../../mod-109-honest-uncertainty-and-anti-hallucination/).
