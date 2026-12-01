# mod-105 — AI-Augmented Quantitative Analysis, Modelling, and Market Sizing

**Estimated effort:** 18 hours.

## What this module does

Teaches the AI-augmented form of the quantitative-analysis phase of a consulting engagement: **commission AI-drafted SQL, Python, and spreadsheet models for sizing, driver-tree P&Ls, cost waterfalls, breakeven, pricing sensitivity, and NPV; verify every number against a raw data source via a reproducible analytical path before it enters a client-facing exhibit; carry honest uncertainty bands — sensitivity ranges, scenario spreads, confidence qualifiers — through to the deck rather than collapsing them to a single false-precision point; defer the IC-level analyst craft (notebook agents, Pandas / dbt / SQL depth, reproducibility pipelines) down to `ai-augmented-analyst` (level 20); when the engagement needs a shipped artifact — a prototype, dashboard, or internal tool — scope the build sideways to `ai-assisted-software-engineer` (level 20) and `applied-ai-engineer` (level 30) peers rather than building IC-level yourself**.

The classical management-consulting quantitative canon — Minto's governing thought and pyramid support, Rasiel on sizing and driver trees, Koller-Goedhart-Wessels on valuation, Damodaran on NPV and scenario analysis, Likierman on judgement under uncertainty, Tufte and Knaflic on exhibit craft — is the assumed baseline (see [`PREREQUISITES.md`](../../PREREQUISITES.md)). What this module adds is the specific operating discipline for the current AI stack — ChatGPT / Claude / Gemini for SQL and Python drafting, Code Interpreter / Advanced Data Analysis for in-chat execution, Cursor and Claude Code for analyst-grade notebook work, spreadsheet-native copilots (Copilot in Excel, Gemini in Sheets) — and the specific failure modes of that stack: plausible-looking but silently wrong SQL, hallucinated denominators in market sizing, off-by-one in unit-of-analysis joins, scenarios that reuse a load-bearing assumption across supposedly independent cases, rounded-to-false-precision outputs that erase genuine uncertainty.

The module runs the analysis-phase slice of the engagement lifecycle framed in [`mod-101/03`](../mod-101-role-ladder-and-engagement-contract/03-the-engagement-lifecycle-under-ai-leverage.md). Upstream, it consumes the issue-tree and driver-tree work from [`mod-102/01`](../mod-102-hypothesis-driven-consulting-with-ai-copilots/01-issue-trees-and-driver-trees-with-ai-generated-candidate-branches.md) as the source of what the model is for, and the research-charter artifacts from [`mod-103`](../mod-103-ai-augmented-research-and-competitive-intelligence/) as the source of its inputs; the interview-surfaced quant hints from [`mod-104`](../mod-104-ai-augmented-interviews-and-qualitative-synthesis/) land here as hypotheses to size. Downstream, the number-verification working papers feed the exhibit footnotes in [`mod-106`](../mod-106-ai-augmented-deliverable-craft/), and the uncertainty-band discipline here is the specific quantitative instantiation of the engagement-team sign-off chain in [`mod-109`](../mod-109-honest-uncertainty-and-anti-hallucination/).

## Learning objectives

- Commission AI-generated SQL, Python, and spreadsheet models for market sizing, financial modelling, sensitivity analysis, and cost-benefit framing — the consultant specifies the question, the model drafts the code, the consultant verifies logic and numbers against source data.
- Operate the number-verification discipline: every number in a client-facing exhibit traces back to a raw data source via a reproducible analytical path; AI-produced numbers without this traceability do NOT enter the deck.
- Carry honest uncertainty bands through to exhibits — sensitivity ranges, scenario spreads, confidence qualifiers — grounded in Likierman's judgement-under-uncertainty framing, not false precision.
- Specialise for the common consulting analysis patterns — bottom-up / top-down market sizing, driver-tree P&L modelling, cost-reduction waterfalls, breakeven analyses, pricing sensitivity, NPV with scenario bands.
- When the engagement requires a shipped artifact (prototype, dashboard, internal tool), scope the build to `ai-assisted-software-engineer` (level 20) and `applied-ai-engineer` (level 30) peers; the consultant commissions and reviews, does not build IC-level.
- Defer IC-level analyst craft (notebook agents, Pandas / dbt / SQL depth, reproducibility pipelines) down to `ai-augmented-analyst` (level 20).

## Chapters

1. [Chapter 1 — Commissioning AI-drafted quantitative analysis: the four shapes and what the consultant actually specifies](01-commissioning-ai-drafted-quantitative-analysis.md)
2. [Chapter 2 — The number-verification discipline: every number back to a raw source via a reproducible path](02-the-number-verification-discipline.md)
3. [Chapter 3 — The consulting analysis patterns, specialised for AI assistance](03-the-consulting-analysis-patterns.md)
4. [Chapter 4 — Honest uncertainty bands in quantitative exhibits](04-honest-uncertainty-bands-in-quantitative-exhibits.md)
5. [Chapter 5 — Build-vs-commission: when to delegate the model to an analyst, software engineer, or AI engineer peer](05-build-vs-commission-delegation.md)

## Exercises

1. [Exercise 01 — AI-drafted market sizing with verified numbers](exercises/exercise-01-ai-drafted-market-sizing-with-verified-numbers.md) (3 h) — size a market both bottom-up and top-down with AI assistance; build the number-verification working paper so every figure traces to a primary source.
2. [Exercise 02 — Driver-tree P&L with AI assist](exercises/exercise-02-driver-tree-p-and-l-with-ai-assist.md) (3 h) — commission a driver-tree P&L in a spreadsheet; verify arithmetic and unit consistency; produce the exhibit view with named drivers.
3. [Exercise 03 — Cost-reduction waterfall and sensitivity](exercises/exercise-03-cost-reduction-waterfall-and-sensitivity.md) (3 h) — commission a cost-reduction waterfall from a baseline P&L; run one-way and two-way sensitivities; name which assumptions move the answer.
4. [Exercise 04 — Scenario-band and uncertainty exhibit](exercises/exercise-04-scenario-band-and-uncertainty-exhibit.md) (3 h) — carry a point estimate out to a three-scenario band on NPV; design the exhibit so the band — not the point — is the headline.

Labs and quizzes are authored in subsequent cycles.

## Resources

Primary sources — Minto / Rasiel / Cosentino / Likierman as the consulting canon; Koller-Goedhart-Wessels and Damodaran for valuation and NPV; Tufte and Knaflic for exhibit craft; Dell'Acqua *et al.* for the jagged-frontier evidence; provider documentation (Anthropic, OpenAI, Google) for the current AI-coding and code-execution surfaces; the OWASP LLM Top 10 and NIST AI RMF for the verification posture — are catalogued in [`resources.md`](resources.md).

## Where this fits in the track

Mod-105 is the quant-analysis-phase depth read. It specialises the analysis slice of the Chapter 3 lifecycle in [`mod-101`](../mod-101-role-ladder-and-engagement-contract/) for the quantitative shape, where the deliverable is a number (or a range of numbers) with a traceable path back to source.

- The **issue-tree / driver-tree** work from [`mod-102/01`](../mod-102-hypothesis-driven-consulting-with-ai-copilots/01-issue-trees-and-driver-trees-with-ai-generated-candidate-branches.md) is what the model is for — every quant workstream pressure-tests a specific branch — and [`mod-102/03`](../mod-102-hypothesis-driven-consulting-with-ai-copilots/03-hypothesis-pre-wiring-with-expected-signal-lists.md) hypothesis pre-wiring is how the scenario ranges are framed before the model runs.
- The **verification loop** from [`mod-103/02`](../mod-103-ai-augmented-research-and-competitive-intelligence/02-source-triangulation-and-the-verification-loop.md) and the **confabulation risk register** from [`mod-103/03`](../mod-103-ai-augmented-research-and-competitive-intelligence/03-the-ai-confabulation-risk-register.md) specialise here to numbers — the category at the top of that register is *recent numbers*, and the depth of the verification budget set there is what Chapter 2 operates against.
- The **interview-surfaced quant hints** from [`mod-104`](../mod-104-ai-augmented-interviews-and-qualitative-synthesis/) — "we think our cost per order is around $12" — are hypotheses to size, not figures to quote.
- The **exhibit footnotes** that Chapter 2 writes are what [`mod-106`](../mod-106-ai-augmented-deliverable-craft/) consumes; the "every number has a source line" invariant is reconciled in the hostile-reviewer pre-flight there.
- The **vendor and data-handling posture** that gates which AI tool a model can be drafted in — can the client's revenue data leave their cloud? — is the depth read in [`mod-108`](../mod-108-client-side-ai-policy-and-vendor-selection/).
- The **sign-off chain** on the verified numbers and the uncertainty bands is operated in [`mod-109`](../mod-109-honest-uncertainty-and-anti-hallucination/); the demo-discipline move there specialises for quant exhibits in Chapter 4.
- The **analyst-vs-consultant delegation** in Chapter 5 is the quant-shape instantiation of the role-ladder discipline from [`mod-101/01`](../mod-101-role-ladder-and-engagement-contract/01-level-30-scope-and-the-ladder-around-you.md); the economics of that delegation are the depth read in [`mod-110`](../mod-110-engagement-economics-and-ai-leverage/).

## Structure

- `01-…md` … `05-…md`: lecture chapters.
- `exercises/`: per-exercise prompts.
- `labs/`: long-form hands-on labs (authored subsequently).
- `quizzes/`: knowledge checks (authored subsequently).
- `resources.md`: external references.
