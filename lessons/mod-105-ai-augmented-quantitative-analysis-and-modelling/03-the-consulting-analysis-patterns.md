# Chapter 3 — The Consulting Analysis Patterns, Specialised for AI Assistance

> *The same six analytical shapes have been powering strategy and operations engagements for forty years. AI does not replace them; it specialises how the consultant drafts them and what fails fastest when the model is loose.*

## Motivation

Most of the quantitative work a Level-30 consultant commissions on a strategy, operations, or diligence engagement will land in one of six recurring patterns: bottom-up / top-down market sizing, driver-tree P&L modelling, cost-reduction waterfalls, breakeven analysis, pricing sensitivity, and NPV with scenario bands. These are not niche techniques; they are the quantitative grammar of management consulting. Rasiel and Cosentino name the first five; Koller-Goedhart-Wessels and Damodaran name the sixth; every engagement is some combination.

This chapter specialises [Chapter 1's](01-commissioning-ai-drafted-quantitative-analysis.md) commissioning pattern and [Chapter 2's](02-the-number-verification-discipline.md) verification discipline to each of the six. For each pattern, the chapter names: the shape of the analysis, where AI assists, the recurring failure mode, and the verification move that catches it. The chapter is dense by design — each pattern gets a short section with a concrete AI-specific move, not a textbook treatment of the pattern itself (which is in the prerequisites).

## Core concepts

### Pattern 1 — Market sizing: bottom-up and top-down

The classical move: estimate a market in dollars (or units), by two independent methods, and reconcile the gap.

- **Bottom-up** builds the market as a chain of multiplicative drivers: population × target-share × usage-rate × price × frequency. Each driver is sourced; the product is the market.
- **Top-down** carves a known larger market by category share: global coffee market × specialty share × subscription share × US share.

The two methods should triangulate. If they diverge by more than a defensible amount, one of them is wrong — usually in a locatable input.

**Where AI assists.** Draft the bottom-up tree (Shape P1) with candidate drivers the consultant has not attached; draft the top-down category chain; draft the spreadsheet arithmetic once inputs are sourced (Shape P2); propose top-down alternative routes (Shape P3) when the first top-down relies on a weak reference. In-chat execution (Code Interpreter / Advanced Data Analysis) is useful here — the model can run the sizing against pasted inputs in seconds.

**Recurring failure modes.**

- *Hallucinated denominator.* The model confidently cites a population figure, a penetration rate, or a usage frequency that it has made up. Every leaf must be sourced; ungrounded leaves are flagged.
- *Vintage mismatch.* Bottom-up and top-down use figures from different years, and the reconciliation that looks clean is actually comparing different eras.
- *Shared-assumption triangulation.* Bottom-up and top-down reach the same answer because they both lean on the same underlying figure (as in the [Chapter 2](02-the-number-verification-discipline.md) worked example). The triangulation is weaker than it looks.

**Verification move.** The Chapter 2 five-step loop, with the shared-assumption check added: the workpaper surfaces which inputs appear in both the bottom-up and the top-down chain, and the exhibit footnote qualifies "the two methods agree" if the overlap is load-bearing.

**AI commissioning move.** After the bottom-up and top-down are drafted, ask the model to list every input that appears in both chains. If the overlap list is empty, the triangulation is genuine; if not, the exhibit footnote carries the qualifier.

### Pattern 2 — Driver-tree P&L modelling

The classical move: decompose a P&L into its driver inputs — volume, price, unit cost, fixed cost, tax — so that an intervention can be modelled by changing a single driver and the whole P&L updates. The driver tree is the operating model of the business for the purpose of the engagement.

**Where AI assists.** Draft the tree structure from an operating description; propose candidate drivers the consultant has not attached (channel mix, customer-segment split, geographic split, product-mix split); generate the spreadsheet / Python formulas with every driver named; pressure-test for missing operating levers.

**Recurring failure modes.**

- *Invented operating ratios.* The model will cheerfully fill in "assume 65% gross margin", "assume $12 CAC", "assume 4% monthly churn" — all without a source. These ratios feel grounded because they are plausible for the sector; they are not grounded for this client. Every ratio is a workpaper line.
- *Missing driver.* The model's tree omits a driver that matters for this business — a seasonal effect, a channel-specific cost structure, a tax rate that differs by jurisdiction. Shape P3 (hostile reviewer) is the move to surface this.
- *Linearity assumption.* The model treats volume × price as if the two are independent when, for this business, they are not (price elasticity moves volume; volume moves unit cost through scale). The driver tree needs a flag where the independence is assumed.

**Verification move.** Reperform the P&L against the client's own financials for a known historical period: plug last year's drivers into the tree, confirm it reproduces last year's P&L. If it doesn't reconcile, the tree is wrong (missing driver, miscomputed, mis-scoped) and the consultant finds the gap before using it forward.

**AI commissioning move.** After the structural tree is drafted, feed the model the client's most recent reported P&L and ask: "what driver values would make this tree reproduce this P&L?" The model's back-calculated driver values are the first sanity check; the consultant then reconciles them to the client's actual operating data.

### Pattern 3 — Cost-reduction waterfall

The classical move: visualise a path from a baseline cost to a target cost as a sequence of named interventions, each contributing a quantified bar. The waterfall is both an analysis and an exhibit — the exhibit shape is a Minto-level governing thought ("here is how we get from current to target"), which the chart embodies.

**Where AI assists.** Draft candidate intervention categories (procurement consolidation, SKU rationalisation, shift-mix changes, overhead reduction, process automation, make-vs-buy); draft the quantification per intervention; produce the waterfall chart data; cross-check against benchmarks the model can surface from its training.

**Recurring failure modes.**

- *Double-counting.* Two interventions target the same spend; the waterfall shows both as independent, and the total savings are overstated. The model does not natively detect this.
- *Benchmark drift.* The model cites "industry benchmark for procurement savings is 10–15%" from training-era priors that may not reflect the current market. Any benchmark lands as a workpaper line with a primary source.
- *Phasing collapse.* All interventions shown as fully realised in year one; the waterfall is a static accounting view, not a realistic rollout. The consultant's phasing judgement is the correction.

**Verification move.** Build the waterfall from the baseline P&L driver tree (Pattern 2), so that every bar in the waterfall is a change to a specific driver, and the total ending position reconciles to the P&L driver tree with the drivers updated. If the waterfall total does not reconcile to the updated P&L, interventions are double-counting or phantom.

**AI commissioning move.** Ask the model to map every intervention to the specific driver it moves in the Pattern-2 driver tree. If two interventions map to the same driver, flag the overlap; the consultant then decides which is dominant or how to split the credit.

### Pattern 4 — Breakeven analysis

The classical move: find the volume (or price, or cost) at which contribution covers fixed costs, so that a decision can be framed as "do we believe we can clear this threshold?".

**Where AI assists.** Draft the breakeven formula per the definition of the problem (volume, price, utilisation, time-to-breakeven); produce the breakeven chart; run sensitivity on the breakeven to input changes; propose candidate thresholds for comparison against the client's history or competitor history.

**Recurring failure modes.**

- *Confused contribution margin.* The model treats gross margin as contribution margin, missing variable-overhead components. Or it treats all overhead as fixed when parts are semi-variable. The breakeven number is wrong by a material amount.
- *Static breakeven under dynamic pricing.* The breakeven volume holds unit price constant; a price move to clear the breakeven changes the unit price. The breakeven is a function of price, not a single number.
- *Time-to-breakeven lumping.* A multi-year ramp-up where the fixed costs are also ramping gets collapsed into a single-period breakeven; the real question is cumulative cash breakeven, which the model does not compute unless asked.

**Verification move.** Chapter 2 step 3 (reperform via a different path): the model's spreadsheet formula is cross-checked by hand on a single sample point. If the model's formula says "breakeven volume is 42,000 units", the consultant confirms by plugging 42,000 units into the full P&L driver tree and checking that profit is zero. If not, the formula is wrong somewhere.

**AI commissioning move.** Ask the model to state the breakeven definition in words before writing the formula, naming contribution margin and what sits in the fixed-cost bucket. Then write the formula. Then reperform by hand. The three-step sequence catches the contribution-margin confusion that the model will otherwise slide past.

### Pattern 5 — Pricing sensitivity

The classical move: estimate how profit moves with a change in price, incorporating demand response (elasticity). The analysis supports a price-change recommendation: raise, hold, cut, differentiate.

**Where AI assists.** Draft the pricing-sensitivity table (profit at different price points, assuming different elasticities); propose candidate elasticity ranges from sector priors; frame scenarios around specific pricing moves (list-price increase, promotional cut, segment-specific differentiation).

**Recurring failure modes.**

- *Ungrounded elasticity.* The model proposes an elasticity figure from training-era priors. Elasticity is highly specific to the product, segment, moment, and competitor set; the model's generic figure is almost always weakly grounded. The consultant sources elasticity from client-specific data (historical price moves and the volume response) or qualifies the estimate as a judgement range.
- *Unilateral-move assumption.* The model computes pricing sensitivity as if the competitor does not respond. For most pricing decisions of consequence, the competitor does respond; the band on the answer needs to carry that.
- *Static cost base.* A pricing move that changes volume also changes unit cost through scale; the sensitivity table that holds unit cost constant overstates (or understates) margin response.

**Verification move.** Where the client has run a historical price move, reperform the pricing sensitivity *backward* on that episode — did the model's elasticity, applied to the historical price move, reproduce the actual volume response? If not, the elasticity needs recalibration. Where no historical analogue exists, the exhibit carries the elasticity as a *range*, not a point, and the sensitivity carries a competitor-response band.

**AI commissioning move.** Ask the model to list every assumption the pricing-sensitivity table depends on: elasticity value, cost structure, competitor response, segment mix. For each, ask the model to name whether the assumption is sourced (point to the workpaper line) or a judgement (point to the Chapter 4 uncertainty treatment). Any assumption that is neither is a gap.

### Pattern 6 — NPV with scenario bands

The classical move: discount the cash flows of an investment to a present value, subtract the investment cost, and recommend yes/no based on the sign of the NPV — with scenarios (base, downside, upside) that carry the band around the headline.

**Where AI assists.** Draft the DCF structure (projection period, terminal, discount rate, free-cash-flow build); propose scenario definitions anchored in coherent stories; compute the NPV under each; draft the sensitivity to discount rate and terminal-growth assumptions; produce the scenario-band exhibit.

**Recurring failure modes.**

- *Terminal-value tyranny.* 60–80% of a DCF's NPV typically lives in the terminal value. The model's drafted terminal-growth assumption, if ungrounded, dominates the answer. The consultant sources terminal-growth to a defensible range (long-run GDP, long-run industry CAGR) and names the sensitivity explicitly.
- *Discount-rate hand-wave.* The model proposes a WACC from priors; the WACC is not calibrated to the client's capital structure or the project's risk profile. This moves NPV by factor-of-two amounts.
- *Scenarios that aren't scenarios.* The model generates "base / downside / upside" by mechanical ±10% on every driver, not by a coherent story. The band compresses or expands uninformatively. Chapter 4 names this failure mode.
- *Point NPV carried as the answer.* The central NPV is shown to three decimals and treated as the number. The band disappears into a subtitle. Chapter 4 operates the recovery: the band is the answer; the central is one point inside it.

**Verification move.** The sensitivity-to-terminal-growth and sensitivity-to-discount-rate tables land as workpaper lines with explicit sensitivity. If a 100 bp change in WACC flips the sign of NPV, the exhibit carries that; the recommendation is qualified accordingly. The reconciliation of the DCF structure against the Pattern-2 driver tree is the other anchor: the free-cash-flow inputs to the DCF are the outputs of the driver tree, not independently plugged.

**AI commissioning move.** After the draft DCF is produced, ask the model: "what fraction of the NPV comes from the terminal value, and what fraction from the explicit projection period?" If the answer is 70% terminal, the exhibit carries the terminal assumption prominently; the sensitivity is to the terminal growth rate first, discount rate second. The composition of the NPV is a Likierman-style honest-judgement artifact in its own right — Chapter 4 picks this up.

### Across-pattern moves

Three operating patterns recur across all six analytical shapes:

- **Structure before numbers.** Shape P1 (draft structure, name inputs) always runs before Shape P2 (write the arithmetic). The structure is where the model's pattern-matching helps most; the arithmetic is where inputs matter most.
- **Reperform via a different path.** The model's drafted computation is reperformed independently — spreadsheet checked in Python, SQL checked by hand on one row, Python checked by spreadsheet. A shared implementation path does not re-verify the work; a shared sourcing path does not re-verify the sourcing. The verification needs an axis the first path did not touch.
- **Band, not point.** For every pattern, the deliverable number is a range or a scenario spread, not a single-point estimate. Chapter 4 is the depth read; the invariant to carry forward is: the answer is the band.

## Example: the six patterns on the specialty-coffee engagement

Return to the specialty-coffee subscription launch engagement from [Chapter 1](01-commissioning-ai-drafted-quantitative-analysis.md). Across the ten-week engagement, the quant workstream deploys five of the six patterns:

- **Market sizing (Pattern 1).** Bottom-up and top-down sizing of the 2025 US addressable market, as worked through in Chapters 1 and 2.
- **Driver-tree P&L (Pattern 2).** A tree for the proposed subscription business: customers × average revenue per customer × gross margin − fixed operating cost − customer acquisition cost. The driver tree is reconciled against the client's existing DTC business line for the three overlapping drivers (fulfilment cost per box, customer-service cost, gross margin on coffee) and treats the three new drivers (subscription CAC, retention, box-value mix) as modelled quantities with ranges.
- **Cost waterfall (Pattern 3).** Not a cost-reduction waterfall this time — rather, a *startup cost waterfall* showing the one-off and ramp-up costs from launch to breakeven. Candidate categories: platform build, inventory pre-positioning, launch marketing, operational scale-up, contingency. The model drafts the categories; the consultant populates each with sourced quotes or client-provided estimates.
- **Breakeven (Pattern 4).** Monthly subscriber breakeven: at what active-subscriber count does the business cover its ongoing fixed costs? The breakeven is reperformed against the driver tree — plugged back as a volume that should zero out profit. The exhibit also carries *time-to-breakeven* (cumulative cash breakeven) because the ramp-up matters more than the steady-state breakeven for an investment decision.
- **NPV with scenario bands (Pattern 6).** Five-year NPV of the launch under three coherent scenarios: *base* (penetration and retention land at the central estimate), *downside* (competitor enters with a price cut; retention weakens), *upside* (brand strength drives retention above central and a price premium holds). The exhibit on slide 12 of the deck carries the three-NPV band with a Likierman-style confidence qualifier — see [Chapter 4](04-honest-uncertainty-bands-in-quantitative-exhibits.md).

Pattern 5 (pricing sensitivity) is scoped out of this engagement because launch pricing is pre-committed by the client's brand team; the team's decision is launch-vs-no-launch, not price-level.

**What the consultant does not do.** Stack the five patterns as independent analyses; reconcile them to the one driver tree. Carry each pattern's output as a point; carry each as a band. Trust the model's drafted elasticity, retention, or WACC; source each. Let the terminal-value dominate the NPV without saying so in the exhibit footnote. Each of these is a specific failure mode the chapter has named; each has a specific catch move built in.

## Summary

- Six analytical patterns cover most strategy / operations / diligence quant work: bottom-up / top-down market sizing, driver-tree P&L, cost-reduction waterfall, breakeven, pricing sensitivity, NPV with scenario bands. The chapter specialises [Chapter 1's](01-commissioning-ai-drafted-quantitative-analysis.md) commissioning pattern and [Chapter 2's](02-the-number-verification-discipline.md) verification discipline to each.
- **Market sizing (Pattern 1):** AI drafts the bottom-up tree and the top-down chain; the recurring failure is hallucinated denominators, vintage mismatches, and shared-assumption triangulation; verification adds the shared-input check.
- **Driver-tree P&L (Pattern 2):** AI drafts the tree structure; the recurring failure is invented operating ratios and missing drivers; verification reperforms against a known historical period.
- **Cost waterfall (Pattern 3):** AI drafts the intervention categories; the recurring failure is double-counting, benchmark drift, and phasing collapse; verification maps every bar back to a specific driver in the P&L tree.
- **Breakeven (Pattern 4):** AI drafts the formula and the chart; the recurring failure is confused contribution margin and static-under-dynamic-pricing; verification reperforms by hand at the breakeven point.
- **Pricing sensitivity (Pattern 5):** AI drafts the sensitivity table; the recurring failure is ungrounded elasticity and the unilateral-move assumption; verification backward-reperforms against a historical price move.
- **NPV with scenario bands (Pattern 6):** AI drafts the DCF; the recurring failures are terminal-value tyranny, discount-rate hand-wave, and scenarios-that-aren't-scenarios; verification runs the sensitivity-to-terminal-growth and composition-of-NPV checks.
- Across patterns, three invariants: structure before numbers; reperform via a different path; band not point.
- [Chapter 4](04-honest-uncertainty-bands-in-quantitative-exhibits.md) picks up the band-not-point invariant and operates it as the exhibit discipline: sensitivity ranges, scenario spreads, and confidence qualifiers that carry Likierman-style honest judgement through to the deck.
