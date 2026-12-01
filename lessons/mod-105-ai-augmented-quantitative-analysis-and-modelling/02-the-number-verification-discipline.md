# Chapter 2 — The Number-Verification Discipline: Every Number Back to a Raw Source via a Reproducible Path

> *A number on a client slide is a promise. The promise is not "this is approximately right"; the promise is "a partner can ask me where this came from and I can walk them back to the raw source in under a minute". AI makes it faster to produce numbers. It does not change what we promise when we put them on a slide.*

## Motivation

The single discipline that separates Level-30 consulting quant work from everything below it is the *verification chain* — the reproducible path from an exhibit number back to a raw data source. Every figure in a client deck has a workpaper line; that line has a computation; that computation has inputs; those inputs have sources; those sources have vintages and access paths. A partner, during a review, can pick any number on any slide and ask "where does that come from?", and the consultant can walk it back to source in under a minute. No AI tool changes this. What AI tools change is the *volume* of plausible-looking numbers the consultant could sign off on without checking — which means the discipline matters more, not less.

This chapter operates the verification chain under AI assistance. It names the specific failure modes of AI-drafted quant work ([Chapter 1](01-commissioning-ai-drafted-quantitative-analysis.md), Shapes P1–P4), fixes the five-step verification loop, and defines the workpaper shape that holds the chain together. The failure-mode taxonomy specialises [`mod-103/03`](../mod-103-ai-augmented-research-and-competitive-intelligence/03-the-ai-confabulation-risk-register.md) for numbers; the verification loop specialises [`mod-103/02`](../mod-103-ai-augmented-research-and-competitive-intelligence/02-source-triangulation-and-the-verification-loop.md) for the arithmetic step.

The classical audit canon — PCAOB AS 1105 on audit evidence, the IIA on reperformance, the FASB framework on verifiability — is the ancestry. The specific operating discipline is management-consulting, not public-accounting: the consultant does not express an opinion with the formality of an audit, but the walk-back invariant is the same.

## Core concepts

### The verification invariant

The invariant the module operates to:

> **Every number in a client-facing exhibit traces back to a raw data source via a reproducible analytical path. AI-produced numbers without this traceability do NOT enter the deck.**

This is not advice. It is the gate between the analysis workpaper and the deliverable. Three clauses to read carefully:

- **"Raw data source"** — not a secondary citation, not a chart from a market-research PDF that itself cites someone else. The first-party source: the client's revenue export, the government statistics agency's release, the regulator's filing, the vendor's published pricing. Where a market-research report is the practical source (the client has licensed it; the raw survey data is not available), the citation is to the report *with page / table / vintage*, and the limitation is carried in the exhibit footnote.
- **"Reproducible analytical path"** — a second consultant on the engagement, given only the workpaper, can rerun the arithmetic and get the same number. Not "within a few percent"; the same number, modulo rounding conventions documented in the workpaper. If the path uses a one-off hand-edit ("I looked at the raw file and judged the outliers"), the hand-edit is logged with the rule the consultant used.
- **"AI-produced numbers without this traceability do NOT enter the deck"** — a number the model has generated but the consultant has not sourced to a raw input is not a number. It is a model hallucination with a spreadsheet wrapper. The default disposition is `REMOVE` or `REPLACE WITH A SOURCED FIGURE`. It is not "double-check and keep".

### The AI-specific quant-failure taxonomy

Specialised from [`mod-103/03`](../mod-103-ai-augmented-research-and-competitive-intelligence/03-the-ai-confabulation-risk-register.md), the failure modes that recur on AI-drafted quant workstreams are:

| Failure mode | What it looks like | Why AI produces it | Catch move |
|---|---|---|---|
| **Hallucinated denominator** | Model cites "US population: 341 million" or "specialty-coffee penetration: 36%" that neither the sources nor a public primary reference actually says | The model's priors fill the gap when the Shape P1 input list has holes | Every leaf has a named source in the workpaper; ungrounded leaves are flagged `NO SOURCE` and sourced before use |
| **Silent unit error** | USD where the source is in local currency; monthly where annual was needed; thousands where millions was the unit on the input | Model-drafted arithmetic that conflates two columns with the same name but different units; or implicit coercion in a Pandas / spreadsheet operation | Unit column on every row of the workpaper; explicit unit-conversion line (not folded into another formula); cross-check against order-of-magnitude expectations |
| **Vintage mismatch** | A 2019 figure multiplied by a 2024 figure; a pre-COVID baseline carried into a post-COVID projection without re-basing | Model-drafted pass does not separate inputs by vintage; mixed-vintage inputs look identical in the structure | Vintage column on every row of the workpaper; vintage-normalisation step if required; explicit note in the exhibit footnote when vintages differ |
| **Off-by-one unit-of-analysis join** | Cost-per-customer where the denominator is accounts, not users; revenue-per-store where some stores are seasonal; margin-per-SKU where SKU is at the pack-unit level in one table and the carton level in the other | Model-drafted SQL joins or spreadsheet lookups on keys that look identical but are at different grains | Unit-of-analysis column on the workpaper for every quantity; a reconciliation query (row count by key) before any join |
| **Non-independent scenarios** | Three "scenarios" that look like independent cases but share a load-bearing assumption; the band compresses because the real variation was never modelled | Model produces mechanical sensitivity (central ± 10%) and labels it as scenarios; or reuses the central value for a knob the scenario story would move | Scenario definition names the *story* (demand weakens, cost rises, competitor enters); the knobs the story moves are explicit; no knob stays central if the story moves it |
| **Transcription-error drift** | Figures in the slide differ from the workpaper by a digit or a decimal; the model re-typed the number into a prose paragraph with a slip | Model's "write this up" pass retypes figures in prose without preserving exact values from the computation | Every exhibit number is a cell reference, never a retyped literal; prose-with-numbers uses linked / named-range references |
| **False-precision rounding** | A central estimate shown to three decimals when the source is accurate to ±20% at best | Model's default output format carries spurious precision; the consultant pastes it unchanged | Significant-figure convention documented in the workpaper; headline figure rounded to the consultant's defended precision; the band is the answer, not the central point |

The taxonomy is not exhaustive. It is the seven failure modes that *recur* often enough to be worth building verification steps against. The per-engagement risk register ([`mod-103/03`](../mod-103-ai-augmented-research-and-competitive-intelligence/03-the-ai-confabulation-risk-register.md)) adds any failure modes specific to the sector, the tooling, or the engagement.

### The five-step verification loop

Operated against every number that will appear on a client slide. The loop is short because the discipline is dense, not because the work is small.

1. **Identify the number.** State what the number is, where it will appear (which slide, which exhibit, which prose line), and what work-paper line computes it. If the number has no workpaper line, STOP — the number is not yet real.
2. **Trace to raw inputs.** Walk every input in the computation back to its source: the dataset file, the report page, the regulator filing, the interview log. For each input, confirm: the source exists; the quantity on the source matches the value the workpaper carries (within documented rounding); the vintage is what the workpaper says; the unit is what the workpaper says.
3. **Reperform the arithmetic.** Independently of the AI tool that produced the computation, rerun the arithmetic. For spreadsheet work, either rebuild in a fresh tab or pull the formulas into Python / SQL and compare. For SQL / Python, hand-compute at least one row from the output and reconcile to the aggregate. The reperform must use a path that is *not* the same path the AI drafted — otherwise a shared hallucination survives.
4. **Cross-check against a second method.** Where possible, produce a second, independent estimate of the same quantity via a different method. For a market size, bottom-up vs. top-down; for an operating metric, client-reported vs. externally derived; for a competitor metric, filing-based vs. estimate-based. The two methods agree within a defensible tolerance, or the divergence is explained in the workpaper.
5. **Record the chain.** Write the workpaper line so that a second consultant can reproduce the number from the inputs. Include: source references (down to page/table/row), unit, vintage, formula or computation, rounding rule, and any judgement call applied. The record is the deliverable from this loop; the number by itself is not.

The loop runs *after* Shape P3 (hostile review) and *before* Shape P4 (uncertainty treatment). The hostile review identifies the most likely failure locations; verification runs those first, then the rest.

### The workpaper shape

A single spreadsheet / notebook / document per workstream, with a consistent column schema so a second consultant can navigate it cold. The stable shape across engagements:

| Column | Purpose |
|---|---|
| `id` | Workpaper line number; referenced from exhibit footnotes |
| `label` | What the quantity is, in the language of the business question |
| `value` | The numerical value |
| `unit` | USD, units, %, days, boxes/month — whatever carries the magnitude |
| `vintage` | The point in time the value refers to; separate from the date the source was accessed |
| `source` | First-party reference: filename and tab / table / row; report title, page, table; interview transcript ID and timestamp |
| `source_class` | Primary / secondary / client-provided / model-estimate — the taxonomy of trust |
| `computation` | Formula or expression; blank for leaf inputs |
| `depends_on` | Workpaper line IDs this value is computed from |
| `verified_by` | Consultant name and date; co-sign if partner / engagement manager has reviewed |
| `verification_notes` | What the verifier did to check: the cross-method, the recomputation, the source reconciliation |
| `uncertainty_treatment` | Point / range with low–central–high / scenario table; link to Shape P4 output |
| `exhibit_ref` | Which slide / memo paragraph this line appears in |

For a 20-number exhibit, the workpaper has 20 lines plus every intermediate computation — often 60–80 rows. The volume is the point: anything that appears on a slide is traceable to a row in this file, and the file is in the engagement workpaper folder, not in a chat thread.

### Where AI helps the verification loop (and where it does not)

AI is useful *inside* the verification loop at three specific points:

- **Step 2, source matching.** Given a workpaper line and the raw source document, a model can be asked "does this quantity appear on this page?" — a grounded, low-stakes read-back that the consultant verifies by eye. This is Shape B from [`mod-103/01`](../mod-103-ai-augmented-research-and-competitive-intelligence/01-commissioning-the-ai-research-assistant-stack.md), specialised to numeric lookup.
- **Step 3, reperforming via a different path.** The model can be asked to rewrite the spreadsheet computation as a Python / SQL expression (or vice versa) *using the same sourced inputs*. If the two paths agree, that is one axis of confirmation. They must use the same inputs; swapping the implementation does not re-verify the sourcing.
- **Step 4, cross-method candidates.** The model is useful at proposing a different method to estimate the same quantity. "I have a bottom-up market size; what are three top-down approaches that would yield the same figure, and what sources would they require?" The model's proposals are candidate approaches; the consultant judges which are viable.

AI is *not* useful at the verification step itself. Asking the model "did you verify this number against the source?" produces fluent reassurance that is systematically uncorrelated with actual verification. Ji *et al.* and Lin *et al.* on hallucination / fluency-vs-truthfulness are the relevant priors; Dell'Acqua *et al.* is the engagement-level evidence. The verification work is the consultant's.

### The partner walk-back test

The operating test for the verification chain:

> **Pick any number on any slide at random. Walk it back to raw inputs in under one minute, in front of a sceptical partner. If you cannot, the number does not ship.**

The test is cultural, not technical. The chain exists so that a partner review — and, in due course, a client challenge — can be answered in real time rather than deferred to "let me get back to you on that". The model-leveraged workstream shipping without the chain means the first partner question in the review is the last question the consultant answers in that review; everything else is theatre until the chain exists.

Three operational consequences:

- **Exhibit footnotes carry source lines.** Every figure in an exhibit has a footnote that names the workpaper line and the first-party source. This is the specific exhibit discipline carried into [`mod-106`](../mod-106-ai-augmented-deliverable-craft/).
- **The workpaper is in the engagement folder, not the chat window.** Chat threads disappear; workpapers persist. The AI-drafted computation is copied out of the chat into the workpaper before it is treated as real; the chat transcript is retained separately as provenance.
- **The consultant signs the workpaper.** `verified_by` is a real name and date. A second consultant or the engagement manager co-signs at review time. The signature is what the client is buying.

### Working with an analyst on the engagement

When the engagement team includes an AI-augmented analyst (level 20), the verification chain is a shared artifact:

- The analyst builds and maintains the workpaper — writes the model, pulls the sources, fills the columns. The analyst's AI co-pilot work happens here; the toolchain is the depth read in the `ai-augmented-analyst` track.
- The consultant reviews and verifies: walks the workpaper, picks lines to re-run, cross-checks the one or two most load-bearing figures independently, signs the `verified_by` column.
- The partner spot-audits: picks three numbers on the draft deck, walks them back through the workpaper to raw inputs, checks the chain. If the chain holds, the deliverable moves; if not, the chain is tightened before the deliverable moves.

When the team does not include an analyst, the consultant does all three roles. The shape of the chain does not change; the clock does. Chapter 5 operates the delegation call.

## Example: verifying the specialty-coffee sizing number

Return to the sizing workstream from [Chapter 1](01-commissioning-ai-drafted-quantitative-analysis.md). The central bottom-up estimate is $X billion for the 2025 US addressable specialty-coffee subscription market. The hostile-review pass (Shape P3) flagged three potential failures.

**Step 1 — identify.** The number will appear on slide 7 of the executive deck, in the exhibit "US addressable specialty-coffee subscription market, 2025 — bottom-up and top-down". It is workpaper line `W-07-01`. It is computed as a chain of seven leaf inputs multiplied through the sizing tree in `W-07-01` → `W-07-07`.

**Step 2 — trace to raw inputs.** The consultant walks each of the seven leaves. Six reconcile cleanly — the US coffee-consuming-households figure to the Census Bureau's 2024 American Community Survey release, table B-xx; the average subscription-box price to a sample of ten actual competitor websites screenshotted into the workpaper folder with date-of-capture; and so on. The seventh leaf — subscription penetration of specialty coffee — is sourced to a Mintel 2022 report that the client has licensed. The consultant confirms the figure on the Mintel page is the same figure in the workpaper, but notes the 2022 vintage and adds a note in `vintage_notes`.

**Step 3 — reperform.** The model drafted the sizing in a spreadsheet. The consultant copies the sourced inputs into a short Python notebook and recomputes the chain by hand. The two agree to the penny; the arithmetic is not the problem.

**Step 4 — cross-check.** The top-down estimate is $Y billion, derived from the one competitor 10-K revenue divided by an estimated market share from a specialty-coffee association survey. Bottom-up and top-down agree within 18%. But the hostile-review pass flagged that both estimates lean on the same underlying US specialty-coffee household figure; the triangulation is weaker than it looks. The consultant notes the limitation in the workpaper and tones down the "the two methods agree" claim in the exhibit footnote to "the two methods triangulate on the same underlying population; see workpaper W-07-11 for the shared assumption".

**Step 5 — record.** The workpaper carries every line with full columns populated. The exhibit footnote on slide 7 reads: *"Bottom-up sizing per W-07-01 — W-07-07; top-down per W-07-08 — W-07-10; shared assumption on US specialty-coffee household base per W-07-11; subscription-penetration input vintage 2022 (Mintel); verified 2026-11-28 by [consultant], co-signed by [engagement manager]"*.

**What the consultant does not do.** Ship the number without the workpaper line. Carry the "two methods agree" claim unqualified. Round the central estimate past where the inputs can defend the precision. Let the chat thread where the model drafted the computation stand as the audit trail. Hand the whole thing to the analyst to verify without the consultant's own spot-check. Each of these is how the chain breaks; one is enough.

## Summary

- The verification invariant: every number in a client-facing exhibit traces back to a raw data source via a reproducible analytical path. AI-produced numbers without this traceability do NOT enter the deck.
- The AI-specific quant failure taxonomy covers seven recurring modes: hallucinated denominator, silent unit error, vintage mismatch, off-by-one unit-of-analysis join, non-independent scenarios, transcription-error drift, false-precision rounding. Each has a specific catch move built into the workpaper schema.
- The five-step verification loop is identify → trace to raw inputs → reperform → cross-check against a second method → record. It runs after Shape P3 hostile-review and before Shape P4 uncertainty treatment.
- The workpaper is a single spreadsheet / notebook / document per workstream with a stable column schema: id, label, value, unit, vintage, source, source class, computation, depends-on, verified-by, verification notes, uncertainty treatment, exhibit reference. It lives in the engagement folder, not in a chat thread.
- AI is useful *inside* the verification loop at three points: source matching (grounded read-back), reperforming via a different implementation path, and proposing candidate cross-check methods. It is not useful at the verification step itself — self-reported "I verified this" is systematically uncorrelated with accuracy.
- The partner walk-back test: pick any number on any slide at random; walk it back to raw inputs in under a minute in front of a sceptical partner. If you cannot, the number does not ship. The chain is the gate between the workpaper and the deliverable.
- When an analyst is on the team, the analyst owns the workpaper mechanics; the consultant verifies and signs; the partner spot-audits. Delegation is operated in [Chapter 5](05-build-vs-commission-delegation.md).
- [Chapter 3](03-the-consulting-analysis-patterns.md) picks up the specific consulting-analysis patterns — sizing, driver-tree P&L, waterfall, breakeven, pricing sensitivity, NPV — and shows where the verification chain lands on each.
