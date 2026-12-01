# Chapter 3 — The WBS and Burn Plan Under AI-Assumed Leverage

> *The pyramid shape from Chapter 2 is the staffing claim. The work-breakdown structure and burn plan are the claim made operational: which task happens in which week, which hours flow to which person, which phases assume which AI co-pilot involvement, and what is the weekly burn target the engagement will be measured against.*

## Motivation

The engagement manager runs the engagement against a plan. The plan is the WBS (work-breakdown structure) — the hierarchical decomposition of the engagement's scope into phases, workstreams, tasks, and deliverables — paired with the burn plan: hours and dollars by week, by level, by workstream. Together they are the thing the manager consults every Monday morning to decide whether the engagement is on track, and the artefact the engagement principal references when deciding whether to flag a scope change to the client.

Under the AI-adjusted pyramid, the WBS and burn plan change shape in specific ways. Some tasks collapse in estimated hours because an AI co-pilot carries most of the first draft; some tasks grow in estimated hours because verification and sign-off now live in the plan; some tasks move between levels because the thin-base staffing has reshuffled the span of work. The consultant who builds this plan honestly — neither hiding AI involvement in optimistic hours nor padding verification time into invisible buffers — is the consultant whose engagement will clear Chapter 5's burn-and-recovery check.

This chapter is the mechanics chapter. It builds the WBS and burn plan for the running example, names the AI-assumed productivity multipliers per phase, and specifies the artefacts that let the engagement be run against the plan.

## Core concepts

### What a WBS actually is

The WBS is not a Gantt chart and it is not a task list. It is a *decomposition*: an engagement broken into phases, phases broken into workstreams, workstreams broken into tasks, tasks broken into deliverable components. Each node is a noun, not a verb — it names a piece of the engagement's output, not an action. A good WBS makes every hour the team spends mappable to a node; an hour that does not map to a node is either a planning error or a scope creep signal.

The canonical WBS for a strategy diagnostic has four to six phases:

1. **Mobilisation.** Engagement kickoff, data access, interview roster, AI inventory and policy per `mod-108`, verification policy per `mod-109`.
2. **Hypothesis and issue tree.** Hypothesis-driven engagement shape per `mod-102`; issue tree with MECE check; hypothesis-to-workstream map.
3. **Research and data.** Desktop research (`mod-103`), interviews (`mod-104`), quantitative analysis and sizing (`mod-105`).
4. **Synthesis.** Pattern-finding across research, draft storyline, implications-to-actions.
5. **Deliverable craft.** Deck, memo, exhibits, dashboards (`mod-106`); workshops (`mod-107`) where applicable.
6. **Handover.** Final steering, debrief, handover artefact (`mod-111`).

Under each phase the workstreams of the engagement cut vertically — a diagnostic's workstreams might be Market, Customer, Operations, Economics, Options. A workstream consumes a slice of each phase. The task grain under each workstream × phase is where the plan becomes operational.

### AI-assumed productivity multipliers per phase

The WBS's hours estimates are where AI leverage enters the plan. For each phase × task grain, the consultant attaches an AI-assumed multiplier: the fraction of the historical hour-estimate that now applies, given the AI co-pilot involvement the engagement has designed. The multipliers vary; the honest range is the one the firm has measured on prior engagements, not the trade-press claim.

Current credible ranges for a mature AI-stack engagement team, per the frontier reading in `mod-109` Chapter 7 and the per-phase guidance in `mod-103`, `mod-104`, `mod-105`, `mod-106`:

- **Mobilisation.** Multiplier ~0.9–1.0. Little AI leverage; the work is relationship-building and policy-setting. Modest savings from AI-drafted kickoff comms and interview prep.
- **Hypothesis and issue tree.** Multiplier ~0.85–0.95. The consultant leads; AI helps surface candidate hypotheses and stress-test the MECE check. The judgement is human; the breadth is AI-assisted.
- **Research — desktop sweep.** Multiplier ~0.5–0.7. Deep-research tools (Perplexity Deep Research, Gemini Deep Research, Claude Research, NotebookLM) cut aperture-widening time materially; verification time replaces some of the savings.
- **Research — interviews.** Multiplier ~0.75–0.9. AI-assisted transcript synthesis and coding (per `mod-104`) saves time; interview conduct itself is unchanged.
- **Quant — modelling and sizing.** Multiplier ~0.6–0.8. First-draft SQL, Python, and spreadsheet models from AI co-pilots are faster; verification per `mod-105` adds some of the time back.
- **Synthesis.** Multiplier ~0.9–1.0. Little AI leverage. The pattern-finding and storyline are judgement-heavy; AI as sceptic (per `mod-102`) saves some time, not much.
- **Deliverable craft.** Multiplier ~0.7–0.85. First-draft slide bodies, memo prose, exhibit layouts from AI co-pilots save material time; the hostile-reviewer pre-flight per `mod-109` Chapter 3 adds time back.
- **Workshop design.** Multiplier ~0.7–0.85. First-draft pre-reads and exhibits cut the heavy prep; live-facilitation prep is unchanged.
- **Handover.** Multiplier ~0.9–1.0. The handover artefact per `mod-111` has some AI-drafted components; the relational handover is unchanged.

The pattern: AI leverage is highest on the first-draft research / modelling / deliverable work (multipliers of 0.5–0.8) and lowest on the judgement-heavy mobilisation / synthesis / handover work (multipliers of 0.9–1.0). The engagement-average multiplier for a strategy diagnostic as of 2026 lands around 0.75–0.85 — the engagement saves ~15–25% of total hours, not 50%. The trade-press claim is wrong by a factor of two in either direction.

These are starting ranges; the engagement team's own measurements from prior engagements are the authoritative input. Chapter 5 is the recovery loop when the measured reality does not match the plan.

### Verification time as an explicit line

The common planning failure is omitting verification time. "AI drafts the research deck in two days instead of two weeks" is the saving; "a consultant and an analyst spend a week verifying the deck against primary sources, running the hostile-reviewer pass, and signing off per `mod-109` Chapter 5" is the cost. A plan that counts the saving without the cost is a plan that will blow up in Week 4.

In the WBS, verification is its own task node under each research / modelling / deliverable task, not a hidden overhead. For example, under Research — Market Sizing:

- Task: AI-drafted first-pass market sizing (~8 hours analyst + 2 hours consultant) — this is the drafting saving.
- Task: Verification against primary sources (~16 hours analyst + 6 hours consultant + 2 hours manager) — this is the verification cost per `mod-109` Chapter 2's T0 category.
- Task: Hostile-reviewer pre-flight (~2 hours consultant) — per `mod-109` Chapter 3.
- Task: Sign-off chain entry (~1 hour consultant + 1 hour manager + 0.5 hours partner) — per `mod-109` Chapter 5.

Total: ~38 hours for a sized exhibit. Pre-AI, the same exhibit would have been ~35–40 hours (more drafting, less verification). The engagement saved time overall, but not where the trade-press claim put it; the saving was in the drafting phase, with the verification phase growing to catch the confabulation risk the AI draft introduced.

### The burn plan as weekly commitment

The burn plan takes the WBS hours and schedules them against the calendar. Each week has a planned hour-burn per level, per workstream, and a planned deliverable completion state at week-end. The burn plan is not aspirational; it is a *commitment* the manager will defend on Monday morning when the previous week's actuals come in.

The structure of a burn plan is a matrix:

- Rows: WBS tasks or workstream × phase pairs.
- Columns: weeks of the engagement.
- Cells: planned hours per level per task per week; cumulative completion state.
- Summary row: planned total hours per week per level; planned cumulative cost; planned deliverable state.

Under AI leverage, the burn plan also carries an AI-involvement column per task row — which AI tool(s) are assumed to contribute, which phase(s), and what the AI-assumed multiplier was. This surfaces the AI assumption in the artefact that the manager tracks weekly, so when the AI-assumed multiplier does not materialise, the manager sees it in the same place they see the cost overrun.

A healthy burn plan includes a planned *contingency* — typically 10–15% of total hours — held back against the inevitable surprises. Under AI leverage the contingency should be modestly higher (15–20%) in the first few engagements the firm runs a given AI pattern, because the multipliers are not yet well-calibrated.

### The baseline engagement, in burn-plan form

Return to the running example — the 8-week diagnostic, now at 1-1-3-2 + AI, $720K. The burn plan allocates the ~1,792 planned hours across the eight weeks.

| Week | Phase | Partner | Manager | Consultants (3) | Analysts (2) | Total hours | AI tools in play |
|---|---|---|---|---|---|---|---|
| 1 | Mobilisation + hypothesis | 20 | 32 | 90 | 50 | 192 | — |
| 2 | Hypothesis + research start | 12 | 32 | 108 | 72 | 224 | Perplexity DR, Claude Research |
| 3 | Research sweep | 10 | 32 | 108 | 72 | 222 | DR tools, NotebookLM |
| 4 | Interviews + quant start | 12 | 32 | 108 | 72 | 224 | Claude for interview synthesis; AI-coded models |
| 5 | Quant + synthesis start | 14 | 32 | 108 | 72 | 226 | Verification-heavy; models frozen |
| 6 | Synthesis + draft deck | 10 | 32 | 108 | 72 | 222 | Deck-craft AI co-pilots |
| 7 | Deck finalise + workshops | 10 | 32 | 108 | 72 | 222 | Pre-flight + workshop prep |
| 8 | Final steering + handover | 8 | 32 | 108 | 72 | 220 | Handover drafting |
| **Total** | | **96** | **256** | **846** | **554** | **1,752** | |

Note the total hour count comes in at 1,752 vs. the 1,792 estimate in Chapter 2 — a modest contingency of ~40 hours at the engagement level. Partner time concentrates on Weeks 1 and 5 (kickoff and steering midpoint); manager time is roughly constant; consultant and analyst time is roughly constant with slight ramp through the research phase and slight compression through the synthesis / deliverable phase.

The AI-tool column names what the manager expects to be in play each week. If in Week 3 the deep-research tool fails to produce a credible first-pass sweep, the manager sees it as a Week-3 AI-involvement failure — not as a vague "we're behind" — and triggers the Chapter 5 recovery.

### Three WBS patterns the AI-adjusted plan must contain

A WBS that does not have these three nodes is a WBS that will fail under Chapter 5's recovery check.

- **AI-inventory and policy setup (Mobilisation).** The engagement-level AI inventory per `mod-108` Chapter 7 and the verification policy per `mod-109` Exercise 1. Without the policy, the sign-off chain is improvised; with it, the engagement has a defensible process.
- **Verification-and-sign-off per deliverable (every research / modelling / deliverable task).** Named under each task, not pooled. The pooled version hides the verification time until the burn plan fails.
- **Replan trigger review (weekly, through the engagement).** A standing 30-minute agenda item on the manager's Monday morning: are the AI multipliers landing, is verification time matching plan, is the burn plan on track, do we need to replan or escalate to the principal. Chapter 5 is the replan mechanics; the WBS has to leave space for the ritual.

Each of the three is an engagement hour cost (~5–15 hours over the engagement each); omitting them is where the engagement's margin disappears.

### Communicating the plan to the client

The WBS is primarily an internal artefact; the client-facing version is the SOW's project plan. Under AI leverage, the client-facing version should:

- **Name AI involvement per phase, not per task.** The client needs to see which phases will use which AI tool capacity; they do not need (and should not get) the hour-by-hour breakdown. The transparency bar is the AI-disclosure norm per `mod-109` Chapter 4.
- **State the verification bar explicitly.** "Every deliverable claim is verified against a primary source by a named human before the claim leaves the engagement perimeter" is a sentence in the SOW that signals seriousness. Do not merely imply it.
- **Carry the AI-stack line item.** The $18K AI-stack allocation from Chapter 2's running example is a line in the SOW, not a hidden overhead. The client who sees it priced understands where the value is coming from.
- **Name the replan trigger protocol.** If the AI-assumed productivity does not materialise, what happens? "The engagement team will flag, within one week of discovery, any phase whose AI-assumed productivity is not materialising; the engagement principal will convene with the client to replan scope, timeline, or fee as appropriate." Clients prefer this named to improvised.

## Example: a two-week slice through the baseline engagement

A view of Weeks 2–3 of the running example at task grain, showing the WBS, the AI-involvement, and the verification nodes.

Week 2 — Research sweep start (Workstream: Market).

- Task 2.1. Candidate-landscape sweep via Perplexity Deep Research. AI-assumed: 6 hours of operator time (prompt + review), vs. pre-AI ~30 hours analyst. Owner: analyst A. Artefact: landscape memo draft + source links.
- Task 2.2. Verification of landscape memo against primary sources (industry reports via firm subscription, regulator filings, published academic). AI-assumed: 12 hours analyst + 4 hours consultant. Owner: analyst A + consultant 1. Artefact: verified landscape memo + source ledger entry per `mod-109` Chapter 5.
- Task 2.3. Second-model cross-check via Claude Research. AI-assumed: 2 hours operator time + 2 hours consultant review. Owner: consultant 1. Artefact: delta note on where the two tools agree / disagree.
- Task 2.4. Hostile-reviewer pre-flight on landscape memo. AI-assumed: 1.5 hours consultant. Artefact: pre-flight output + revisions.

Total for the market landscape sweep: ~27.5 hours. Pre-AI equivalent: ~45 hours. Saving: ~17.5 hours — concentrated in the drafting step (Task 2.1), partially offset by the verification and cross-check steps (Tasks 2.2–2.4).

Week 3 — Research sweep continues, parallel workstreams. The same four-task pattern runs across Market, Customer, and Operations workstreams in parallel; the analysts each own one workstream's primary-source verification; consultant time is split across cross-check and pre-flight work.

By Week 3 close, the planned research-sweep hours are ~160 across the two weeks; the pre-AI equivalent would have been ~230–260. The saving is real and measured; the verification bar is held. If the Week-3 hostile-reviewer pass finds material confabulation in the Market landscape memo, the replan trigger fires and Chapter 5 is invoked.

## Summary

- The WBS decomposes the engagement into phases × workstreams × tasks; the burn plan schedules the hours against the calendar; together they are the manager's weekly measurement.
- AI-assumed productivity multipliers are per-phase, with credible 2026 ranges of ~0.5–0.7 (research, modelling) through ~0.9–1.0 (mobilisation, synthesis, handover). Engagement-average saving for a strategy diagnostic lands around 15–25% of total hours.
- Verification time is an explicit line in the WBS, not a hidden overhead. The saving is in the drafting step; the verification step grows.
- The burn plan carries an AI-involvement column per task so that when AI assumptions fail, the failure is visible in the same artefact as the hour overrun.
- Three mandatory WBS nodes under AI leverage: AI inventory + policy setup; per-deliverable verification + sign-off; weekly replan-trigger review.
- The SOW's client-facing version of the plan names AI involvement per phase, the verification bar explicitly, the AI-stack line item, and the replan protocol.
- The running example's eight-week burn plan comes in at ~1,752 hours against a ~1,792 estimate, with a modest engagement-level contingency and specific per-task AI involvement called out.
