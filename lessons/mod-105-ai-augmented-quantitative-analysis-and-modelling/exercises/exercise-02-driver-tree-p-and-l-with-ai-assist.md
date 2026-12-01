# Exercise 02 — Driver-Tree P&L with AI Assist

**Estimated effort:** 3 hours.

## Objective

Operate [Pattern 2 of Chapter 3](../03-the-consulting-analysis-patterns.md#pattern-2--driver-tree-p-l-modelling) end-to-end: commission an AI-drafted driver tree for a specific business, source and populate the driver values, reperform the tree against a known historical period, and produce a driver-tree exhibit view that names the two or three drivers the recommendation will move. The deliverable is a **driver-tree P&L workpaper** (spreadsheet or notebook) and a **driver-tree exhibit** showing how operating profit decomposes into its drivers.

The point of the exercise is to practise the *driver decomposition* move — hand the model an operating description and have it produce a tree where every leaf is a modellable quantity — and then to use the tree as an operating model that reproduces the past before it is used to model the future. A driver tree that cannot reproduce last year's P&L is not yet an operating model; it is a plausible arrangement of numbers.

## Prerequisites

- [Chapter 1](../01-commissioning-ai-drafted-quantitative-analysis.md), [Chapter 2](../02-the-number-verification-discipline.md), and [Chapter 3 Pattern 2](../03-the-consulting-analysis-patterns.md#pattern-2--driver-tree-p-l-modelling) of this module.
- Access to at least one enterprise or no-train-tier AI assistant.
- A concrete business to model. Pick from:
  - *(a)* a company whose annual report / 10-K is publicly available (a listed retailer, a listed SaaS company, a listed consumer brand) — the public filing is the "client's financials" for the reperform step;
  - *(b)* a client-realistic business you describe synthetically (include a reported P&L you construct for the reperform step — note that it is synthetic in the workpaper);
  - *(c)* the specialty-coffee subscription business threaded through the module chapters, if you already have the module's example data to hand.
- A workpaper folder with `business-description.md`, `prompts/`, `runs/`, `workpaper.xlsx` (or `.ipynb`), `exhibit.png`, and `provenance-log.md`.

## Steps

1. **Write the business description.** On one page, describe the business as the model needs to know it: what it sells; through what channels; to what customer segments; with what cost structure (as much as the public filing or your synthetic description supports); the reported P&L you will reconcile against (revenue, gross margin, operating margin, net income — at least). Save as `business-description.md`.
2. **Run Shape P1 — draft the driver tree.** Craft [Shape P1](../01-commissioning-ai-drafted-quantitative-analysis.md#shape-p1--the-draft-the-structure-name-the-inputs-i-need-prompt) with the task set to produce a *driver tree* decomposing operating profit into: revenue (volume × price × mix) − COGS (unit cost × volume × channel mix − possibly a scale effect) − fixed operating cost − customer acquisition cost − tax. Ask for *every leaf named* and *no values filled in*. Save the raw output.
3. **Review the structure for missing drivers.** Scan the tree for drivers the model omitted that matter for your chosen business: seasonal effects, channel-specific cost structures, geographic splits, product-mix-driven margin differences, one-off costs (restructuring, tariffs, FX). Add them to the structure in the workpaper. Do *not* re-ask the model and paste a wider tree — the point is that the consultant reviews and augments, not that the model's first pass is accepted.
4. **Source and populate the drivers.** Pull values from the public filing (segment disclosures, MD&A, notes) or your synthetic description. For every driver, record: value, unit, vintage, source (down to filing page / table / line item), source class. Flag any driver you cannot source as a judgement value with a defended range (not a point).
5. **Reperform against the known period.** Compute the P&L from the sourced drivers and compare to the reported P&L. If the computed P&L matches reported to within 2–3% on each headline line (revenue, gross profit, operating profit), the tree is operational. If it doesn't, there is a driver missing or miscomputed. Find the gap; do NOT paper over it by adjusting a driver value to force reconciliation.
6. **Run Shape P3 — hostile pre-flight.** Prompt the model to pressure-test the tree: *which driver values are you sceptical of? Which drivers are missing? Where is the assumed independence of two drivers (price and volume, volume and unit cost) likely to be wrong for this business?* Save the output and address each.
7. **Draft the exhibit.** The driver-tree exhibit has two canonical shapes:
   - A *tree diagram* with operating profit at the top, decomposed down to leaf drivers, each leaf labelled with its central value and unit.
   - A *tornado / sensitivity-ordered* view showing which drivers, if moved to the upper or lower end of a defined range, move operating profit most.
   Produce one of the two, or both. The headline: *"operating profit is most sensitive to [driver X], then [driver Y], then [driver Z]"* — not a single central operating-profit figure.
8. **Name the recommendation lever.** Based on the sensitivity, name the one or two drivers the engagement's recommendation would most want to move (or the engagement would most want the client to defend). The exhibit annotates these. This bridges the driver-tree analysis to the strategic recommendation; it is the "so what" of the exhibit.
9. **Write the provenance log.** Tool runs, source references (filing names and pages), the reperform result (difference vs. reported, line by line), the verification steps, the partner-walk-back readiness statement.

## Starter guidance

- The reperform step (5) is the gate. If your tree does not reproduce the reported P&L within a few percent, do not proceed to use it forward-looking. The usual culprits: a cost bucket that aggregates multiple drivers you have split; an "other" revenue line in the filing; a tax rate that is an effective rate different from the statutory rate the model drafted. Hunt the gap.
- If your tree reconciles too *perfectly* to reported — down to the dollar — you have probably back-filled a driver with the reported figure. Note where this happens explicitly, and recognise that those drivers are not genuinely sourced.
- The model will happily invent operating ratios. Watch for: "assume 65% gross margin"; "assume $12 CAC"; "assume 4% monthly churn". For a listed company, the gross margin is in the filing; CAC is harder — usually a derived or estimated figure that goes in `verification_notes` as a judgement.
- The tree is not the exhibit. The tree is the operating model; the exhibit is what the audience reads. Expect the exhibit to carry 5–8 drivers out of the 15–25 in the tree — the rest are workpaper-only.
- The sensitivity-ordered view (tornado) is often more useful for the client than the tree diagram. The tree shows structure; the tornado shows *which drivers to care about*.

## Acceptance criteria

The deliverables are complete when:

- `business-description.md` describes the business and includes the reported P&L lines the tree will reconcile against.
- `prompts/shape-p1.md` and `prompts/shape-p3.md` are in the folder with the four-part prompt shape and your context explicit.
- `runs/` has raw output files for each Shape P1 and Shape P3 run.
- `workpaper.xlsx` has the driver tree with all leaves populated per the [Chapter 2 column schema](../02-the-number-verification-discipline.md#the-workpaper-shape).
- The reperform step is documented: computed vs. reported for revenue, gross profit, operating profit, and net income; the difference is within 2–3% on each or the gap is explained.
- Every driver has a source or is flagged as a judgement value with a defended range; no driver is a model-generated point estimate.
- The Shape P3 output is addressed line-by-line in the workpaper.
- `exhibit.png` is a tree diagram or a tornado (or both) with the two or three recommendation-lever drivers annotated.
- `provenance-log.md` carries the full chain and the partner-walk-back readiness statement.

## Stretch goals

- **Forward projection.** Project the P&L forward one year under the base case, by moving each driver to its expected next-year value. This is a bridge to [Exercise 04](exercise-04-scenario-band-and-uncertainty-exhibit.md).
- **Driver-tree on an intervention.** Pick a specific operating intervention the client (or the chosen listed company) might consider and show how it moves one specific driver in the tree. This is the Pattern-3 waterfall bridge; expand in [Exercise 03](exercise-03-cost-reduction-waterfall-and-sensitivity.md).
- **Analyst scoping pack.** Write the [Chapter 5 scoping pack](../05-build-vs-commission-delegation.md#the-scoping-pack-what-the-consultant-hands-over) you would hand an analyst to produce this workpaper if the engagement included one. Where in the process would the analyst's AI co-pilot work most pay off?
- **Partner walk-back dry-run.** Partner with another learner and have them walk back three random drivers from your exhibit to their sources. Note any where the walk-back exceeded a minute.
