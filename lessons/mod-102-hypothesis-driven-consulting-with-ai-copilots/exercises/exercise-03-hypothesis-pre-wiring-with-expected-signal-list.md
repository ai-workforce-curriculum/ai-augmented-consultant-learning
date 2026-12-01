# Exercise 03 — Hypothesis Pre-Wiring with Expected-Signal List

**Estimated effort:** 2 hours.

## Objective

Pre-wire a **central hypothesis** for a real-shape engagement using the Chapter 3 three-list format and cross-check the pre-wiring against an analytic plan. Operate the AI co-pilot in the *widening* role to generate candidate signals for H+ (confirming), H− (disconfirming), and H' (counter-hypothesis) lists; prune to the load-bearing few; and run a coverage / discrimination / threshold-feasibility cross-check against the planned analyses. The output is a one-page **pre-wiring memo** a partner could sign off on, plus the signal-widen output, the pruned three-list file, the analytic-plan cross-check, and (where relevant) a short assumption log for signals that are real-but-unobservable this engagement.

## Prerequisites

- Chapter 3 of this module.
- Exercise 01 recommended but not required — if you have a current issue tree (or a tree from an active engagement), use its most load-bearing branch as the source of the hypothesis for pre-wiring. If not, pick a central hypothesis from a diagnostic you are working on or from one of the three [`projects/`](../../../projects/) outlines.
- Minto / Rasiel vocabulary for hypothesis-first work (assumed).
- Access to at least one AI co-pilot.
- A rough analytic plan for the engagement: which analyses you plan to commission in [`mod-103`](../../mod-103-ai-augmented-research-and-competitive-intelligence/) (research sweep), [`mod-104`](../../mod-104-ai-augmented-interviews-and-qualitative-synthesis/) (interviews), and [`mod-105`](../../mod-105-ai-augmented-quantitative-analysis-and-modelling/) (numbers / modelling). A one-page bullet list is enough.

## Steps

1. **State the hypothesis and counter-hypothesis.** Write H as one sentence — specific, testable, naming a direction and (where possible) a threshold the recommendation would depend on. Write H' as one sentence — a *competing* world, not the simple negation of H. Save in `prewiring-memo.md` under a "hypotheses" section.
2. **Compose the signal-widen prompt.** Use the Chapter 3 skeleton. Four parts: context (client / sector / engagement / phase), H verbatim, H' verbatim, and the three-list widening ask with the flagging constraints (unobservable signals; non-discriminating signals). Save as `signal-prompt.md`.
3. **Run the widen pass.** Ask the co-pilot for 10 signals per list (H+, H−, H'). For each signal, require three fields: *(a)* the observable, *(b)* the data source that would surface it (interview / SQL / research tool / document), *(c)* the threshold that counts as "signal fired". Instruct the model to flag signals that depend on data you cannot plausibly verify in this engagement and signals where the same observation would satisfy more than one list (non-discriminating). Save as `signal-widen-output.md`.
4. **Prune each list to the load-bearing few.** Reduce each list to 4–8 signals. Preference order in pruning: (i) drop non-discriminating signals; (ii) rewrite unobservable signals to be observable within the engagement *or* move to the assumptions log; (iii) prefer signals that fire in multiple sources (an interview *and* a research triangulation *and* a number) over single-source signals; (iv) keep signals whose thresholds are concrete — a number, a count, a named pattern. Save as `three-lists.md`.
5. **Build the analytic-plan cross-check table.** One row per signal (across all three lists). Columns:
   - *Signal* (short name)
   - *List* (H+ / H− / H')
   - *Data source*
   - *Threshold*
   - *Planned analysis that surfaces it* (name the specific research query / interview question / SQL cut / model output)
   - *Discrimination* — which other list's signal it distinguishes against
   - *Threshold feasibility* — can the planned analysis actually reach the threshold given the data granularity and sample size you have?
   Save as `crosscheck-table.md`.
6. **Act on the cross-check.** For each row:
   - If *coverage* is missing (no planned analysis would surface the signal), either add the analysis to the plan, rewrite the signal to be reachable by the current plan, or move it to the assumptions log.
   - If *discrimination* is missing (no signal pair distinguishes H+ from H− or from H'), the plan is not a test. Re-work until at least one signal pair discriminates each world against the others.
   - If *threshold feasibility* is missing (e.g., "≥ 4 of 6 interviews" when only 3 interviews are scheduled), either scale the threshold to the real plan or expand the plan.
   Record every change in `crosscheck-table.md`.
7. **Assumptions log.** For every signal that was moved to the assumptions log (unobservable or infeasible this engagement), note the implied effect on the deliverable's confidence qualifier (Chapter 2's SCQA Answer), the risk-register entry for the deliverable, and the handover implication ([`mod-111`](../../mod-111-change-management-for-client-side-ai-adoption/)). Save as `assumptions-log.md`.
8. **Produce the one-page pre-wiring memo.** One page, structured:
   - *Hypothesis.* H verbatim.
   - *Counter-hypothesis.* H' verbatim.
   - *Signal lists.* H+, H−, H' as tables (signal / source / threshold).
   - *Cross-check summary.* 3–5 bullets on coverage, discrimination, and threshold feasibility, naming the specific plan changes that resulted.
   - *Scoring rule.* One paragraph of the form *"If H+ fires on ≥ N signals including {the most load-bearing one}, the recommendation stands as drafted. If H− fires on ≥ N signals, or if {the discrimination-critical signal} fires toward H', the memo's Answer rewrites toward {the alternative scoping}, consistent with Exercise 02's draft {X}."* The scoring rule is the point of the whole exercise.
   - *Assumptions log pointer.* One line referring to `assumptions-log.md` with the number of entries.
9. **Partner-read test.** Hand the memo to a colleague (or re-read in 48 hours) and time how long it takes to answer: *"what would need to be true for the recommendation to stand, and what would make it collapse?"* Target: under two minutes. If longer, the memo is not yet pre-wiring; it is a long-form argument. Tighten.

## Starter guidance

- The most common failure is an H' that is really just *¬H*. "H: AI forecasting improves inventory ≥ 2%." "H' (bad): AI forecasting does not improve inventory ≥ 2%." That is not a counter-hypothesis; it is the negation. A real H' is *"the client cannot capture the gains because of X structural reason"* — a different explanatory frame, not the absence of an effect.
- The model will under-produce H− signals and over-produce H+ signals. The counter is to run H− in a *separate prompt or session* with the hypothesis phrased in the opposite direction, and then merge the outputs. The small extra prompt cost pays off in less-biased widening.
- For quantitative hypotheses, the threshold should always be a number with a unit and a time window ("≥ 2% inventory-cost reduction on the top-SKU subset within six months", not "material inventory improvement"). Vague thresholds are where confirmation bias runs through.
- If your engagement is interview-heavy and short on quantitative signals, work hard to produce quantitative signals anyway. A pre-wiring that rests entirely on interview thresholds ("≥ 4 of 6 directors say X") is weaker than one that triangulates interview + research + a number. [`mod-105`](../../mod-105-ai-augmented-quantitative-analysis-and-modelling/) covers the number-commissioning move.
- Treat the assumptions log as a first-class artifact, not a dumping ground. Every entry is honest acknowledgement that a signal is out of reach this engagement; it feeds the SCQA's confidence qualifier and the handover's risk register.

## Acceptance criteria

The deliverables are complete when:

- `signal-prompt.md` is a four-part prompt with explicit H, H' statements and the three-list / flagging constraints.
- `signal-widen-output.md` has 10 raw signals per list, each with (signal / source / threshold) fields, with the model's own flags for unobservable and non-discriminating.
- `three-lists.md` has 4–8 load-bearing signals per list; non-discriminating and unobservable signals are either rewritten or moved to the assumptions log.
- `crosscheck-table.md` has one row per retained signal with coverage / discrimination / threshold-feasibility columns and a disposition note where any of the three failed.
- The analytic plan has been modified (or the hypothesis scoped) to achieve coverage and at-least-one-signal-per-world discrimination; the changes are recorded.
- `assumptions-log.md` names every real-but-unobservable signal and its implication for the deliverable's confidence qualifier and risk register.
- The one-page pre-wiring memo contains the hypothesis, counter-hypothesis, three signal tables, cross-check summary, scoring rule, and assumptions-log pointer, and is legible to a partner in under two minutes.
- H' is a genuinely different explanatory frame, not the simple negation of H.

## Stretch goals

- Run the signal-widen prompt across **two independent providers** and compare which provider produced more disconfirming-list signals (model-dependent). Note any signal only one provider surfaced that you kept.
- Pair this exercise with Exercise 02: after the pre-wiring is complete, re-check whether your SCQA Answer's confidence qualifier is honest given the signals the engagement can and cannot reach. Rewrite the Answer if the pre-wiring surfaced a gap.
- Pair with Exercise 04: run the Chapter 4 sceptic prompts against the pre-wiring memo. The sceptic is far more effective when it has the H+ / H− / H' lists as input — it audits your commitments rather than reasoning from scratch.
- For a quantitative-heavy engagement, draft the actual SQL / Python stub (or commission from your analyst) for the most load-bearing quantitative signal, with a stated acceptance test on the output format and verified-numbers discipline per [`mod-105`](../../mod-105-ai-augmented-quantitative-analysis-and-modelling/).
- If the engagement has multiple central hypotheses, pre-wire a second one and note where the signal lists overlap — a signal that fires for two hypotheses is more load-bearing than one that fires for only one, and the pre-wiring exercise is faster the second time.
