# Exercise 03 — Cost-Reduction Waterfall and Sensitivity

**Estimated effort:** 3 hours.

## Objective

Operate [Pattern 3 of Chapter 3](../03-the-consulting-analysis-patterns.md#pattern-3--cost-reduction-waterfall) end-to-end on a chosen business: commission an AI-drafted cost-reduction waterfall from a baseline P&L; map every intervention back to a specific driver in the Pattern-2 tree (no double-counting); produce one-way and two-way sensitivity on the headline savings; and ship a cost-waterfall exhibit with the sensitivity carried as a band, not hidden in an appendix. The deliverable is a **waterfall workpaper**, a **sensitivity workpaper**, and a **waterfall exhibit** with the uncertainty treatment visible.

The point of the exercise is to practise the move where a plausible-looking savings number — "we can take $Xm out of the cost base" — is decomposed into a defensible sequence of named interventions, each quantified against a sourced driver, with a honest band around the aggregate. The AI makes it easy to generate a long list of "savings categories" that sound good; the exercise is the verification and the sensitivity that make the number defensible.

## Prerequisites

- [Chapter 1](../01-commissioning-ai-drafted-quantitative-analysis.md), [Chapter 2](../02-the-number-verification-discipline.md), and [Chapter 3 Pattern 3](../03-the-consulting-analysis-patterns.md#pattern-3--cost-reduction-waterfall) of this module.
- **Strongly preferred:** the driver-tree workpaper from [Exercise 02](exercise-02-driver-tree-p-and-l-with-ai-assist.md). The waterfall bars map to specific drivers in that tree; the mapping is how double-counting is prevented. If you did not do Exercise 02, do a minimal driver tree first (revenue − COGS − SG&A split by main component) so there is something to map the waterfall to.
- Access to at least one enterprise or no-train-tier AI assistant.
- A workpaper folder with `baseline.md`, `prompts/`, `runs/`, `waterfall.xlsx` (or `.ipynb`), `sensitivity.xlsx`, `exhibit.png`, and `provenance-log.md`.

## Steps

1. **State the baseline.** Pull the baseline P&L from Exercise 02's driver tree (or build a minimal one): total addressable cost base; major cost buckets (COGS, labour, overhead, marketing, distribution) with central values and the driver each depends on. Save as `baseline.md`.
2. **Run Shape P1 — draft the intervention list.** Craft Shape P1 with the task set to produce a *candidate list of 8–15 cost-reduction interventions* for this business, grouped by category (e.g. procurement, process, product-mix, organisational, technology-enabled). For each intervention, the model names: what the intervention is, which driver it moves, an initial order-of-magnitude savings estimate with its basis (a benchmark, a client-reported opportunity, a derived estimate — explicit per intervention). Save the raw output.
3. **Map interventions to drivers.** In the workpaper, for every intervention, record the specific driver it moves in the Pattern-2 tree. If two interventions map to the *same* driver, flag the overlap — only one of them can contribute the full saving on that driver, or the two must be split with a defended rule.
4. **Source the savings estimates.** For every intervention, convert the initial order-of-magnitude to a sourced range:
   - *Benchmark-sourced:* an external reference (public case study, industry association survey, published study). Record the citation.
   - *Client-reported:* the client's own view of what is achievable (from an interview transcript, a leadership input, a prior internal study). Record the reference.
   - *Derived:* a calculation from sourced inputs (e.g. SKU rationalisation savings derived from the driver tree with a defended SKU-count assumption). Record the derivation.
   - *Judgement:* the consultant's view, qualified as such. Explicit in `verification_notes`.
5. **Run Shape P3 — hostile pre-flight.** Prompt the model to identify: double-counting across interventions (same driver claimed twice); benchmark drift (training-era priors applied to a current market); phasing collapse (all interventions shown as year-one when they ramp); and any intervention whose driver-mapping is weaker than the exhibit implies. Address each.
6. **Draft the waterfall.** The waterfall shows the baseline cost (or operating profit) on the left, each intervention as a step (gain or cost), and the ending position on the right. Three disciplines:
   - Each bar is labelled with the intervention name and its driver reference (which leaf in the tree it moves).
   - Each bar has a *range*, not a point — show the uncertainty on each intervention as a thin error band on the bar (or as a separate column in the companion table).
   - The ending position is also a *range*, derived from the aggregate of the per-intervention ranges.
7. **Run one-way sensitivity.** For each intervention, compute the ending position at the low, central, and high savings for that intervention, holding others central. Produce a one-way sensitivity table. The result names which intervention moves the aggregate most.
8. **Run two-way sensitivity on the two most important interventions.** Pick the two interventions the one-way identified as most load-bearing. Compute a 3×3 (low / mid / high × low / mid / high) grid of ending positions. This is the two-way sensitivity table (a mini heat-map). Note the corners — the "both-high" and "both-low" cases — as a bracket on the exhibit.
9. **Draft the uncertainty treatment for the exhibit.** The waterfall headline shows the central aggregate; a *band* beneath the final bar carries the one-way ± aggregate; a footnote names the two most sensitive interventions. This is the [Chapter 4](../04-honest-uncertainty-bands-in-quantitative-exhibits.md) discipline applied to a waterfall.
10. **Write the provenance log.** As before: tool runs, sources, verification steps, the readiness statement.

## Starter guidance

- The most common failure in step 2 is accepting the model's list of interventions without pruning. Expect the raw output to carry at least one intervention that is pure consulting-speak ("optimise organisational structure") without a concrete mechanism. Prune aggressively — if an intervention cannot be described in two sentences with a specific driver attached, it does not belong on the waterfall.
- Step 3's double-counting check is the discipline. The model will produce "SKU rationalisation" and "procurement consolidation" as independent — but if they both touch unit COGS for the same product lines, the saving from one eats the saving from the other. The driver-mapping forces the issue.
- For benchmarks sourced from the model (step 4), the Chapter-2 verification rule applies: a benchmark is not a workpaper line until it is traced to a primary. "Industry average procurement savings is 10–15%" is a model-generated range until a specific reference is behind it.
- Step 7 one-way sensitivity will almost always identify one intervention as 40–60% of the band width. That intervention is the one the engagement's recommendation hinges on; it deserves the deepest sourcing in step 4 and the clearest treatment in the exhibit.
- The two-way sensitivity (step 8) often surfaces an important interaction: two interventions that both over-shoot their central estimates produce a different-shape aggregate than their sum would imply (because a shared constraint — capacity, team bandwidth, timeline — binds at the high end). The exhibit does not usually show the 3×3 directly; it informs the footnote.

## Acceptance criteria

The deliverables are complete when:

- `baseline.md` is explicit about the baseline cost structure and references the Exercise-02 driver tree (or a minimal substitute).
- `prompts/` and `runs/` carry the prompt and raw-output files for Shapes P1 and P3.
- `waterfall.xlsx` has every intervention with a specific driver mapping (no `TBD`; no two interventions mapping to the same driver without an explicit split rule), a sourced savings range (benchmark / client / derived / judgement, labelled), and a verification note per the Chapter 2 column schema.
- The waterfall reconciles: the sum of the intervention bars equals (baseline − ending) within documented rounding.
- `sensitivity.xlsx` has the one-way table with the aggregate ending position at low / mid / high for each intervention, and a two-way 3×3 for the two most load-bearing interventions.
- `exhibit.png` shows the waterfall with per-bar ranges and an aggregate band; the two most sensitive interventions are named in the footnote; the headline is the band, not a point.
- `provenance-log.md` carries the chain and the readiness statement.

## Stretch goals

- **Phasing view.** Add a year-by-year realisation chart showing which interventions land in year one, year two, year three. The flat-waterfall view overstates year-one savings; the phased view is more honest for most engagements.
- **Net-of-cost-to-implement.** For each intervention, add the one-off cost to realise it (a system change, severance, consulting support, training). The waterfall shows gross savings; the exhibit's footnote or a companion table shows net savings after cost-to-implement, which is usually what the client cares about.
- **Counter-intervention sensitivity.** For the most load-bearing intervention, run a scenario in which it under-delivers by 50%. What is the ending aggregate? This is a specific robustness check that maps to the [Chapter 4](../04-honest-uncertainty-bands-in-quantitative-exhibits.md) downside story.
- **Analyst / engineer handoff.** Where would you commission an analyst, and where would you commission an `ai-assisted-software-engineer` (e.g. to build a dashboard the client's team updates as actuals come in)? Write the [Chapter 5 scoping pack](../05-build-vs-commission-delegation.md#the-scoping-pack-what-the-consultant-hands-over) for each.
