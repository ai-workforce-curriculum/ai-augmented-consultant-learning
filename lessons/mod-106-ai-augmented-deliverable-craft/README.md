# mod-106 — AI-Augmented Deliverable Craft: Slides, Memos, Exhibits, Dashboards

**Estimated effort:** 16 hours.

## What this module does

Teaches the AI-augmented form of the deliverable-craft phase of a consulting engagement: **operate the Minto-standard drafting loop with AI co-pilots producing candidate outlines, slide bodies, exhibit captions, and memo openings while the consultant carries the governing thought, the pyramid shape, the voice, and the so-what; draft exhibits that pass the Tufte / Knaflic bar with AI as a first-draft chart drafter and the consultant as the final honesty reviewer; author one-page exec memos through a three-SCQA-openings loop that forces the consultant to pick the honest Complication rather than accepting the model's first draft; apply demo discipline against the AI-specific cherry-picking failure mode via a hostile-reviewer pre-flight before the partner review; stamp every slide, exhibit, number, quote, and paragraph with a named human verifier via the deliverable-provenance log, and refuse to ship any unit without one; specialise the invariant discipline across the common deliverable formats — executive steering-committee deck, board-ready slide, one-page memo, dashboard mock, scorecard, decision tree, roadmap gantt**.

The classical deliverable-craft canon — Minto on pyramid structure and SCQA, Tufte on the visual display of quantitative information, Knaflic on storytelling with data, Cleveland on the perceptual hierarchy of chart encodings, Few on dashboards, Likierman on judgement — is the assumed baseline (see [`PREREQUISITES.md`](../../PREREQUISITES.md)). What this module adds is the specific operating discipline for the current AI stack: the exact prompt shapes that commission candidate outlines / chart drafts / SCQA openings; the exact AI-specific failure modes that recur across every current-generation model (cherry-picking, voice drift, auto-tight y-axis, legend reflex, Complication under-specification); the exact review moves — judge tests, hostile-reviewer pre-flight, provenance log — that catch those failure modes before the deliverable ships.

The module runs the deliverable slice of the engagement lifecycle framed in [`mod-101/03`](../mod-101-role-ladder-and-engagement-contract/03-the-engagement-lifecycle-under-ai-leverage.md). Upstream, it consumes the hypothesis-tree work from [`mod-102`](../mod-102-hypothesis-driven-consulting-with-ai-copilots/) as the structural starting point, the research-charter artifacts from [`mod-103`](../mod-103-ai-augmented-research-and-competitive-intelligence/) as the sources cited in body text and footnotes, the interview-synthesis matrices from [`mod-104`](../mod-104-ai-augmented-interviews-and-qualitative-synthesis/) as the quote and theme supply, and the verified-numbers workpapers from [`mod-105`](../mod-105-ai-augmented-quantitative-analysis-and-modelling/) as the quantitative content of every exhibit. Downstream, the pre-flighted deliverable feeds the workshop pre-reads in [`mod-107`](../mod-107-workshop-and-facilitation-design-with-ai-assistants/); the provenance discipline is the per-deliverable instantiation of the engagement-team sign-off chain in [`mod-109`](../mod-109-honest-uncertainty-and-anti-hallucination/); the engagement-economics implication of AI-leveraged deliverable production is the depth read in [`mod-110`](../mod-110-engagement-economics-and-ai-leverage/).

## Learning objectives

- Operate the Minto-standard deliverable drafting loop with AI co-pilots: AI generates draft outlines, slide bodies, exhibit captions; the consultant carries structure, voice, the 'so what', and the single governing thought of the deck.
- Design exhibits that pass the Tufte / Knaflic bar — honest scales, no chart junk, chart-type matched to the data question — using AI as a first-draft chart drafter, not the final reviewer.
- Author exec memos that reach the one-page SCQA bar with AI assistance — generate three draft openings, pick the honest one, rewrite for voice.
- Apply the demo-discipline pattern: catch and remove the cherry-picked AI output that pushes against the honest analytic story; use a 'hostile reviewer' prompt as a pre-flight check before the partner review.
- Operate deliverable-provenance: tag every slide / exhibit / paragraph with the human reviewer who verified it; refuse to ship an AI-drafted exhibit that nobody has verified.
- Operate for the common formats — executive steering-committee deck, board-ready slide, one-page memo, dashboard mock, scorecard, decision tree, roadmap gantt.

## Chapters

1. [Chapter 1 — The Minto-standard AI-augmented drafting loop](01-the-minto-standard-ai-augmented-drafting-loop.md)
2. [Chapter 2 — Exhibits that pass the Tufte / Knaflic bar](02-exhibits-that-pass-the-tufte-knaflic-bar.md)
3. [Chapter 3 — The one-page exec memo: SCQA with AI](03-the-one-page-exec-memo-scqa-with-ai.md)
4. [Chapter 4 — Demo discipline and the hostile-reviewer pre-flight](04-demo-discipline-and-the-hostile-reviewer-pre-flight.md)
5. [Chapter 5 — Deliverable provenance and the reviewer of record](05-deliverable-provenance-and-the-reviewer-of-record.md)
6. [Chapter 6 — Operating for the common deliverable formats](06-operating-for-the-common-deliverable-formats.md)

## Exercises

1. [Exercise 01 — Slide draft with AI and honest rewrite](exercises/exercise-01-slide-draft-with-ai-and-honest-rewrite.md) (3 h) — run the Chapter 1 loop end-to-end on a five-slide recommendation deck; produce the brief, three candidate outlines, the model draft, and the honest rewrite with a diff note.
2. [Exercise 02 — Exhibit honesty review Tufte-style](exercises/exercise-02-exhibit-honesty-review-tufte-style.md) (3 h) — commission five AI-drafted charts on one data set; apply the three Chapter 2 tests and six-failure-mode checklist; rewrite the headline exhibit to Tufte / Knaflic bar.
3. [Exercise 03 — One-page exec memo SCQA with AI](exercises/exercise-03-one-page-exec-memo-scqa-with-ai.md) (3 h) — run the three-openings loop; judge and pick the honest SCQA; rewrite for voice; produce a full one-page memo with a cliché / hedge audit.
4. [Exercise 04 — Hostile-reviewer pre-flight checklist](exercises/exercise-04-hostile-reviewer-pre-flight-checklist.md) (3 h) — build a persona library; run the Chapter 4 pre-flight against a near-final deliverable; triage every attack; rewrite; confirm-run.

Labs and quizzes are authored in subsequent cycles.

## Resources

Primary sources — Minto, Tufte, Knaflic, Cleveland, Few, Wilke, Likierman, Dell'Acqua *et al.*, provider documentation for the current AI stack, OWASP LLM Top 10, NIST AI RMF, EU AI Act (Article 50 on transparency) — are catalogued in [`resources.md`](resources.md).

## Where this fits in the track

Mod-106 is the deliverable-craft-phase depth read. It specialises the deliverable slice of the Chapter 3 lifecycle in [`mod-101`](../mod-101-role-ladder-and-engagement-contract/) for the client-facing-artifact shape, where the deliverable is a deck, a memo, a dashboard, a scorecard, or a roadmap — and the consultant's job is to carry the governing thought while the AI carries the volume.

- The **hypothesis trees** from [`mod-102`](../mod-102-hypothesis-driven-consulting-with-ai-copilots/) are the starting structure that Chapter 1's brief refines into a pyramid for a specific audience and decision.
- The **research charters and verification loops** from [`mod-103`](../mod-103-ai-augmented-research-and-competitive-intelligence/) supply the sources footnoted in body text and exhibit captions; the confabulation risk register there maps directly to which claims need the most verification attention.
- The **interview synthesis artifacts** from [`mod-104`](../mod-104-ai-augmented-interviews-and-qualitative-synthesis/) — summary matrices, voice-of-customer exhibits, raw-quote provenance — supply the qualitative evidence in memo bodies and VoC-exhibit slides.
- The **verified-numbers workpapers** from [`mod-105`](../mod-105-ai-augmented-quantitative-analysis-and-modelling/) are what every quantitative exhibit here traces back to; the "every number on a slide has a source line" invariant is operated jointly across mod-105/02 and mod-106/05.
- The **workshop pre-reads** that consume this module's deliverables are the depth read in [`mod-107`](../mod-107-workshop-and-facilitation-design-with-ai-assistants/); the pre-flighted deliverable here lands as the pre-read there.
- The **DPA and honest-disclosure norms** that gate what AI tool a deliverable can be drafted in — can client-identifying content touch a particular model's inference layer? — are the depth read in [`mod-108`](../mod-108-client-side-ai-policy-and-vendor-selection/); Chapter 5's provenance footer takes its cue from the engagement charter's standing disclosure clause specified there.
- The **engagement-team sign-off chain** and the **demo-discipline-across-the-engagement practice** are operated at team scale in [`mod-109`](../mod-109-honest-uncertainty-and-anti-hallucination/); the Chapter 4 hostile-reviewer pre-flight in this module is the per-deliverable move inside that chain.
- The **economics of AI-leveraged deliverable production** — how much human time the voice rewrite and the pre-flight actually consume, and the leverage-pyramid implication — are the depth read in [`mod-110`](../mod-110-engagement-economics-and-ai-leverage/).
- The **handover artifacts** in [`mod-111`](../mod-111-change-management-for-client-side-ai-adoption/) are themselves instances of this module's formats specialised for engagement-close.

## Structure

- `01-…md` … `06-…md`: lecture chapters.
- `exercises/`: per-exercise prompts.
- `labs/`: long-form hands-on labs (authored subsequently).
- `quizzes/`: knowledge checks (authored subsequently).
- `resources.md`: external references.
