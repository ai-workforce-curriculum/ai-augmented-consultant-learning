# Chapter 1 — Commissioning AI-Drafted Quantitative Analysis: The Four Shapes and What the Consultant Actually Specifies

> *The consultant specifies the question and the assumptions. The model drafts the code. The consultant verifies the logic and the numbers against source data. If any of those three steps collapses into the others, something is about to appear in a deck that should not.*

## Motivation

The analysis phase of a consulting engagement is the place in the lifecycle where AI leverage looks most like free money and is most likely to end up in a visible failure. "Please build me a market-sizing model for US specialty coffee, bottom-up, with regional splits" produces, in any current frontier chat tool, a fluent and plausible answer in under a minute. That answer is almost always wrong — usually in a small way, occasionally in a load-bearing way. The fluent output is the hazard. Dell'Acqua *et al.* found in the BCG field experiment that consultants using GPT-4 produced *more confident* results than peers without, including on tasks where the AI was systematically wrong; the delta in confidence tracked usage of the tool, not accuracy against ground truth.

This chapter sets the operating frame for the module. It defines what "commissioning" actually means when the artifact is a number rather than a paragraph; it names the four shapes of quantitative work the Level-30 consultant commissions on an engagement; and it fixes the division of labour between the consultant (specifies, verifies) and the model (drafts). The chapters that follow operate the specific disciplines — verification ([Chapter 2](02-the-number-verification-discipline.md)), the common analysis patterns ([Chapter 3](03-the-consulting-analysis-patterns.md)), uncertainty bands ([Chapter 4](04-honest-uncertainty-bands-in-quantitative-exhibits.md)), and build-vs-commission delegation ([Chapter 5](05-build-vs-commission-delegation.md)).

The classical quantitative-consulting canon — Rasiel on sizing, Cosentino on the back-of-envelope move, Koller-Goedhart-Wessels and Damodaran on NPV, Powell and Baker on modelling craft, Tufte and Knaflic on how a number lands in an exhibit — is the assumed baseline (see [`PREREQUISITES.md`](../../PREREQUISITES.md)). What this chapter adds is the AI-specific commissioning pattern: how to hand a well-scoped quant job to a model such that the model's output is usable to a consultant, not a liability.

## Core concepts

### What "commissioning" means when the artifact is a number

The commissioning move the consultant makes in a quant workstream is tighter than in a prose workstream. In research ([`mod-103`](../mod-103-ai-augmented-research-and-competitive-intelligence/)) the consultant can ask for a wide, exploratory read of a topic and then triangulate. In analysis, the model is building — SQL that joins tables, Python that transforms a dataframe, a spreadsheet that chains formulas — and a wrong join, a misread column, or a bad coercion yields a number that *looks* right but is not. The commissioning pattern therefore carries three non-negotiable specifications:

1. **The business question in one sentence.** Not "build a market-sizing model"; rather "estimate the 2025 US addressable market for direct-to-consumer specialty coffee subscription boxes, denominated in retail dollars, as the input to a go/no-go recommendation on launching a competing subscription in Q2 2026". The one-sentence frame is what every downstream choice is checked against. This is the same one-liner discipline as the engagement charter ([`mod-101/02`](../mod-101-role-ladder-and-engagement-contract/02-the-operating-contract-classical-canon-plus-ai-augmented-specifics.md)) and the research question ([`mod-103/05`](../mod-103-ai-augmented-research-and-competitive-intelligence/05-the-research-charter-and-the-research-log.md)) — pulled down to a single workstream.
2. **The named inputs and their sources.** A list of every quantity the model is allowed to use, each tagged with where it comes from and what its vintage is. If a number does not appear on the list, the model may not use it; if the model wants a number that is not there, it must *flag the gap*, not fill it. This is the specific guardrail against the "model invented a denominator" failure mode in [Chapter 2](02-the-number-verification-discipline.md).
3. **The expected output shape.** What artifact the model is producing — a SQL query against a named schema, a Python notebook with a named dataframe, a spreadsheet with a named driver tree — and what the deliverable looks like at the end: the code / formula, the intermediate numbers, the final figure, the uncertainty treatment, and the audit trail. Prompts that ask for "an analysis" end up as prose; prompts that ask for the code and the intermediate numbers end up as something a consultant can check.

Everything else — the consultant's acceptance tests, the verification loop, the exhibit treatment — rides on these three specs being tight. If the spec is vague, the model fills the gap with its priors, and the consultant has spent the engagement's leverage on producing plausible fiction.

### The four shapes of quantitative work on an engagement

Across sector and situation, the quant work on a strategy / operations / diligence engagement collapses to four recurring shapes. The AI commissioning pattern looks different for each — mostly in how tight the specification has to be and how heavy the verification lands.

#### Shape Q1 — Market sizing (bottom-up and top-down)

The classical sizing move: estimate a market in dollars (or units), both ways, and reconcile the gap. The AI uses are: widen the sub-segment breakdown (bottom-up) with candidate categories the consultant can prune; cross-check a top-down number against public references the model can find in its training; draft the spreadsheet arithmetic. The hazard: hallucinated denominators — the model confidently cites a "US population figure" or a "subscription-box penetration rate" that it has made up. Every number in the sizing stack must be sourced; the model may draft the structure, but may not source the figures without flagging them for verification.

#### Shape Q2 — Driver-tree P&L modelling

A P&L decomposed into its driver inputs — volume × price − unit cost × volume − fixed − tax — so that an intervention can be modelled by changing a single driver. AI uses: draft the tree structure from an operating description; propose candidate drivers the consultant has not yet attached; generate the spreadsheet / Python formulas. The hazard: the model will happily invent plausible operating ratios ("assume 65% gross margin", "assume 4% churn monthly") that have no grounding in the client's data. Every driver must be a variable with a named source; only the *structure* is model-drafted.

#### Shape Q3 — Cost-reduction waterfalls, breakeven, and pricing sensitivity

Comparative / what-if analysis on a P&L: cost waterfall from baseline to target, breakeven volume for a price change, sensitivity of profit to a pricing move, sensitivity of NPV to a cost assumption. AI uses: draft the waterfall structure and the sensitivity tables; produce one-way and two-way sensitivities in code; propose scenario definitions. The hazard: the model reuses the same load-bearing assumption across supposedly independent scenarios, silently; the consultant sees "three scenarios" and reads independence that is not there. Chapter 4 names this failure mode.

#### Shape Q4 — NPV and scenario-band valuation

Discounted cash-flow for an investment, with explicit scenarios and a band on the headline number. AI uses: draft the DCF structure (projection, terminal, discount); produce the scenario spread; compute the band. The hazard: the model will produce a point NPV to three decimals and treat it as the answer; the consultant's job is to make sure the *band* carries, not the point. The uncertainty-band discipline in Chapter 4 is what gates Shape Q4 exhibits.

These four shapes are the quant surface the module operates on. The common ancestry — every one of them is a decomposition of a client question into numbered drivers, each driver traced to a source, each output carried out with an uncertainty treatment — is the Level-30 consulting invariant; what varies is where the AI assists and where it is most likely to hallucinate.

### The four prompt shapes for quant commissioning

Across the four Q-shapes, the prompt mechanics collapse to four reusable patterns. Treat these as skeletons; adapt the context.

#### Shape P1 — The "draft the structure, name the inputs I need" prompt

Used to commission the model's structural work *before* any numbers are involved. The output is a structured outline — a sizing tree, a driver tree, a waterfall spec, a DCF structure — with every quantity named but *no values filled in*. The consultant then populates the structure with sourced inputs.

```
Role: senior consultant drafting the analytical structure for a quantitative
workstream on a management-consulting engagement.

Context:
- Engagement charter one-liner: {one line, from mod-101/02}
- Business question for THIS workstream: {one sentence, see Section 1 above}
- Issue-tree branch this workstream pressure-tests: {branch verbatim, from mod-102/01}
- The analysis shape: {Q1 sizing / Q2 driver-tree P&L / Q3 waterfall-breakeven-sensitivity / Q4 NPV-scenario-band}
- Available data sources (and nothing else may be used):
  - {source A: what it contains, vintage, access path}
  - {source B: ...}
  - {source C: ...}

Task:
Draft the analytical structure, not the numbers. Produce:
1. The decomposition tree (sizing tree / driver tree / waterfall / DCF),
   with every leaf named as a quantity and labelled with the unit it is in.
2. For each leaf, name which available source would supply its value,
   or flag it as "NO SOURCE — the consultant must find one before the model can use it".
3. A short justification per leaf: why it is in the tree, what branch of the issue tree it serves.

Negative constraints:
- Do not fill any quantities with values. Even "assume X%" is off-limits.
- Do not invent sources. If a leaf has no listed source, flag it as a gap.
- Do not add drivers that are not grounded in the business description.
- Do not pre-score the drivers or recommend an order of operations.

Output: structured outline per the above.
```

Shape P1 is the move that most reliably buys the consultant leverage without buying them risk. The structural work is where the model is best; the sourcing work is what the consultant does next; the arithmetic is Shape P2.

#### Shape P2 — The "write the code / formula against named inputs" prompt

Used once the inputs are sourced and populated — typically in a spreadsheet, a Python notebook, or a SQL script. The model's job is now purely mechanical: write the arithmetic. The consultant hands over the named inputs and the structure, and asks for the computation.

```
Role: senior consultant commissioning the arithmetic for a quantitative
workstream on a management-consulting engagement.

Context:
- The analytical structure: {paste the Shape P1 output, with sourced values
  filled in}
- The target language / environment: {spreadsheet / Python / SQL / Google
  Sheets with a named range}
- The computational conventions this engagement uses: {rounding, unit of
  denomination, vintage normalisation if any}

Task:
Write the code / formulas to compute every intermediate and final figure
in the structure above. For each output, show:
1. The formula / expression.
2. The source line reference for every input used (match the labels in
   the structure).
3. The intermediate value and the final value, computed from the inputs
   as given.

Negative constraints:
- Do not change any input value. If an input looks wrong to you, flag it
  as a note but leave the value as given.
- Do not add quantities not in the structure. If the computation requires
  a quantity that is not in the inputs, STOP and flag it.
- Do not round values to fewer significant figures than the inputs carry.
- If a unit conversion is needed, show the conversion explicitly as its
  own line (do not fold it into another formula).

Output: the code / formulas, with per-line source references and the
computed values.
```

Shape P2 is where in-chat execution (Code Interpreter, Advanced Data Analysis) earns its keep — the model can run the computation and return values the consultant can spot-check. The verification loop in Chapter 2 is what the consultant runs next; the model's self-reported output is not sufficient.

#### Shape P3 — The "critique the structure as a hostile reviewer" prompt

Used after a draft structure exists, before the arithmetic lands. The consultant deliberately prompts the model to attack its own draft — same move as [`mod-102/04`](../mod-102-hypothesis-driven-consulting-with-ai-copilots/04-the-model-as-sceptic-disconfirming-evidence-and-counter-hypothesis-prompting.md), specialised here for quant.

```
Role: hostile reviewer with 15 years' experience in management consulting
pressure-tests, reviewing a quantitative workstream before it reaches a
partner review.

Context:
- Engagement charter one-liner: {one line}
- Business question for this workstream: {one sentence}
- The draft analytical structure: {the Shape P1 output with sources}
- The draft arithmetic and figures: {the Shape P2 output}

Task:
Identify, in priority order, the ways this analysis could be wrong or
misleading. For each, say:
1. What is the specific failure (a misread input, a missing driver,
   a load-bearing assumption dressed up as an independent scenario,
   a unit error, a vintage mismatch, a denominator confusion).
2. Where in the structure / arithmetic it lives.
3. What verification move would catch it (point to a specific line and
   a specific check — not a generic "double-check").
4. The materiality: how much the final figure moves if the failure is real.

Prioritise failures that would survive a quick glance and surface only
under partner scrutiny.

Negative constraints:
- Do not invent facts about the client or the sources.
- Do not grade the structure overall ("looks good" / "needs work"); surface
  specific failures only.
- Do not propose additional analyses outside the current workstream.

Output: numbered list of failures per the format above.
```

Shape P3 is specifically useful at catching the *unit error* and the *vintage mismatch* — the two failure modes that produce exhibits that are "almost right" in a way that only a senior reviewer catches. The consultant runs Shape P3 before verification, so the verification loop knows where to focus.

#### Shape P4 — The "carry the uncertainty through" prompt

Used to commission the explicit uncertainty treatment on a quant workstream — sensitivity tables, scenario bands, confidence qualifiers — as a *separate output*, not folded into the main computation. Chapter 4 operates this in depth; the prompt shape is introduced here.

```
Role: senior consultant drafting the uncertainty treatment for a
quantitative workstream.

Context:
- The business question: {one sentence}
- The headline point figure and its computation (from Shape P2): {paste}
- The inputs that could reasonably vary, with the range the consultant
  has judgement on: {input A: low / central / high; input B: ...}
- The scenario frame (if named): {e.g. base / downside / upside; or
  "we have not pre-wired scenarios — propose candidates"}

Task:
Produce three outputs:
1. A one-way sensitivity table: for each named input, the final figure
   at the low, central, and high value of that input, holding all other
   inputs at central.
2. If scenarios are pre-wired: compute the final figure under each named
   scenario. If not: propose 2-4 scenarios defined by a coherent story
   (not just "turn every knob up"), name the story, and compute under each.
3. A confidence qualifier: which inputs the band is most sensitive to,
   and which inputs the consultant has lowest confidence in — the
   intersection is where the exhibit should carry a qualifier.

Negative constraints:
- Do not treat the central figure as the answer. The band is the answer;
  the central is one point inside it.
- When computing scenarios, do not reuse the central value for a knob
  that is defined by the scenario story. If downside says "weak demand",
  the volume input moves, not stays central.
- Do not invent inputs or ranges outside those listed.

Output: the three outputs per the above, with code / formula references.
```

Shape P4 is the explicit commissioning of the uncertainty treatment. The default failure mode without it is a model that returns a single-point answer; the exhibit then carries that point as "the number", and the band disappears. Chapter 4 names this pattern and the recovery.

### The division of labour: who specifies, who drafts, who verifies

The three roles on a quant workstream commissioned to AI are:

- **Consultant (Level 30):** specifies the business question and the sources; populates the inputs; runs the verification loop; rewrites the exhibit; signs off on uncertainty treatment.
- **Model:** drafts the structure (Shape P1), writes the arithmetic (Shape P2), critiques its own draft (Shape P3), proposes the uncertainty treatment (Shape P4). It never sources values itself; it never decides what makes it to the deck.
- **Analyst (Level 20, when on the team):** operates the model-driven work at the IC level — writes the actual notebook, maintains the data-ingest pipeline, holds the reproducibility artifacts, catches the unit errors. Chapter 5 operates this delegation.

The invariant: the consultant's name is on the exhibit. That signature attests that the numbers are sourced, the arithmetic is correct, the band is honest, and the recommendation is defensible under partner pressure. No amount of AI leverage changes this — if anything, AI leverage raises the bar, because the volume of plausible-looking output the consultant could sign off on without checking is now higher than it has ever been. Likierman's point ([`mod-109`](../mod-109-honest-uncertainty-and-anti-hallucination/)) — that judgement is observable in how you present what you know *and what you do not know* — is the ethical core of this module.

### What the AI-drafted pass is specifically good at (and what it is not)

Three patterns show up reliably when teams compare an AI-drafted quant workstream to a human-only version:

- **Structure and decomposition.** Given a business description and an analysis shape, the model reliably produces a more complete decomposition tree than a junior consultant working from a blank page. The driver that the human would have omitted — the adjacent channel, the regional effect, the one-off tax — is routinely surfaced. This is the Shape P1 win.
- **Arithmetic once inputs are sourced.** Spreadsheet formulas, SQL joins, Python transforms over named inputs are the model's native register. Errors here are rare *provided inputs are explicit*. This is the Shape P2 win.
- **Critique against a specified frame.** The model, when asked to be a hostile reviewer, reliably surfaces unit errors, vintage mismatches, and non-independent scenarios. The humility about its own prior work is useful; the consultant should use it. This is the Shape P3 win.

What the AI-drafted pass is *not* good at: sourcing load-bearing numbers. The model's confidence about a figure it has produced from priors is essentially uncorrelated with the figure's accuracy. Dell'Acqua *et al.* found that users systematically over-weighted model-provided quantitative claims. Every number that enters the deck needs the verification loop in [Chapter 2](02-the-number-verification-discipline.md); model-sourced numbers do not get a free pass.

## Example: commissioning a sizing workstream for a specialty-coffee subscription launch

Return to the engagement thread used in this module's downstream chapters. The client is a mid-market direct-to-consumer brand considering a specialty-coffee subscription launch in the US. The CEO's question for this workstream: *"what is the addressable 2025 US market for specialty-coffee subscription boxes, and what fraction is realistically within reach for a new entrant in the first 24 months?"* The engagement charter one-liner is *"evaluate whether to launch a specialty-coffee subscription in Q2 2026 and, if so, at what scope"*.

**Shape P1 — structure.** The consultant runs the prompt against Claude with the business question, the issue-tree branch, and the available sources (a market-research report the client has licensed; publicly available US census household data; one competitor's SEC-filed 10-K; an interview transcript from the client's head of marketing). The model returns a bottom-up sizing tree with nine named leaves — number of US coffee-consuming households, specialty-share of coffee purchases, subscription-penetration of specialty coffee, average subscription box price, boxes per subscriber per month, retention — and labels each with which of the four sources supplies it. Two leaves are flagged `NO SOURCE`: subscription-penetration of specialty coffee at the household level, and expected retention of a new-entrant subscription. The consultant sources those separately (one from a Mintel report via the client's librarian; the other left as a range to be modelled, not a point).

**Shape P2 — arithmetic.** With all nine leaves sourced, the consultant runs Shape P2 in a spreadsheet model (because the output will live in a spreadsheet the client's team can poke at). The model writes the formula chain, computes the intermediate values, and returns the final figure: a central estimate of $X billion for the 2025 US addressable market. The model also produces a top-down check against the ground-truth competitor 10-K revenue and the one specialty-coffee association survey the client has licensed; the two triangulate within 18%.

**Shape P3 — hostile review.** The consultant runs Shape P3 against the draft structure and the draft arithmetic. The model surfaces three potential failures, in priority order: (a) the Mintel subscription-penetration figure is 2022 vintage and may have moved; (b) the competitor 10-K revenue includes international and may need a US-only reconciliation; (c) the top-down and bottom-up estimates both lean on the same US specialty-coffee household figure, so the "two methods agree" claim is weaker than it looks. The consultant notes each as a verification task for Chapter 2.

**Shape P4 — uncertainty.** The consultant runs Shape P4 with central / low / high ranges for the two most sensitive inputs (subscription penetration and retention). The model returns a one-way sensitivity table, a three-scenario band (reflecting different stories about where the market is heading, not just mechanical knob-turns), and a confidence qualifier naming retention as the input the band is most sensitive to and the consultant has lowest confidence in. This becomes the input to the Chapter 4 exhibit treatment.

**What the consultant does not do.** Paste the raw Shape P1 output into the client model. Trust any number the model produced from priors. Let the central estimate stand as "the number" without the band. Run Shape P4 before Shape P3 (the hostile-review pass tightens the inputs the uncertainty treatment operates on). Each of those shortcuts is how an AI-leveraged workstream stops being leverage and starts being a liability.

## Summary

- The analysis phase is the place where AI leverage looks most like free money and is most likely to produce visible failure. Dell'Acqua *et al.* showed that AI-using consultants were *more* confident on tasks where the model was wrong; the fluent output is the hazard.
- Commissioning a quant workstream to AI requires three non-negotiable specs: the business question in one sentence; the named inputs and their sources (nothing else may be used); the expected output shape with code, intermediate numbers, final figure, uncertainty treatment, and audit trail.
- The quant surface across sectors collapses to four shapes: Q1 market sizing (bottom-up and top-down), Q2 driver-tree P&L, Q3 cost-reduction waterfalls / breakeven / pricing sensitivity, Q4 NPV with scenario bands.
- Four reusable prompt shapes map onto these: P1 "draft the structure, name the inputs I need"; P2 "write the code against named inputs"; P3 "critique as a hostile reviewer"; P4 "carry the uncertainty through". The order matters: P1 → populate → P2 → P3 → P4.
- The division of labour is firm: the consultant specifies and verifies; the model drafts; the analyst (when present) operates the IC-level mechanics. The model never sources values and never decides what reaches the deck.
- The AI-drafted pass is reliably good at structural decomposition, arithmetic over named inputs, and self-critique against a specified frame. It is reliably bad at sourcing load-bearing numbers — every number gets the Chapter 2 verification loop regardless of where it came from.
- [Chapter 2](02-the-number-verification-discipline.md) picks up the specific verification discipline — the reproducible path from an exhibit number back to a raw data source — that gates everything in this module.
