# Chapter 6 — Operating for the Common Deliverable Formats

> *The loop is the same for every format. The shape, the altitude, and the AI failure mode change. Six formats, six specialisations.*

## Motivation

Chapters 1 through 5 give the invariant operating discipline: brief → draft → judge → rewrite → review; exhibits pass the Tufte / Knaflic bar; memos use the SCQA three-openings loop; the hostile-reviewer pre-flight catches cherry-picking; every unit has a named human verifier.

That discipline is format-agnostic. The format-specific specialisations are what make the discipline executable at pace when a real engagement sends you a Monday-morning ask of *"can we get the steering deck, a two-slide pre-read for the CFO, a one-page board summary, a vendor-selection scorecard, and a quarterly roadmap gantt by Thursday?"* Each format has its own shape, its own altitude, and its own set of AI failure modes.

This chapter runs seven common formats: the **executive steering-committee deck**, the **board-ready slide**, the **one-page memo** (covered in Chapter 3 — summarised here), the **dashboard mock**, the **scorecard**, the **decision tree**, and the **roadmap gantt**. For each: what the format is for, when it is the right choice, the specific AI commissioning prompts that work, the specific failure modes to catch, and how the Chapter 5 provenance discipline specialises.

The seven cover close to every artifact a level-30 consultant ships. Dashboards on live production data are a specialised case ([`applied-ai-engineer`](https://github.com/ai-engineering-curriculum/applied-ai-engineer-learning) at level 30 is the IC-depth home); regulator submissions are a specialised case ([`mod-108`](../mod-108-client-side-ai-policy-and-vendor-selection/) covers the policy-translation shape). Beyond those, the seven are the common operating surface.

## Core concepts

### Format 1 — The executive steering-committee deck

**What it is for.** A multi-slide artifact that lands at a scheduled steering committee — usually twelve to twenty slides, every two to four weeks of an engagement, with a named audience of record (client sponsor plus one to four executive peers) and a decision the deck exists to resolve.

**When it is the right choice.** When the client's cadence is steering-committee-driven (most mid-market and PE-backed engagements), the deck is the default artifact of record for each major milestone — kickoff, hypothesis review, interim recommendation, final recommendation, handover.

**Shape.** Twelve to twenty slides. The first slide is a title. The second is an executive summary in action-title form: *the governing thought in one sentence, three supporting claims as sub-bullets, the decision requested as the last bullet*. The next three to five slides answer *"what have we found?"*. The next three to five slides answer *"what should we do?"*. The last two to three slides answer *"what do you need to decide today?"*. An appendix carries the back-up exhibits that two or three attendees will want to see but the main body cannot afford the slides for.

**AI commissioning.**

- D1 (outlines): ask for three candidate outlines of the whole deck — one by actor, one by decision-point, one by driver — each with every slide headlined as an action-title claim.
- D2 (slide bodies): per-slide commissioning with the Chapter 1 loop — one claim, two to four supporting bullets, one exhibit per slide.
- D3 (captions): one sentence per exhibit, Chapter 2 discipline.

**Specific failure modes.**

- *Governing thought drift across slides 7–12.* The model loses the thread by mid-deck. Run the Chapter 1 governing-thought test on the slide titles alone — read them in sequence and ask if they tell the one story.
- *Appendix bloat.* The model will cheerfully draft twelve appendix slides because you asked for them. Keep only the appendix slides a named attendee will open.
- *Section-divider fluff.* "Our Approach", "Our Findings", "Our Recommendations" — these are not slides, they are headings. If the deck needs dividers, make each divider a one-sentence restatement of what the next section argues, not a decorative placeholder.

**Provenance specifics.** Every slide has its own row in the log. Every exhibit has its own row. Partner `verified_by` on the executive-summary slide, the decision slide, and any exhibit the partner personally cited in pre-wiring calls. EM `verified_by` on the body slides.

**Pre-flight.** Full hostile-reviewer pre-flight from Chapter 4, with one persona if the engagement is routine and two personas (procurement + security, or CFO + board member) for high-stakes work.

### Format 2 — The board-ready slide

**What it is for.** A *single slide* — occasionally two — designed to land in a board deck that someone else (the client's exec team, their CFO, their chief of staff) is assembling. The board deck has eighty slides across every function; your slide is one of them.

**When it is the right choice.** When the engagement's output feeds a client's board or audit-committee cycle; when a C-suite sponsor needs one slide for a monthly operating review; when a procurement decision requires one slide of pre-approval.

**Shape.** One slide. One action-title headline. One exhibit that directly supports the headline (or, if the slide is purely narrative, three to five short bullets). One takeaway sentence at the bottom. No logos. No decorative gradients. No footer other than the source line.

**AI commissioning.**

- D1: ask for three candidate headlines, each stating the claim differently (by impact, by timing, by trade-off). Pick the one that best fits the board audience's register.
- D2: the one exhibit — full Chapter 2 discipline.
- D3: the takeaway sentence — one sentence that states what the board should walk away knowing.

**Specific failure modes.**

- *Over-stuffing.* The model will try to fit three claims onto one slide. The board slide has one claim. Period.
- *Chart-junk.* A board slide is where a dishonest default has the most reach — board members read quickly and the visual impression is what sticks. Y-axis zero-baselined; no dual axes; direct-label.
- *Headline hedging.* "Consolidation may yield cost savings" is not a board-ready headline. "Consolidating to Claude Enterprise yields $220k in three-year savings" is. The model's first draft will almost always hedge.

**Provenance specifics.** One row per element: the headline, the exhibit, the takeaway. All three verified by the partner. The board slide is partner-grade; EM-only sign-off is insufficient.

**Pre-flight.** Run the pre-flight even for one slide. Board members are the single most hostile reviewers a deliverable encounters — they have institutional memory, their own data, and no incentive to accept a weak claim. The pre-flight persona is a board member with their own prior view on the topic.

### Format 3 — The one-page memo

Covered in full in [Chapter 3](03-the-one-page-exec-memo-scqa-with-ai.md). Summary of specialisations:

**Shape.** Four-sentence SCQA opener + three body paragraphs + one decision line + one provenance line, tight (350–400 words) or long (700–800 words).

**Primary AI move.** Three-openings loop: three distinct Complications, pick the honest one, rewrite for voice.

**Primary failure mode.** The model's Answer sentence summarises instead of recommending; the Complication under-specifies the forcing function; the voice is consulting-generic.

**Provenance.** Per-paragraph rows plus one row for the decision line.

### Format 4 — The dashboard mock

**What it is for.** A static or semi-interactive visualisation of the operating state the engagement is recommending the client maintain — an ongoing view of a metric set, an alerting rule set, a periodic review cadence. A mock shows *what the dashboard would look like once it exists* so the client can decide whether to build it.

**When it is the right choice.** When the engagement's recommendation includes "stand up an ongoing dashboard"; when the client needs to see the shape of the operating view before they staff or fund it; when the deliverable is "here is what a good metric set for this capability looks like" (e.g., an AI-governance operating metric set per [`mod-108`](../mod-108-client-side-ai-policy-and-vendor-selection/)).

**Shape.** One page (or one artboard). Three to six metric tiles, each with: the metric name, the current value, the target or threshold, the trend indicator, the data source. One or two chart panels for the headline metrics. A legend / source footer naming data owners, refresh cadences, and the review meeting the dashboard feeds.

A critical point: a **mock** is explicitly not a production dashboard. The mock's job is to specify the shape. The build is scoped sideways to an IC engineer or analyst (`ai-augmented-analyst` L20, `applied-ai-engineer` L30; `ai-eval-engineer` L30 if the dashboard tracks model evals). The mock carries no production data. If the mock accidentally looks like it carries production data — because the model populated it with plausible numbers — the client reads it as finished.

**AI commissioning.**

- D1: three candidate metric sets that could answer the operating question. A *governance* dashboard mock from [`mod-108`](../mod-108-client-side-ai-policy-and-vendor-selection/) and a *performance* dashboard mock from [`mod-105`](../mod-105-ai-augmented-quantitative-analysis-and-modelling/) share shape but differ in metric set.
- D2: for the chosen metric set, the mock itself — a text or image specification of each tile.
- D3: the data-source footer — a line per metric naming the system of record and the refresh cadence.

**Specific failure modes.**

- *Plausible-number leakage.* The model will fill in example values for each metric. The client sees the example values and confuses them with their own. **Mandatory:** every example value is wrapped in `[placeholder: …]` or a visually distinct "mock-data" callout. The mock ships with no values that look real.
- *Vanity-metric inclusion.* The model gravitates to metrics that are easy to visualise ("number of users of the AI assistant", "prompts per day"). Vanity metrics drown out the operating metrics (acceptance rate, hallucination incidents, cost per task, time-to-resolution impact).
- *Refresh-cadence silence.* A metric with no refresh cadence is a metric that will not survive its first stale-data incident. Every tile has a named cadence.

**Provenance specifics.** Rows per tile (the metric) and per chart panel. Verified_by names the engagement's data owner for each metric — often the client-side analytics team is confirmed on cadence and source; the consultant and EM verify the metric selection is engagement-appropriate.

**Pre-flight.** The hostile persona for a dashboard mock is the data-engineering team at the client who will have to build it. Attacks the pre-flight will find: missing data-source attribution, metrics with no system of record, cadences that are not operationally feasible, review cadence not matched to decision cycle.

### Format 5 — The scorecard

**What it is for.** A compact multi-criterion evaluation — of vendors, options, initiatives, candidates, policies. The scorecard reduces N options across M criteria to a visual that supports a decision.

**When it is the right choice.** Vendor selection ([`mod-108`](../mod-108-client-side-ai-policy-and-vendor-selection/)); option trade-off analysis in a strategy deliverable; initiative prioritisation in a transformation roadmap; policy-maturity assessment.

**Shape.** A matrix. Rows: options or initiatives. Columns: criteria. Cells: scores or ratings. A column for a summary (weighted score, overall rating, recommended tier). A footer naming the scoring rubric and the weights.

A scorecard has to be honest about *both* the criteria and the scores. Dishonesty hides at the criterion-selection step (you picked the criteria that favoured the option you preferred) and at the weight step (weights set after seeing scores). The AI co-pilot makes both failures faster.

**AI commissioning.**

- D1: three candidate criterion sets for the decision. The sets must differ in *more than wording* — a cost-weighted set, a risk-weighted set, a capability-weighted set. The consultant picks the set that matches the engagement's actual decision frame (not necessarily the one that makes the preferred option win).
- D2: the scoring rubric — what does a "high" rating mean on this criterion, and what does a "low" mean? The rubric is where honesty is anchored.
- D3: the scores themselves — the model can propose scores based on the rubric and the available evidence; the consultant verifies each score against the source material and rewrites where the model's score is off.

**Specific failure modes.**

- *Scoring optimism.* The model tends to spread scores across the middle of the range. Real vendors / options have true weaknesses; forcing explicit low scores on criteria where an option is weak is what gives the scorecard its honesty.
- *Weight-after-score.* If the weights are picked after the scores are visible, the weighting is not a weighting — it is a rationalisation. Lock the weights before scoring and record the lock in the provenance log (`verification_notes: weights locked 2026-01-10 by \[EM\] and \[consultant\] before scoring began`).
- *Criterion drift.* Mid-exercise addition of a criterion that happens to favour the preferred option. Record the criterion set at lock time.

**Provenance specifics.** One row per cell for load-bearing scores (not every cell on a 5×10 matrix — the headline cells where the recommendation rests). Rows for the criterion set, the weights, and the rubric. Verifier: the EM for the criterion set and weights; the analyst for score-against-source verification; the partner for the recommended-tier column.

**Pre-flight.** The hostile persona is a stakeholder whose preferred option loses on the scorecard. They will attack the criterion set, the weights, or the specific scores. Each attack maps to a specific row in the log; the log is what makes the scorecard defensible.

### Format 6 — The decision tree

**What it is for.** A visual representation of a sequence of decisions and their consequences — usually conditional: "if the Q1 pilot hits X, then scale to Y; if it does not, fall back to Z." The decision tree makes the engagement's conditional logic explicit.

**When it is the right choice.** When the recommendation is conditional on a near-future signal; when the client needs to pre-commit to a response plan; when the governance framing requires decision points in sequence (common in pilot-to-scale programs from [`mod-108`](../mod-108-client-side-ai-policy-and-vendor-selection/) or change-management framing from [`mod-111`](../mod-111-change-management-for-client-side-ai-adoption/)).

**Shape.** A tree. Root node is the current decision. Branches are the options. Each branch leads to an outcome node (a measured signal or a decision point). From each outcome, further branches with their own outcomes. Terminal nodes are the end states (go / no-go, scale / pause, accept / reject).

Each node is labelled with:

- *The decision or event the node represents.*
- *The measurable signal that would trigger the branch below it* (for decision nodes) or *the probability or scenario it represents* (for outcome nodes, where defensible).
- *The owner of the decision at this node.*

**AI commissioning.**

- D1: three candidate tree structures. One flat (two levels deep), one deep (four levels), one by actor (who decides what at each step).
- D2: the node labels — the specific signals, probabilities, owners.
- D3: the terminal-node consequences.

**Specific failure modes.**

- *Spurious precision in probabilities.* The model will attach "70%" probabilities to branches with no basis. If you do not have a defensible probability, state the scenario instead.
- *Missing branches.* The model tends to under-populate failure branches. Ask explicitly: *"for every decision node, enumerate the three most likely ways the signal we hoped to see does not come in"*.
- *Owner silence.* Who decides at each node? The model will leave this blank. Fill it in. An unowned decision is an uncommitted decision.

**Provenance specifics.** Row per node, with source for the signal (what data proves the branch should be taken), owner, and the review cadence. Verifier: EM or partner, especially on nodes where the consequence is executive-altitude.

**Pre-flight.** The hostile persona is the owner of a specific branch who thinks they are being set up to own a failure decision. Pre-flight prompts their attack: "I never agreed to this branch" or "this signal is not measurable by my team". Address at the node level.

### Format 7 — The roadmap gantt

**What it is for.** A visual timeline of workstreams and milestones across the engagement's recommended sequence. A gantt shows what happens when, who owns it, where the dependencies are.

**When it is the right choice.** Transformation engagements; pilot-to-scale programs; vendor consolidation migrations (as in the Chapter 3 example); change-management programs from [`mod-111`](../mod-111-change-management-for-client-side-ai-adoption/).

**Shape.** Horizontal time axis (months or quarters, depending on the scale). Rows per workstream (usually three to six — any more and the gantt is unreadable). Bars per workstream with milestones (marked as diamonds) and dependencies (marked as arrows between bars). An owner column on the left. A critical-path highlight.

**AI commissioning.**

- D1: three candidate workstream groupings — by function, by phase, by risk ownership. Pick the one the client's org can actually execute against.
- D2: milestones per workstream — specific, dated, and measurable.
- D3: dependencies — what has to finish before what starts.

**Specific failure modes.**

- *Milestone optimism.* The model will propose aggressive timelines. Pad against the engagement's actual knowledge of how long things take at the client (change windows, approval cycles, hiring ramps).
- *Single-owner ownership.* Every workstream needs one named owner. The model will default to "the AI Transformation Team"; replace with the specific accountable executive.
- *Dependency invisibility.* The model will draw bars without dependency arrows. The critical path is the deliverable's whole point; make it visible.
- *Date drift between deck and reality.* The model may use round-month dates ("Q1", "end-of-March"). Replace with the specific dates the client's calendar actually anchors to (steering-committee dates, board meetings, fiscal boundaries).

**Provenance specifics.** Row per workstream. Source for each milestone (client commitment, vendor commitment, team capacity model). Verifier: EM for workstream groupings and dependencies; the client sponsor should ideally verify the ownership column before the gantt ships — a misowned workstream is the single most common cause of a gantt that is ignored after the steering.

**Pre-flight.** The hostile persona is the owner of the longest-duration workstream, who will be blamed if the gantt slips. Their attack: *"my workstream is understaffed for this timeline"*, or *"I never agreed to this dependency"*. Address at the row level with a capacity or dependency adjustment.

### Format-choice decision table

When an engagement asks "which format should we use?", four questions decide:

| Question | If yes, format tends toward | If no, format tends toward |
|---|---|---|
| Does the audience read the artifact in a meeting with you present? | Deck or decision tree | Memo, dashboard mock, scorecard, gantt |
| Does the audience read the artifact unaccompanied before they decide? | Memo or single slide | Deck |
| Is the artifact's job to show an operating state? | Dashboard mock or scorecard | Memo or deck |
| Is the artifact's job to sequence future actions? | Gantt or decision tree | Memo or scorecard |

A deliverable is often a *bundle* of formats — the steering-committee deck plus the one-page pre-read plus the appendix scorecard plus the roadmap gantt that will be included in the handover. Each component of the bundle uses its own format discipline; the bundle shares a single provenance log keyed by artifact.

### The cross-format invariants

Across the seven formats, five invariants hold:

- **Chapter 1's loop** — brief, draft, judge, rewrite, review — applies to every format. The step sizes change; the loop does not.
- **Chapter 2's exhibit discipline** — chart type to data question, honest scales, no chart junk — applies to every visual in every format.
- **Chapter 3's memo discipline** — SCQA, voice rewrite, decision line — applies whenever the format has prose at exec altitude (deck executive summary, board slide takeaway, dashboard footer, scorecard summary paragraph, roadmap commitment page).
- **Chapter 4's pre-flight** — hostile reviewer, selective-evidence catch, confidence audit — applies to every format before ship.
- **Chapter 5's provenance** — every unit has a human verifier, empty row kills the unit — applies to every format. Non-negotiable.

Mastering the invariants and specialising for the format is the whole module compressed into one sentence.

## Example: Thursday's bundle in practice

Monday morning, the engagement asks for Thursday: the steering deck (12 slides), the CFO pre-read (one-page memo), the board slide for the client's audit committee (one slide), the vendor scorecard (appendix), the quarterly roadmap gantt (appendix).

**Cross-cut brief (Monday morning, 45 minutes, no AI).**

One brief that governs all five artifacts. Same governing thought, same decision requested, specialised audience for each. Length budgets per artifact.

**Drafting pass (Monday afternoon → Tuesday, model + consultant, ~six hours total).**

- Deck: Chapter 1 loop on three candidate outlines; chosen outline drafted to twelve slides.
- Memo: Chapter 3 three-openings loop; body paragraphs.
- Board slide: three candidate headlines; one chart via Chapter 2.
- Scorecard: three candidate criterion sets; lock weights; score against evidence.
- Roadmap gantt: three candidate workstream groupings; milestones and dependencies.

**Judge-and-rewrite pass (Wednesday morning, ~four hours).**

Each artifact runs its own judge-and-rewrite. The shared brief keeps the governing thought consistent across formats.

**Provenance log (built alongside, not after).**

Single shared log keyed by artifact-id + unit-id. By Wednesday afternoon, every row has a `drafted_by` and a `source`; the verification pass fills in the remaining columns.

**Verification (Wednesday afternoon, team).**

Analyst walks all numbers across all five artifacts against workpapers. EM reads the deck, the memo, the board slide. Partner verifies the executive summary slide of the deck, the Answer sentence of the memo, the headline of the board slide.

**Pre-flight (Wednesday evening, ~45 minutes).**

Chapter 4 pre-flight on the deck with two personas (CFO persona + procurement persona). Chapter 4 pre-flight on the memo with the CFO-chief-of-staff persona. Chapter 4 pre-flight on the board slide with a hostile-board-member persona. Scorecard and roadmap are not usually standalone pre-flighted; they go through the deck pre-flight's second-persona pass.

**Fixes (Wednesday evening → Thursday morning, ~90 minutes).**

Triage the pre-flight attacks across the five artifacts. Rewrite. Re-verify the changed units in the log.

**Thursday morning: ship.**

The deck is in the steering by 10 am. The memo is in the CoS's inbox by Wednesday 5 pm. The board slide is in the client's assembled board deck by Thursday noon. The scorecard and gantt are in the appendix.

Total consultant time on the bundle: about fourteen hours end-to-end over Monday–Thursday, of which roughly five hours is AI co-pilot time and nine is human-only time (brief, judge, rewrite, verify, pre-flight, triage). Without the format discipline, the same bundle takes twenty-plus hours and leaves at least one format under-verified.

## Summary

- The invariant discipline (brief → draft → judge → rewrite → review → provenance) is the same for every format. The specialisation is the shape, the altitude, and the format-specific AI failure modes.
- **Executive steering-committee deck** — twelve to twenty slides, exec-summary action-titles, hostile pre-flight, partner sign-off on headline slides.
- **Board-ready slide** — one slide, one claim, one honest exhibit, partner-grade verification; the single most hostile reviewer surface a consultant encounters.
- **One-page memo** — [Chapter 3](03-the-one-page-exec-memo-scqa-with-ai.md); four-sentence SCQA, three body paragraphs, decision line, provenance line.
- **Dashboard mock** — one artboard, three to six metric tiles, mock data explicitly visually distinct, refresh cadence per tile, built by the IC engineer not by the consultant.
- **Scorecard** — matrix of options × criteria; weights locked before scoring; rubric defensible; honest about weaknesses.
- **Decision tree** — explicit signals per branch, named owners per node, enumerated failure branches.
- **Roadmap gantt** — three to six workstreams, named owners, visible dependencies, specific dates anchored to the client's calendar.
- Format-choice depends on four questions: present in the room? decided unaccompanied? operating state? future sequence?
- A typical engagement week ships a *bundle* of formats sharing one brief and one provenance log; the bundle is the unit of pre-flight and sign-off.
- Chapter 1's loop, Chapter 2's exhibits, Chapter 3's memo, Chapter 4's pre-flight, and Chapter 5's provenance apply to every format. Specialise for the shape; do not skip the invariant.
