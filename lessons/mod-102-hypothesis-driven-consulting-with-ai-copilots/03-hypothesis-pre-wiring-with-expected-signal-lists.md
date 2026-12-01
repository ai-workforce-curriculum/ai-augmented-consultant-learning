# Chapter 3 — Hypothesis Pre-Wiring with Expected-Signal Lists

> *"If the answer is X, what do we need to see?" — before the analysis, in writing, with the model widening and the consultant committing.*

## Motivation

The most-overlooked step between a hypothesis and an analysis is the one where you commit, in advance, to what would count as evidence for and against. In classical consulting practice, Rasiel calls this **pre-wiring the answer** (a cadence move: the engagement team writes the expected answer before the analysis so the analysis is a test, not a search). In scientific practice, the same move is called a **pre-registration** or an **expected-signal specification**. In case-interview practice, it is the "if X is true, I'd expect to see A, B, C" habit that distinguishes a strong candidate from a weak one.

The move exists because of a well-documented asymmetry: humans are far better at *finding evidence that supports a view they already hold* than at *noticing the absence of evidence that would disconfirm it*. Confirmation bias is the shorthand; the empirical literature on hypothesis testing (Wason's 2-4-6 task, Nickerson's review of confirmation bias) is stable and old. AI co-pilots do not fix the asymmetry — they make it faster and more confident. The model, asked to find evidence for your hypothesis, will find something. The model, asked what evidence *should* be present if your hypothesis is true but is not, is less fluent — and that lower fluency is exactly the asymmetry you need to lean on.

Pre-wiring with expected-signal lists is the chapter's discipline. Before the analysis runs, write down what you should see if the hypothesis is true, what you should see if it is false, and what you should see if a specific counter-hypothesis is true. Run the AI co-pilot in the widening role for each list (what signals is the consultant forgetting to expect?), then cross-check the analytic plan against the lists. If the planned analyses cannot distinguish the three worlds, the plan is a search for confirmation, not a test. Rewrite the plan before you burn the week.

## Core concepts

### Why pre-wire — the three concrete payoffs

Pre-wiring is sometimes dismissed as ceremony. It is not. It pays off three ways on every engagement that does it.

- **It catches analytic plans that cannot discriminate.** An engagement that plans a demand-forecast feasibility study is burning weeks if, when you write the expected signals, you discover that *every world* (the hypothesis is true / false / something else) would produce the same observable result from the planned analysis. That means the analysis is not a test — it is a measurement that cannot tell your worlds apart. You catch this before you commission the work.
- **It breaks the confirmation loop.** Analysis commissioned without a pre-wired disconfirming-signal list drifts toward whichever signals are easiest to find in the data, which is usually the confirming ones. Analysis commissioned with a pre-wired list is scored against the list, not against vibes.
- **It shortens the write-up.** By the time the analyses return, you already know which signals mattered and what their presence or absence would mean. Chapter 5's end-of-day sanity check and the eventual deliverable (see [`mod-106`](../mod-106-ai-augmented-deliverable-craft/)) are faster when the scoring rubric was written in advance.

The time cost is small — a mature consultant pre-wires a hypothesis in 30–60 minutes, more for a central hypothesis. The time saved is measured in days.

### The three-list format

For every hypothesis you plan to test, write three lists.

- **List H+ (confirming).** *If the hypothesis is true, what should we observe?* The signals you would expect to see — in the data, in the interviews, in the research. Each entry is concrete and testable, not atmospheric: "interview question 5 draws a specific named workflow from 4 of 6 directors" is a signal; "most interviewees agree there's a problem" is not.
- **List H− (disconfirming).** *If the hypothesis is false, what should we observe?* The signals that would force you to revise. This list is the one most consultants omit, and the one the AI co-pilot is most useful for widening — the model is good at producing candidate disconfirmers when asked explicitly for them.
- **List H' (counter-hypothesis).** *If a specific alternative hypothesis is true, what should we observe instead?* Not the negation of H, but a competing world. For a growth-strategy hypothesis of "demand-side driver", the counter-hypothesis might be "supply-side driver" — the signals that distinguish the two live here.

Each signal entry has three fields:

1. The **signal** itself — concrete, observable.
2. The **data source** that would surface it — interview X, SQL query Y, research tool Z, a specific document. If no data source exists, flag it; see "unobservable signals" below.
3. The **threshold** — what count, magnitude, or pattern counts as the signal firing (e.g., "≥ 4 of 6 interviews", "≥ 20% of markdown units", "appears in ≥ 2 independent tools in the research sweep").

The three fields matter. A signal without a data source is an assumption, not a test. A signal without a threshold is a judgement call made in the moment the data arrives — which is exactly when confirmation bias has the most leverage.

### The AI co-pilot's role: widening the lists

The widening prompt is the Chapter 1 move applied to signals. The model is good at generating candidate signals you might not have thought of; the consultant commits to which signals are load-bearing.

Prompt skeleton:

```
Context: {client / sector / engagement / what phase we are in}
Hypothesis under test (H): "{one sentence, testable, specific}"
Current best counter-hypothesis (H'): "{one sentence}"

Help me build three signal lists:

1. If H is TRUE, what should we observe?
   Give me 10 concrete, testable signals. For each, state the data
   source a consultant could plausibly commission (interview / SQL /
   research tool / document) and a threshold that counts as "signal
   fired".

2. If H is FALSE, what should we observe? (not just the negation of
   the above — the active disconfirmers.) 10 signals, same fields.

3. If H' is TRUE instead, what should we observe that would be
   inconsistent with H? 10 signals, same fields.

Flag signals that depend on data I cannot plausibly verify in a
six-to-sixteen-week engagement. Flag signals where the same
observation could satisfy both H+ and H' (non-discriminating).
```

Treat the model's output as the long list; prune to the tight list yourself.

- Keep 4–8 signals per list — enough to triangulate, not so many that each one is weakly checked.
- Prefer signals that fire in multiple sources (an interview *and* a research triangulation *and* a number) over any single-source signal.
- Explicitly reject the non-discriminating signals the model flagged, and the unobservable ones (either rewrite them to be observable within the engagement or route them to the assumptions log — see [`mod-101/03`](../mod-101-role-ladder-and-engagement-contract/03-the-engagement-lifecycle-under-ai-leverage.md)).

### Cross-checking the analytic plan

Pre-wiring the signal lists is only half the chapter's work. The other half is comparing them to the analytic plan — the research you have commissioned in [`mod-103`](../mod-103-ai-augmented-research-and-competitive-intelligence/), the interviews in [`mod-104`](../mod-104-ai-augmented-interviews-and-qualitative-synthesis/), the numbers in [`mod-105`](../mod-105-ai-augmented-quantitative-analysis-and-modelling/) — and asking whether the planned analyses will actually surface the signals on the list.

The cross-check has three questions:

- **Coverage.** For each signal on each list, is there a planned analytical move that would surface it? If not, add the move (expand the interview protocol; add a research query; add a quantitative cut). If the move is infeasible this engagement, mark the signal as "scoped out" and name the implication for how strongly you can claim the result.
- **Discrimination.** For each pair of lists (H+ vs H−; H+ vs H'; H− vs H'), is there at least one signal whose presence or absence distinguishes the two? If not, the planned analyses cannot tell the worlds apart — no amount of execution will make that plan a test. Rewrite the plan or revise the hypothesis to be one the plan can test.
- **Threshold feasibility.** For each signal, is the threshold reachable with the data the plan produces? A signal of "appears in ≥ 4 of 6 director interviews" is reachable only if you have 6 interviews planned; a signal of "≥ 20% of markdown units" is reachable only if the planned data pull has markdown-unit granularity. If not, either revise the threshold or revise the plan.

The output of the cross-check is a short written note — the **pre-wiring memo** — that lives in the engagement workspace. One page. Hypothesis, counter-hypothesis, three signal lists, coverage/discrimination/threshold table. The partner on the engagement should be able to read it in two minutes and either sign off on the analytic plan or push back on what is missing.

### Unobservable signals and the assumptions log

Not every signal that would discriminate the worlds is observable this engagement. A signal of "a direct comparison with a peer retailer at 10x the client's scale" may be true-but-infeasible — no peer will share internal forecast-miss data with you. The right move is not to delete the signal; it is to:

1. Name the signal in the list as **unobservable within this engagement**.
2. Move it to the **assumptions log** — the explicit list of things the engagement is assuming rather than testing.
3. State what the assumption implies for the deliverable: a lower-confidence claim, a stronger qualifier in the SCQA (Chapter 2), a specific risk in the handover ([`mod-111`](../mod-111-change-management-for-client-side-ai-adoption/)).

The assumptions log is one of the most honest artifacts an engagement produces. It is the honest-disclosure norm from [`mod-101/02`](../mod-101-role-ladder-and-engagement-contract/02-the-operating-contract-classical-canon-plus-ai-augmented-specifics.md) in operational form: the client sees what you tested *and* what you had to assume.

### When to pre-wire — and how often

Pre-wire every central hypothesis: the ones whose answer would materially change the deliverable's recommendation. Common pattern on a 10-week strategy engagement: 3–5 central hypotheses, each pre-wired once at the top of the analysis phase, re-visited once mid-engagement when evidence arrives and the governing thought may need updating (Chapter 5).

Do not pre-wire every sub-hypothesis — the ones whose answer only affects where you point a single analysis. For those, the signal list is implicit in the analysis plan itself: an SQL query has a result column, a research query has an expected source. Pre-wiring every one is ceremony; pre-wiring the central ones is discipline.

### Pre-wiring makes the sceptic prompt bite harder

Chapter 4's sceptic-prompt discipline — prompting the model to surface disconfirming evidence and counter-hypotheses — is more effective when the pre-wiring exists, because the sceptic prompt can be given the H− and H' lists as input: *"here is what we said we would observe if the hypothesis is false; here is what we have observed; walk me through where our analysis is weak"*. Without the pre-wiring, the sceptic prompt is asked to reason from scratch; with it, the sceptic is auditing a commitment. Chapter 4 picks up this thread.

### The classical-canon anchor

Pre-wiring is not a novel move. Minto's pyramid is a backward-chained pre-wiring exercise — the governing thought at the top specifies what the supporting arguments must contain, which specifies what the evidence must look like. Rasiel's cadence builds pre-wiring into the week — hypothesis review in the morning, write-up in the afternoon, sanity check in the evening. Likierman's *judgement is observable in choices* applies: pre-wiring makes the judgement explicit, in writing, before the analysis. The AI co-pilot's contribution is scale and speed — the widening of the signal lists — not the pre-wiring itself.

## Example: pre-wiring the merchandising-AI hypothesis

Return to the retailer engagement. One central hypothesis: *AI-assisted demand forecasting will produce ≥ 2% inventory-cost reduction on the top-SKU subset the pilot targets.* The pilot decision — and the memo's recommendation — hinges on this being plausible.

**Hypothesis (H):** AI-assisted demand forecasting will produce ≥ 2% inventory-cost reduction on the top-SKU subset the pilot would target, in the first six months of operation.

**Counter-hypothesis (H'):** The 2% is achievable in peers but not in this client, because the master-data layer (three unreconciled hierarchies) blocks the forecast quality the pilot needs.

**List H+ (true — six signals, pruned from model's ten):**

1. Peer benchmarks from ≥ 2 independent AI-forecasting case studies at retailers in the 1–5x scale range of this client show inventory-cost reductions of ≥ 2% within 6 months. *Source:* desktop research sweep (`mod-103`), triangulated. *Threshold:* ≥ 2 independent, scale-comparable cases.
2. The client's top-SKU subset covers ≥ 60% of forecastable units by volume. *Source:* SQL on the extract (`mod-105`). *Threshold:* ≥ 60%.
3. A back-test of a simple AI forecaster (prophet-grade baseline) on the client's historical data shows ≥ 5% MAPE improvement over the current manual forecast on the top-SKU subset. *Source:* AI-generated Python back-test (`mod-105`). *Threshold:* ≥ 5% MAPE improvement; verified end-to-end.
4. The merchandising directors interviewed can name specific SKU categories where the current forecast fails in predictable, model-tractable ways (seasonality, promotional cannibalisation). *Source:* interviews (`mod-104`). *Threshold:* ≥ 4 of 6 directors.
5. The client has a named owner for the master-data reconciliation on the same calendar as the pilot. *Source:* internal client confirmation; stated in steering notes. *Threshold:* owner named with an email and a date.
6. Peer AI-vendor references cited by the client's shortlisted vendors include ≥ 2 retailers of comparable complexity with results published. *Source:* vendor reference calls + research sweep. *Threshold:* ≥ 2, complexity-matched.

**List H− (false — six signals):**

1. Peer benchmarks consistently cluster at 1–2% only at retailers with single, clean product hierarchies; cases at retailers with multi-hierarchy environments cluster at 0–1% or report failure. *Source:* research sweep. *Threshold:* the pattern is the pattern across ≥ 3 independent cases.
2. The top-SKU subset covers < 40% of forecastable units. *Source:* SQL. *Threshold:* < 40% (the pilot would not have enough scope to produce 2% at the aggregate level).
3. The back-test MAPE improvement is < 2%. *Source:* Python back-test. *Threshold:* < 2% average, verified.
4. Interviewed directors describe the forecast-miss as *stochastic / seasonal-shock-driven* rather than *systematic*, suggesting the forecast gap is not model-tractable. *Source:* interviews. *Threshold:* ≥ 3 of 6 directors describe it this way.
5. No named owner for master-data reconciliation on the pilot calendar. *Source:* client confirmation. *Threshold:* absence.
6. The two shortlisted vendors cannot produce a comparable-complexity reference. *Source:* reference calls. *Threshold:* absence of ≥ 2 comparable references.

**List H' (counter — master-data blocks it — four signals):**

1. Back-test MAPE improvement drops by > 50% when the hierarchy layer is included in the input (i.e., multi-hierarchy inputs confuse the forecaster). *Source:* Python back-test with and without hierarchy inputs. *Threshold:* > 50% drop.
2. The client's own data engineers independently flag master-data as the primary blocker when asked without leading. *Source:* unstructured prompt in the data-engineering interviews. *Threshold:* ≥ 2 of 3 data-engineers flag it unprompted.
3. The named master-data owner (if any, per H+#5) cannot commit to a reconciliation milestone within the pilot's six months. *Source:* conversation with named owner. *Threshold:* absence of committed milestone.
4. Peer retailers with multi-hierarchy environments report longer time-to-value (> 12 months, not 6) in independent cases. *Source:* research. *Threshold:* ≥ 2 independent cases.

**Cross-check against the analytic plan.**

- Coverage. Every signal has a data source and a threshold. Two need plan adjustments: H+#1's "scale-comparable cases" means the research sweep (`mod-103`) must explicitly search for the 1–5x scale range, not just any peer case — add to the research charter. H'#2's "unprompted" requires an interview protocol note — add to the interview guide (`mod-104`).
- Discrimination. H+#3 and H−#3 are the most load-bearing: the back-test either clears 5% MAPE improvement or does not. That one analysis discriminates. H+#1 vs H−#1 is a research-sweep call. H+#5 vs H−#5 is a yes/no on client ownership. H' is partially discriminated by H'#1 (hierarchy-sensitivity back-test) and H'#3 (named-owner commitment). The plan can tell the three worlds apart on at least three independent dimensions. Pass.
- Threshold feasibility. The 60% top-SKU threshold assumes the SQL extract has unit-level granularity — confirmed. The 5% MAPE threshold is a judgement call rooted in the forecasting literature — document it in the pre-wiring memo so the number is not arrived at post-hoc. The interview thresholds require 6 director interviews — confirm the number is on the schedule.

**Pre-wiring memo.** One page. The three lists above, the cross-check, and a one-paragraph note: *"If H+ fires on ≥ 4 of 6 signals with the back-test (#3) and the named-owner signal (#5) both included, the recommendation stands as drafted. If H− fires on ≥ 3 of 6 signals, or H'#1 fires, the memo's Answer rewrites toward a scoped pilot gated on data-foundation readiness, consistent with Chapter 2's SCQA draft C. The scoring is written here so the Partner can audit how the analysis maps to the recommendation when the week's work returns."*

The pre-wiring memo takes you an hour. It saves the engagement from a late-week scramble to re-score evidence after the recommendation has quietly drifted — which is the common failure in engagements without one.

## Summary

- Pre-wiring commits in writing — before the analysis — to what you would observe if the hypothesis is true (H+), false (H−), or if a specific counter-hypothesis is true (H'). Each signal has a data source, a threshold, and a concrete observable.
- The AI co-pilot's role is to widen the signal lists — 10 candidates per list from the model, pruned by the consultant to 4–8 load-bearing signals. Explicit prompt asks for H−, H', and flags non-discriminating or unobservable signals.
- The cross-check against the analytic plan asks three questions: coverage (every signal has a planned analytical move), discrimination (every pair of lists has at least one distinguishing signal), threshold feasibility (every threshold is reachable by the data the plan produces).
- Unobservable signals move to the assumptions log and update the confidence qualifier in the SCQA (Chapter 2) and the honest disclosure in the deliverable ([`mod-109`](../mod-109-honest-uncertainty-and-anti-hallucination/)).
- The pre-wiring memo is one page and lives in the engagement workspace. The partner should be able to audit how analysis maps to recommendation in two minutes.
- Pre-wiring makes the Chapter 4 sceptic prompt bite harder, because the sceptic is given the H− and H' lists as input and asked to audit a commitment, not reason from scratch.
- Pre-wire every central hypothesis, not every sub-hypothesis. 3–5 pre-wirings on a 10-week engagement is typical.
