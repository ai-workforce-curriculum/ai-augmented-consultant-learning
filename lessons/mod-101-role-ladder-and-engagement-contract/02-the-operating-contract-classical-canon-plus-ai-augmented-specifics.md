# Chapter 2 — The Operating Contract: Classical Canon Plus AI-Augmented Specifics

> *You already know how to run an engagement. This track teaches you what AI changes about it — nothing more, nothing less.*

## Motivation

The rest of this track assumes you already think about consulting work the way Minto, Rasiel, Cosentino, and Likierman describe it: hypotheses first, structure before writing, MECE before analysis, judgement over confidence. Every chapter that follows — hypothesis co-pilots, AI-augmented research, interview synthesis, quantitative commissioning, deliverable craft, workshop design, policy translation, honest-uncertainty discipline, engagement economics, change framing — is a classical move with an AI-augmentation layer bolted on. If the underlying canon is fuzzy, the AI-augmentation layer on top will feel arbitrary.

This chapter does three things. First, it names the four texts you are expected to have read (or be reading in parallel) and the half-dozen ideas from them this track leans on directly. Second, it names the AI-augmented specifics that stack on top — the co-pilot embedding, the jagged-frontier evidence, engagement economics under AI leverage, and honest-disclosure norms with the client. Third, it tells you what we do **not** re-teach, so you know where to go if any of it is new.

## Core concepts: the four texts and what they give you

### Minto — *The Pyramid Principle*

Barbara Minto's book is the foundational text on exec-ready written reasoning. Four ideas this track leans on by name:

- **The pyramid structure.** One governing thought at the top; three to seven supporting arguments beneath; evidence and detail beneath each. Every AI-drafted deck, memo, or exhibit in `mod-106` is reviewed against the pyramid; AI co-pilots propose candidate groupings and the consultant decides which pyramid the engagement actually stands on.
- **SCQA.** Situation → Complication → Question → Answer. The one-paragraph opener for every memo and the one-slide opener for every deck. AI co-pilots can draft three SCQAs; the consultant picks the honest one and rewrites it.
- **MECE.** Mutually Exclusive, Collectively Exhaustive. Issue trees, driver trees, option-sets, risk-registers — all must be MECE. `mod-102` walks through using AI co-pilots to find the structure gap (the overlapping branch, the missing option) rather than to generate structure the consultant then accepts.
- **Governing-thought discipline.** Every piece of client-facing writing has one governing thought. AI drafts drift away from a single governing thought by default — they want to tell you everything the model knows. The consultant carries the thought.

### Rasiel — *The McKinsey Mind*

Rasiel's book is the operating-cadence playbook — hypotheses-first, 80/20, pre-wiring, team ritual. Three ideas this track leans on:

- **Hypothesis-first.** Form the hypothesis before the research, not after it. `mod-102` makes AI co-pilots serve the hypothesis — generate expected-signal lists, surface counter-hypotheses, play sceptic — instead of hunting for an answer that confirms a half-formed view.
- **80/20 and pre-wiring.** Which 20% of the work makes 80% of the answer? What do the partner / client sponsor / stakeholders need to believe before the final meeting? AI co-pilots speed up pre-wiring material (draft one-pagers for one-on-ones), not the pre-wiring judgement.
- **The engagement cadence** — morning hypothesis review, end-of-day sanity check, Friday partner update. The classical cadence stays; AI co-pilots enter the morning review as a sceptic and the end-of-day sanity check as a reviewer of what the team has produced.

### Cosentino — *Case in Point*

Cosentino's case-interview book is the entry-level training ground for structured thinking at pace. One idea this track leans on:

- **Framework fluency as a reflex.** The case method teaches you to reach for the right structure in the first minute — profit tree, market-entry framework, M&A due-diligence tree, operations improvement chain — not derive it from scratch. AI co-pilots can propose frameworks; the risk is accepting the first framework the model offers rather than the one the engagement actually needs. Cosentino's practice drills are the baseline against which "the model's suggestion" is a candidate, not an answer.

### Likierman — *The Elements of Good Judgment*

Andrew Likierman's HBR 2020 piece ([Elements of Good Judgment](https://hbr.org/2020/01/the-elements-of-good-judgment)) is the shortest canonical statement of what judgement under uncertainty looks like. Three ideas this track leans on:

- **Learning, trust, experience, detachment, options, delivery** — Likierman's six elements. Every AI-augmented decision in this track — which research tool to commission, which model's draft to adopt, when to disclose AI use to a client, which numbers to carry forward unchanged — is a judgement call, not a procedural step. The track teaches process; Likierman's elements are the quality bar on the judgement layered on top.
- **Judgement is distinct from analysis.** A perfectly analyzed exhibit can still be the wrong exhibit to show the client. `mod-106` and `mod-109` return to this: AI co-pilots make the analysis cheaper; the judgement stays yours.
- **Judgement is observable.** It shows up in choices, not in confidence. `mod-109` reads this against the jagged-frontier evidence — "AI made me feel more confident" is not the same as "AI made my judgement better."

## The AI-augmented specifics that stack on top

This is the delta the track teaches. Four layers of specifics, each returned to across the module sequence.

### Layer 1: AI co-pilots embedded in every engagement phase

Every phase of an engagement has an AI co-pilot pattern this track specifies. The pattern is identical in shape: *the consultant frames the question, the model drafts, the consultant judges, the consultant edits, a reviewer checks.*

| Phase | Co-pilot pattern | Module |
|---|---|---|
| Scoping | Generate alternative charter framings; draft the DPA checklist; propose risk-register entries | `mod-101`, `mod-108` |
| Research | Commission Perplexity Deep Research, Gemini Deep Research, Claude Research, NotebookLM; triangulate across ≥ 2 independent tools before any client-facing claim | `mod-103` |
| Analysis | Hypothesis co-pilots for issue trees; AI-generated SQL / Python for quantitative work, verified end-to-end | `mod-102`, `mod-105` |
| Synthesis | AI-assisted thematic coding under supervision; cross-interview matrix; counter-hypothesis surfacing | `mod-104`, `mod-102` |
| Deliverable | AI-drafted slide bodies, exhibit captions, memo one-pagers; consultant carries governing thought | `mod-106` |
| Workshop | AI-drafted pre-reads, breakout-prompt candidates, live facilitation-support prompt, post-workshop synthesis | `mod-107` |
| Handover | Policy-exhibit drafting against NIST AI RMF / EU AI Act / OWASP LLM Top 10 / Microsoft RAI / Google AI Principles; engagement-scoped change artifacts | `mod-108`, `mod-111` |

The phase-by-phase embedding is what differentiates this role from both a classical consultant (who may use AI ad-hoc) and an analyst (who uses AI deeply within one phase). You wire the whole engagement to co-pilots and keep the engagement coherent across them.

### Layer 2: Dell'Acqua et al. — the jagged frontier as empirical foundation

The 2023 HBS working paper *Navigating the Jagged Technological Frontier* ([SSRN 4573321](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4573321), [HBS WP 24-013](https://www.hbs.edu/faculty/Pages/item.aspx?num=64700)) is the single most load-bearing empirical reference in this track. Three findings matter here:

- **"Inside the frontier" tasks.** On tasks AI handles well (writing, ideation, structuring, synthesis of public text), consultants using GPT-4 completed more tasks, faster, and were rated higher than consultants without. The productivity effect is real and specific.
- **"Outside the frontier" tasks.** On tasks AI handles poorly or where its errors are hard to spot (complex business-problem solving that mixes quantitative and qualitative inputs with private information), consultants using AI performed **worse** than consultants without — and were often more confident in their worse answers.
- **The centaur vs. cyborg pattern.** The paper distinguishes consultants who kept AI at a clear boundary (centaurs — do some tasks themselves, delegate others to AI) from those who interleaved tightly (cyborgs — using AI inside each micro-task). Both patterns can work; both can fail; what matters is explicit awareness of where the frontier is.

Three practical consequences this track operates on:

1. **Know which side of the frontier a task is on before you pick up the AI co-pilot.** `mod-109` is the full workout; `mod-102` and `mod-105` embed it per phase.
2. **Confidence is not evidence.** A model-drafted answer that feels right can be wrong; your intuition that the answer feels right is itself contaminated by the way the model wrote it. Likierman's judgement discipline is the counter-weight.
3. **The leverage shape of the role is changing.** Analyst-scale work the AI handles well is compressed; judgement-scale work it handles poorly is not. `mod-110` is the engagement-economics implication.

The paper is a prerequisite reading, not something the track re-summarises. Read it in full before `mod-109` and `mod-110`.

### Layer 3: engagement economics under AI leverage

Classical consulting economics rests on a leverage pyramid — one partner, one engagement manager, three consultants, four analysts — and a billing model tied to hours. The pyramid worked because analyst-scale hours were cheap relative to partner-scale hours, and clients bought weeks of engagement-team attention.

AI co-pilots compress analyst-scale work. The pyramid becomes a diamond; some engagements become partner-plus-consultant-plus-AI with no analyst at all. Three implications this role has to carry:

- **Leverage ratios shift, not disappear.** You will staff smaller teams on comparable deliverables. `mod-110` details the ratio math and the WBS implications.
- **Pricing stories are harder to defend.** "We bill forty analyst-hours because the model does the modelling" is not a story. The honest story is "we bill engagement-level value, the analytical work is AI-leveraged, the judgement and relationship are human, and the work happens faster for the same quality" — and even that story is under pressure. `mod-110` walks the pricing defence; Dell'Acqua's evidence is the empirical scaffolding.
- **Independent / fractional practice becomes more viable at level 30.** Umbrex, Catalant, GLG, Expert360 ecosystems reward independents who can deliver a traditional-engagement-grade output as a one-person team with AI leverage. `mod-110` and `mod-112` treat the independent path as a first-class alternative to the firm path.

### Layer 4: honest-disclosure norms with the client

Classical consulting had a tacit norm: the client assumed partners drafted critical slides, associates drafted exhibits, analysts ran the numbers. AI shifts the norm into explicit territory.

Three norms this track operates on:

- **Disclose AI use where it changes what the client is buying.** If the deliverable includes AI-drafted paragraphs, AI-generated exhibits, or AI-assisted interview synthesis, the client should know the pattern — not every token, but the pattern. `mod-109` details the honest-disclosure script.
- **Carry provenance on anything load-bearing.** Numbers, citations, quotes, policy paraphrasing, model outputs — each must trace to a verifiable source. `mod-103` and `mod-105` detail the provenance discipline; `mod-106` writes it into the deliverable itself.
- **Do not over-claim AI capability.** The consultant's credibility comes from honesty about where AI helps and where it hurts. Over-claiming today burns the next engagement.

Honest disclosure is the client-facing form of Likierman's judgement discipline. It is also the norm clients' legal and procurement partners will increasingly ask about — `mod-108` reads this against the EU AI Act Article 50 (transparency) and the Anthropic / OpenAI / Google enterprise DPAs.

## What this track does NOT re-teach

Given the four texts and prior IC fluency are the baseline, this track skips:

- SCQA / MECE / pyramid / issue-tree fundamentals.
- Issue-tree and driver-tree construction mechanics at the generic level.
- Case-interview reasoning.
- Classical engagement-cadence fundamentals (morning review, Friday partner update, end-of-engagement wash-up).
- Executive-communication fundamentals at the generic level.
- Visual-communication canon — Tufte and Knaflic — at the vocabulary level.
- IC analyst craft — SQL, notebook workflow, number verification, reproducible analysis.
- IC-level AI-assisted engineering — Cursor, Claude Code, Copilot IC mechanics.
- Change-management canon — Kotter — at the vocabulary level.
- Basic quantitative modelling and market-sizing mechanics.

If any of these is new, [`PREREQUISITES.md`](../../PREREQUISITES.md) is the read-first list. Start there before `mod-102`.

What we **do** teach, in each of those areas, is the AI-augmentation layer:

- Hypotheses where the model is a sceptic, not a scribe (`mod-102`).
- Research triangulated across multiple AI research assistants with primary-source verification (`mod-103`).
- Interviews with AI-assisted coding under supervision and raw-quote provenance (`mod-104`).
- Quantitative commissioning with AI-generated code, verified end-to-end (`mod-105`).
- Deliverables drafted with AI and governed by the consultant's thought (`mod-106`).
- Workshops with AI pre-reads, live facilitation support, post-workshop synthesis (`mod-107`).
- Policy translation from NIST AI RMF / EU AI Act / OWASP / Microsoft RAI / Google into client-facing exhibits (`mod-108`).
- The honest-uncertainty + demo-discipline + anti-hallucination practice (`mod-109`).
- Engagement economics under AI-shifted leverage (`mod-110`).
- Engagement-scoped change framing for client-side AI adoption with handoff to the in-house transformation owner (`mod-111`).

## Example: the four-text lens plus the AI-specific layer on one engagement memo

Consider a one-page memo your team sends to a client CFO ahead of a steering committee, drafted by you with the help of Claude and a NotebookLM over the prior day's interview notes.

- **Minto lens.** One governing thought at the top: *we recommend consolidating three AI tooling vendors into one SSO-authenticated enterprise tier before Q2*. Three supporting arguments below: cost, security, change-management load. SCQA in the first paragraph.
- **Rasiel lens.** The memo pre-wires the CFO before the Friday steering: the tough argument lands privately, the committee ratifies rather than discovers it.
- **Cosentino lens.** The argument structure (cost + security + change-management) is a learned framework, not a one-off; the CFO will have seen it before.
- **Likierman lens.** The memo's judgement is: *consolidation beats best-of-breed at this client's maturity*. That judgement is observable — it chooses consolidation despite that best-of-breed is "optimal" on the usual scorecard — and it carries the consultant's name.
- **AI-augmented layer — Phase embedding.** Claude drafted three versions; NotebookLM pulled raw quotes from the interviews. You judged, edited, and signed.
- **AI-augmented layer — Jagged frontier.** The memo explicitly carries a number only where you verified it (procurement line items, interview counts). The "AI-productivity lift of X%" the vendor pitched is in the memo as "vendor-claimed X% uplift, unverified; we estimate Y% from our interviews" — honest, not confident.
- **AI-augmented layer — Engagement economics.** The memo fits in one page because the analyst-hours it would have taken were absorbed by a NotebookLM pre-read and a Claude outline; the time spent on the memo is yours.
- **AI-augmented layer — Honest disclosure.** The last line names the pattern: *drafted with AI research assistants (Perplexity Deep Research, Claude, NotebookLM); numbers verified against procurement data; authored and signed by [Consultant], reviewed by [Partner].*

Every artifact in every subsequent module answers to the same five lenses. Hold them.

## Summary

- Minto, Rasiel, Cosentino, Likierman are the assumed baseline. We do not re-teach them.
- From Minto: pyramid structure, SCQA, MECE, governing-thought discipline.
- From Rasiel: hypothesis-first, 80/20, pre-wiring, engagement cadence.
- From Cosentino: framework fluency as a reflex.
- From Likierman: judgement as distinct from analysis, observable in choices, measured by quality under uncertainty.
- Four AI-augmented specifics stack on top: co-pilots in every phase, Dell'Acqua jagged-frontier evidence, engagement economics under AI leverage, honest-disclosure norms.
- Every AI-augmented move in subsequent chapters is a classical move with one of these four specifics bolted on. If the canon is hazy, [`PREREQUISITES.md`](../../PREREQUISITES.md) is the read-first list before `mod-102`.
