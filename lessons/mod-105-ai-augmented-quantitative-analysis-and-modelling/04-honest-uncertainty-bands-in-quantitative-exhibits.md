# Chapter 4 — Honest Uncertainty Bands in Quantitative Exhibits

> *A single number on a slide is a claim about the world. Most of the claims we make in consulting quant work are true as a range and false as a point. The exhibit discipline is to say so.*

## Motivation

The quantitative work the module has operated through — sizing a market, modelling a P&L, waterfall-ing a cost base, computing a breakeven, running a pricing sensitivity, valuing an investment — produces numbers. Those numbers go on slides. The default mode in which they go on slides is as *point estimates* to two or three significant figures: "the addressable market is $4.2 billion", "the NPV is $38 million", "breakeven is 42,000 subscribers". Each of those point claims is, in almost every real engagement, a sharper claim than the underlying analysis can support.

This is not a failure of precision. It is a *representational* failure — the exhibit represents a range as a point, which smuggles false confidence into a client decision. Andrew Likierman's "Elements of Good Judgement" names the specific failure: the "delivery" element of good judgement — judgement observable in how you present what you know *and what you do not know* — collapses when the uncertainty is removed from the presentation. Dell'Acqua *et al.* found AI-using consultants were specifically *more confident* in their outputs, including on tasks where the model was wrong. AI leverage, without the uncertainty discipline, drives the point-estimate failure harder.

This chapter is the exhibit-level recovery. It operates [Shape P4 from Chapter 1](01-commissioning-ai-drafted-quantitative-analysis.md#shape-p4--the-carry-the-uncertainty-through-prompt) end-to-end: how to carry sensitivity, scenario, and confidence through from the workpaper to the exhibit so that the band is the headline and the central estimate is one point inside it. The classical consulting-canon references — Likierman on judgement; Minto on exhibit support; Tufte and Knaflic on data-ink — are the backdrop; the specific move is the AI-era specialisation.

## Core concepts

### Three vocabularies: sensitivity, scenario, confidence

The three distinct ways of carrying uncertainty through to an exhibit are often conflated in practice; they are not the same.

- **Sensitivity (one-way, two-way).** Mechanical: what does the answer do if I vary one input over a range, holding others fixed? Produces a one-way table or a two-way tornado / heatmap. Useful for *finding* which inputs matter; produces a narrower band than reality because it assumes independence.
- **Scenario (coherent story).** Causal: what does the answer do under a *coherent story* in which multiple inputs move together in correlated ways because the world is actually in that state? Produces a scenario spread (base / downside / upside; or named cases). Useful for *conveying* a defensible range; wider than the sensitivity band because the correlations are real.
- **Confidence (judgement qualifier).** Epistemic: what is the consultant's calibrated judgement about where the truth is likely to sit? Produces a qualifier — "high confidence the number is above $X"; "we have no useful evidence on retention beyond two years"; "the band is wider than the exhibit shows because we have not modelled competitor response". Usable when the data supports no sharper statement.

Most Level-30 exhibits carry two of the three: a *scenario spread* as the chart, and a *confidence qualifier* as the footnote. Sensitivity is a workpaper artifact; it informs which scenarios to build and which inputs the confidence qualifier names, but typically does not appear on the exhibit itself.

### The exhibit shift: from point to band

The move the consultant makes, and that AI tools actively resist unless commissioned otherwise, is:

- **Before:** headline is a point estimate. The band, if it exists, is in an appendix slide or a subtitle in 8-point type.
- **After:** headline is a band. The central estimate is a labelled point inside the band. The scenarios that define the band are named in the chart; the inputs that drive the spread are in the footnote.

The "after" shape takes three specific forms depending on what the exhibit is for:

| Exhibit type | Shape |
|---|---|
| Market size | A horizontal bar from the downside estimate to the upside estimate, with the central estimate marked; two or three annotations name the sub-scenarios |
| NPV / investment case | A vertical bar chart with one bar per scenario (downside, base, upside), with the sign-of-NPV threshold drawn; the span of the bars is the headline |
| Operating-metric projection (e.g. subscribers over time) | A fan chart or a band — scenarios as separate lines, with the band between downside and upside shaded; confidence qualifier in the footnote |
| Comparative waterfall | Named interventions as bars, each with an error-bar / shaded-tolerance for the amount it contributes; aggregate uncertainty rolled up at the "target" end |

The chart form is not the move. The move is that the exhibit is organised around the *band*, and the central point is secondary. The partner reading the exhibit sees "we think the market is somewhere between $X and $Y, with a central estimate of $Z" — not "the market is $Z".

### Carrying scenarios through: what makes a scenario defensible

The most common place the uncertainty discipline collapses on AI-assisted work is at the scenario-definition step. The model, asked to "produce base / downside / upside scenarios", defaults to mechanical ±10% on every driver and labels the results. The band is numerically wider than the central point but *informationally equivalent* — the three scenarios are not telling the client three different stories; they are telling the same story with slightly different knob settings.

A defensible scenario has four properties:

1. **A story in plain English.** "Downside: a well-funded competitor enters the market in Q3 and prices 15% below us, forcing us to match on list price; retention weakens as subscribers shop around." Not: "downside: all drivers at the pessimistic end of their ranges".
2. **Correlated driver moves consistent with the story.** In the downside above, competitor-induced pricing pressure moves list price *and* gross margin *and* churn. The scenario does not move those three independently; it moves them together because they are the same causal story.
3. **At least one driver held central.** A scenario in which every driver is at its extreme is not a scenario, it is a corner-case bound. The downside story names which drivers move and which do not; the drivers held central are explicit in the workpaper.
4. **Pre-wired against the hypothesis.** The scenarios are the quantitative form of the "if the answer is X, what do we expect to see" hypothesis pre-wiring from [`mod-102/03`](../mod-102-hypothesis-driven-consulting-with-ai-copilots/03-hypothesis-pre-wiring-with-expected-signal-lists.md). The *base* case is the central hypothesis; the *downside* and *upside* are the stories under which the recommendation would flip or be reinforced.

The practical test: if you can state each scenario as one sentence ("in this case, the market goes to $X because of Y, driven by Z"), and the three sentences are actually three different stories, the scenarios are defensible. If the three sentences are rephrasings of "if all our assumptions are wrong in the same direction", they are not scenarios yet.

### Carrying confidence through: Likierman's "delivery" element

Likierman's six elements of judgement — learning, trust, experience, detachment, options, delivery — all appear across the module, but *delivery* is the one Chapter 4 operates on directly. Judgement is observable in how the consultant presents what they know and what they do not know. Two moves to carry delivery through to the exhibit:

- **Name the lowest-confidence input.** Every multi-input model has an input the consultant has the least evidence about. For the specialty-coffee engagement, that input is retention beyond year one. The exhibit footnote or a chart annotation names it: *"NPV band is most sensitive to post-year-one retention, for which we have [specific evidence, or: no direct evidence]; see workpaper W-12-04."*
- **Use the vocabulary of calibrated probability.** Where the consultant has enough evidence, use calibrated language: *"we have high confidence that the market exceeds $X"*; *"we are uncertain whether retention lands above or below Y"*; *"we have no useful evidence on scenario Z and have modelled it with a range only"*. Where calibrated language is unavailable, say so: *"the data available does not support a sharper statement"*.

Both moves are vocabulary moves. The underlying work — the five-step verification loop, the scenario spread — is the same. The exhibit *says so* rather than hiding the uncertainty in the workpaper.

### Carrying AI-origin provenance through

A specific move for the AI-era: where part of the computation was AI-drafted and the consultant has verified it, the exhibit footnote reads in the normal consultant voice ("per W-07 workpaper, verified 2026-11-28") without special AI tagging — the discipline is that the consultant has signed off, and the chain is the chain. Where part of the uncertainty treatment itself is AI-proposed and not independently calibrated (e.g. the model proposed an elasticity range the consultant could not source), the exhibit footnote carries that: *"elasticity range of X–Y is a modelled judgement, not sourced; see workpaper W-11-02 for the reasoning and the counter-cases."*

The point is not to tag "AI touched this" everywhere. The point is to be honest about *which parts of the reasoning rest on the consultant's calibrated evidence* and *which rest on a judgement that happened to be AI-assisted*. The former gets the normal footnote; the latter gets an extra sentence.

### Shape P4 in depth: commissioning the uncertainty treatment

The Shape P4 prompt from [Chapter 1](01-commissioning-ai-drafted-quantitative-analysis.md#shape-p4--the-carry-the-uncertainty-through-prompt) is specialised here for the exhibit output. The commissioning move runs in this order:

1. **Draft the scenario stories first, in prose.** Not in the spreadsheet. The consultant writes (or commissions the model to draft) 2–4 one-sentence scenario stories in English. Each story names the causal mechanism. The consultant edits these until they are three (or four) genuinely different stories, not knob-turns.
2. **Translate stories into driver moves.** For each story, list which drivers move and by how much, which drivers hold central, and why (the causal story). This list is the input to the computation.
3. **Run the arithmetic under each scenario.** Shape P2 with scenario-specific inputs. The model computes the central figure under each scenario.
4. **Run the sensitivity in parallel.** One-way sensitivity on each input under the *base* case. This surfaces which inputs drive the band most, which informs the confidence qualifier.
5. **Draft the exhibit.** The chart is organised around the band; the scenario stories are the annotations; the lowest-confidence input is the footnote.
6. **Draft the confidence qualifier in plain language.** Where calibrated probability vocabulary is available, use it; where not, say so.
7. **Verify the exhibit against the workpaper.** The exhibit numbers tie back to specific workpaper lines (the `exhibit_ref` column from [Chapter 2](02-the-number-verification-discipline.md)); the uncertainty treatment ties to Shape P4 outputs; the footnote is reviewed for honesty.

The order is not optional. Running the arithmetic first (step 3 before step 1) produces the mechanical-knob-turn failure mode, because once you have run the numbers it is hard to retrofit a story to them. Run the stories first.

### The hostile pre-flight for the uncertainty exhibit

Before the uncertainty exhibit leaves the engagement team for partner review, run Shape P3 (hostile reviewer) specifically on the exhibit itself. The prompt specialises here for the uncertainty treatment:

```
Role: hostile reviewer pressure-testing a quantitative exhibit for a
partner review. Your job is to find how the exhibit overstates confidence
or understates uncertainty.

Context:
- The exhibit: {paste the chart image / description, headline figure(s),
  scenario definitions, footnote}
- The workpaper reference(s): {W-XX-YY}
- The business decision this exhibit supports: {one sentence}

Task:
Identify, in priority order:
1. Any point estimate shown without a band or qualifier that the underlying
   data cannot defend.
2. Any scenario that is a mechanical knob-turn rather than a coherent story.
3. Any shared assumption across scenarios that compresses the band
   artificially.
4. Any input whose actual confidence is lower than the exhibit implies.
5. Any implicit assumption (competitor response, static costs, linearity)
   that the exhibit does not disclose.
6. Any rounding / significant-figure convention that overstates precision.

For each, point to the specific element of the exhibit and name the
specific recovery.

Negative constraints:
- Do not grade the exhibit overall; surface specific failures.
- Do not invent facts about the engagement or the sources.

Output: numbered list per the above.
```

The hostile pre-flight catches the three failure modes that most often ship: mechanical scenarios labelled as coherent, shared assumptions that compress the band, and false-precision rounding. Each has a specific recovery in the workpaper.

### Ethical core: why this matters

The uncertainty discipline is not a stylistic preference. It is the specific move by which the consultant preserves the integrity of the client's decision-making. A client who receives a point-estimate NPV of $38 million makes a different decision than one who receives a scenario band of $–12 million to $84 million. If the real distribution is the band, the point estimate is a distortion — a specific form of lie that the exhibit smuggles in.

The partner-review question that the chapter is answering: *"would this client, reading this exhibit, make a different and worse decision because we hid the uncertainty?"* If yes, the exhibit is not ready. The band is the recovery.

AI leverage amplifies both the ability to produce sharper-looking outputs and the temptation to ship them. The discipline exists because the temptation is now stronger than it has ever been.

## Example: the specialty-coffee NPV exhibit

Return to the specialty-coffee subscription launch engagement from the prior chapters. The quant workstream has produced a five-year NPV for the proposed launch. The AI-drafted first pass returned a central NPV of $38.4 million.

**Scenario stories (step 1).** The consultant drafts three scenarios:

- *Base:* "The subscription launches on schedule, lands at market-share estimates consistent with the top-down sizing, and retains customers at rates consistent with the two closest-adjacent businesses the client already operates."
- *Downside:* "A well-funded competitor launches a competing subscription within six months of our launch and prices 15% below us. We match on list price to defend share; gross margin compresses; churn rises as subscribers shop around; year-one acquisition cost holds but subsequent-year retention weakens."
- *Upside:* "The brand launches with the client's existing CRM-based acquisition engine delivering better-than-sector CAC; subscriber retention lands above the adjacent-business benchmark because the subscription provides discovery not just savings; the client holds list price."

Each sentence is a different story, not a different knob-setting.

**Driver moves (step 2).** For each scenario, the consultant names which drivers move:

- *Downside* moves: list price (−15%), gross margin (down by the elasticity-implied amount), retention (−6 pp year 2, −8 pp year 3+). Holds central: CAC (year 1), acquisition volume (year 1), fixed cost structure.
- *Upside* moves: CAC (−15%), retention (+4 pp year 2, +6 pp year 3+), list price (held — upside story assumes no need to cut). Holds central: gross margin, acquisition volume, fixed costs.

**Arithmetic (step 3).** Scenario-specific NPVs: base $38.4M, downside $–8.1M, upside $71.2M.

**Sensitivity (step 4).** One-way sensitivity on each input under base: retention is the most sensitive input, moving NPV by $12M per 2pp retention change; CAC moves NPV by $7M per 10% CAC change; list price moves NPV by $9M per 5% price change. The confidence qualifier names retention.

**Exhibit (step 5).** Chart: three vertical bars labelled with the scenario one-sentence stories, sign-of-NPV line drawn in. Headline above: *"Five-year NPV ranges from $–8M (downside) to $71M (upside); central estimate is $38M."* Not: *"NPV is $38M."*

**Confidence qualifier (step 6).** Footnote: *"NPV is most sensitive to post-year-one subscriber retention, for which the closest available evidence is the client's adjacent CRM-based DTC business (workpaper W-12-04). We have no direct evidence from a specialty-coffee-subscription operation. Sensitivity to retention is modelled explicitly; confidence in the central is correspondingly modest."* And: *"Downside scenario assumes a specific competitor-response story (workpaper W-12-07); other competitor-response stories are plausible and have not been modelled individually."*

**Hostile pre-flight (step 7).** The consultant runs Shape P3 on the draft exhibit. The model surfaces two issues: (a) the upside scenario shares an assumption with the base case about brand-strength driving CAC, which may be weaker than it looks; (b) the terminal cash-flow assumption in year five rolls forward central assumptions in every scenario, meaning the band does not actually reflect the post-year-five uncertainty. The consultant notes (a) in the exhibit footnote and reshapes the terminal treatment for (b) — the terminal value is now shown as a band at the right edge of the chart, not a single value.

**What the consultant does not do.** Carry the $38.4M central as the headline. Label mechanical ±20% sensitivity as "scenarios". Hide the retention qualifier in the appendix. Drop the terminal-value sensitivity because it is "too complicated for the exhibit". Trust the model's drafted scenario definitions without rewriting them as stories first. Each of these is how a quant exhibit ships over-confident and understates what the client needs to know to decide.

## Summary

- A single number on a slide is a claim about the world. Most quant-consulting claims are true as a range and false as a point. The exhibit discipline is to say so.
- Likierman's "delivery" element of judgement — judgement observable in how you present what you know and what you do not know — is the ethical core of the chapter. Dell'Acqua *et al.* found AI-using consultants were specifically more confident, including when wrong; AI leverage amplifies the temptation, so the discipline matters more.
- Three distinct vocabularies: *sensitivity* (one-way, mechanical), *scenario* (coherent story), *confidence* (judgement qualifier). Most Level-30 exhibits carry a scenario spread as the chart and a confidence qualifier as the footnote; sensitivity is a workpaper artifact.
- The exhibit shift is from point to band: the headline is a band, the central is a labelled point inside it, the scenarios that define the band are named in the chart, the inputs that drive the spread are in the footnote.
- A defensible scenario has four properties: a one-sentence story in plain English; correlated driver moves consistent with the story; at least one driver held central; pre-wired against the hypothesis. The practical test is whether the three scenario sentences are actually three different stories.
- The Shape P4 commissioning order is: draft scenario stories in prose first; translate into driver moves; run arithmetic; run parallel sensitivity; draft the exhibit around the band; draft the confidence qualifier in plain language; verify the exhibit against the workpaper. Running the arithmetic before the stories produces mechanical-knob-turn scenarios.
- The hostile pre-flight (Shape P3 on the exhibit) is the final gate before partner review; it catches the three failure modes that most often ship — mechanical scenarios, shared-assumption band compression, false-precision rounding.
- The partner-review question the chapter answers: *would this client, reading this exhibit, make a different and worse decision because we hid the uncertainty?* The band is the recovery.
- [Chapter 5](05-build-vs-commission-delegation.md) picks up the build-vs-commission call: when the engagement requires a shipped artifact rather than an exhibit, how the consultant scopes the IC work to analyst, software-engineer, and AI-engineer peers rather than building IC-level themselves.
