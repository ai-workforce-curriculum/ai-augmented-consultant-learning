# Exercise 04 — Scenario-Band and Uncertainty Exhibit

**Estimated effort:** 3 hours.

## Objective

Operate [Chapter 4](../04-honest-uncertainty-bands-in-quantitative-exhibits.md) end-to-end on an NPV workstream: commission the DCF structure, build three *coherent scenarios* (not mechanical knob-turns), compute NPV under each, name the lowest-confidence input, and ship an **uncertainty-exhibit** where the headline is the scenario band and the central NPV is one labelled point inside it. The deliverable is a **DCF workpaper**, a **scenario-definition memo**, a **sensitivity workpaper**, and the **uncertainty-exhibit** itself with its Likierman-style confidence footnote.

The point of the exercise is to practise the move where a plausible-point NPV — the model returns "$38.4M" and the consultant is tempted to ship it — is reframed as a defensible range with named scenarios. The AI makes point estimates fast; the exercise is producing the band around them and designing the exhibit so the band lands as the message.

## Prerequisites

- [Chapter 1](../01-commissioning-ai-drafted-quantitative-analysis.md), [Chapter 2](../02-the-number-verification-discipline.md), [Chapter 3 Pattern 6](../03-the-consulting-analysis-patterns.md#pattern-6--npv-with-scenario-bands), and [Chapter 4](../04-honest-uncertainty-bands-in-quantitative-exhibits.md).
- **Strongly preferred:** the driver tree from [Exercise 02](exercise-02-driver-tree-p-and-l-with-ai-assist.md). The DCF's free-cash-flow projection should come out of the driver tree, not from independently plugged assumptions.
- Access to at least one enterprise or no-train-tier AI assistant that supports in-chat code execution.
- A concrete investment decision to value. Pick from:
  - *(a)* a launch or expansion decision for the business you modelled in Exercise 02;
  - *(b)* the specialty-coffee subscription launch threaded through the module chapters;
  - *(c)* a sector-realistic investment case you build from scratch with a specific business decision (yes / no / scope).
- A workpaper folder with `investment-case.md`, `prompts/`, `runs/`, `dcf.xlsx` (or `.ipynb`), `scenario-memo.md`, `sensitivity.xlsx`, `exhibit.png`, and `provenance-log.md`.

## Steps

1. **Write the investment case.** On one page: the specific decision being valued (yes / no / scope, with a date); the investment amount(s); the time horizon; the discount rate (with its basis — client's WACC, a hurdle rate, a sourced reference); the free-cash-flow build structure (driver-tree based, if from Exercise 02). Save as `investment-case.md`.
2. **Run Shape P1 — draft the DCF structure.** Prompt the model to produce a DCF structure with: projection period (typically 5 years), terminal value (growth model or exit multiple — name which), discount factors, FCF build (EBIT × (1−tax) + D&A − CapEx − ΔWC, or your preferred form), per-year composition. Every leaf named, no values filled. Save the raw output.
3. **Run Shape P2 — the base-case arithmetic.** With drivers populated from the Exercise-02 tree (or sourced independently), run the arithmetic for the base case. The model returns the per-year FCF, the terminal, and the discounted NPV. Record the output in the workpaper.
4. **Decompose the base NPV.** Compute the terminal's share of NPV vs. the projection period. If terminal is 60%+, this is important: the headline is heavily driven by assumptions about year 6+. Record the composition.
5. **Draft the scenario stories in prose, before the arithmetic.** On the `scenario-memo.md`, write 2–4 scenarios as *one-sentence stories in plain English*, each naming a causal mechanism:
   - *Base:* the central hypothesis — what we think happens, and why.
   - *Downside:* a specific story — a competitor move, a demand weakening, a cost shock, a regulatory change. Name the mechanism.
   - *Upside:* a specific story — market expansion, operating leverage, differentiation holding.
   - *(Optional) Fourth scenario:* if a specific stress case matters for this decision (e.g. a regulatory ban, an acquisition opportunity), include it.
   The test: can you state each as one coherent sentence that is *different from the others as stories*, not just as knob positions?
6. **Translate stories into driver moves.** For each scenario, list which drivers in the Exercise-02 tree move (and by how much) and which drivers hold central. Include the causal reason — "retention weakens because competitor entry reduces pricing power". A scenario where every driver moves is a corner-case bound, not a scenario.
7. **Run Shape P2 per scenario.** Compute NPV under each scenario, using the scenario-specific driver moves. Record each central NPV and the composition (projection vs. terminal).
8. **Run one-way sensitivity on the base case.** For each driver, hold others central and vary this one across its defended range; compute NPV. Produce the one-way table. Identify the two or three drivers whose variation moves NPV most.
9. **Name the lowest-confidence input.** Among the most-sensitive drivers, which does the consultant have the least independent evidence about? (For the specialty-coffee thread: post-year-one retention, as the Chapter-4 example names.) This input will get the confidence qualifier in the exhibit.
10. **Run Shape P3 — hostile pre-flight on the exhibit.** Draft the exhibit (step 11) first in sketch form, then run Shape P3 against the draft: is the band the headline, or the central? Are the scenarios genuinely different stories, or knob-turns? Is terminal-value share disclosed? Is the lowest-confidence input named? Is there an implicit assumption (competitor response, static costs) the exhibit does not disclose? Address each line.
11. **Draft the exhibit.** The exhibit shape: vertical bar chart with one bar per scenario (downside, base, upside), each labelled with the scenario's one-sentence story; the sign-of-NPV line drawn in; the span of the bars is the headline; the central estimate is a labelled point. Beneath or beside, a one-paragraph confidence footnote names the lowest-confidence input and any non-modelled assumption.
12. **Write the provenance log.** Shape prompts and runs, the sources, the verification steps, and the readiness statement.

## Starter guidance

- The scenario-prose step (5) is the gate against the mechanical-knob-turn failure mode. Do not skip it or write the scenarios after computing them. If you cannot state the three scenarios as three different stories, you do not yet have scenarios — you have sensitivity cases.
- The order in step 5 → 6 → 7 matters. If you run the arithmetic first and then retrofit stories, the stories will look mechanical. Writing the stories first keeps them honest.
- Terminal-value share (step 4) is often the uncomfortable number — 65–80% is common for growth businesses. Resist the temptation to hide it; the exhibit should acknowledge it. The sensitivity on terminal growth is then one of the key drivers in step 8.
- The Shape P3 pass on the exhibit (step 10) is often the step that changes the headline. The chapter's failure modes — mechanical scenarios, shared-assumption band compression, false-precision rounding — all surface here if the pre-flight is honest.
- The Likierman "delivery" move is one sentence of calibrated language in the footnote. "We have high confidence that NPV is positive under the base case; we have moderate confidence under plausible competitor-response scenarios; we have no direct evidence on retention beyond year three, which drives the band." The honesty in the sentence is the exhibit's integrity.
- Do NOT round the central NPV to three decimals. If the band spans $–8M to $71M, "$38.4M" central is spurious precision; "around $38M" or "$38M ± $45M band" is more honest.

## Acceptance criteria

The deliverables are complete when:

- `investment-case.md` names the decision, the investment, the horizon, the discount rate with its basis, and the FCF build structure.
- `prompts/` and `runs/` carry Shape P1, Shape P2 (one per scenario), and Shape P3 raw outputs.
- `dcf.xlsx` has the DCF structure populated for each scenario, with per-year FCF, terminal, discount factors, and NPV, all traced to driver-tree leaves per the Chapter-2 column schema.
- The terminal-value share of NPV is computed and recorded.
- `scenario-memo.md` has one-sentence stories for 3 (or 4) scenarios, each with a named causal mechanism. The scenarios are stories, not knob-positions — a reader can state the difference between them in plain English.
- The driver moves per scenario are listed in the workpaper with causal justification; at least one driver holds central per scenario (no scenario moves every driver).
- `sensitivity.xlsx` has the base-case one-way sensitivity identifying the two or three most-sensitive drivers.
- The lowest-confidence input is named in the workpaper and in the exhibit footnote.
- `exhibit.png` shows the three (or four) scenario NPVs with the band as the headline and the central as a labelled point. Each scenario bar is annotated with its one-sentence story. The sign-of-NPV line is drawn. The confidence footnote is one honest paragraph.
- The Shape P3 hostile-review findings are each addressed in the exhibit or explicitly rejected with a reason.
- `provenance-log.md` carries the chain.

## Stretch goals

- **Two-way scenario sensitivity.** Pick the two drivers the one-way identified as most-sensitive and produce a 3×3 (low / mid / high × low / mid / high) NPV matrix. Show the sign-of-NPV frontier — which combinations of the two drivers flip NPV from positive to negative? This is often the most honest exhibit the client reads.
- **Monte Carlo view.** For teams that have the stats background, run a Monte Carlo over 3–5 of the most-sensitive drivers with defended distributions, and compute a P10 / P50 / P90 for NPV. The three-scenario exhibit is still the headline; the Monte Carlo is in an appendix with the distribution assumptions explicit.
- **Decision-shape framing.** Reframe the exhibit from "what is the NPV" to "under what conditions do we decide yes / scope / no". This is often more useful for the client than the NPV itself — the exhibit shows the decision boundary rather than the point estimate.
- **Terminal-value stress.** Compute NPV under a *flat* terminal (growth = 0) and under a *haircut* terminal (apply a 25–50% discount to the terminal value). Record both. If the recommendation flips under terminal stress, the exhibit footnote carries that, and the decision shifts from "is NPV positive" to "do we believe in year 6+".
- **Engineer-commission scoping.** Write the [Chapter 5 scoping pack](../05-build-vs-commission-delegation.md#the-scoping-pack-what-the-consultant-hands-over) for an `ai-assisted-software-engineer` to build an interactive version of the exhibit (sliders on the inputs, live scenario recomputation) for the client's CFO team to use after the engagement ends. What is in scope; what is deliberately out.
