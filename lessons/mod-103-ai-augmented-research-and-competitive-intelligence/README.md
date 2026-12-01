# mod-103 — AI-Augmented Desktop Research and Competitive Intelligence

**Estimated effort:** 14 hours

## What this module does

Teaches the AI-augmented form of the research phase of a consulting engagement: **commission a plural AI research-assistant stack, triangulate across at least two independent tools, verify every client-facing claim against a primary source, carry raw-source citations through to the exhibit footnote, and leave an audit trail the engagement partner can walk in one minute**.

The classical research discipline — primary-source preference, triangulation across sources, citation to the point of retrieval, a working audit trail — is the assumed baseline from research-methods canon (see [`PREREQUISITES.md`](../../PREREQUISITES.md)). What this module adds is the specific operating discipline for the current AI research-assistant stack — Perplexity Deep Research, Gemini Deep Research, Claude Research, NotebookLM, and bespoke RAG over client-provided corpora — and the specific failure modes of that stack: fluency-bias confabulation, fabricated or misattributed citations, confident projections without methodology, and cross-tool agreement on the *same* upstream error.

The module runs the research-phase slice of the engagement lifecycle framed in [`mod-101/03`](../mod-101-role-ladder-and-engagement-contract/03-the-engagement-lifecycle-under-ai-leverage.md). Upstream, it uses the issue-tree widen-prune-structure discipline from [`mod-102/01`](../mod-102-hypothesis-driven-consulting-with-ai-copilots/01-issue-trees-and-driver-trees-with-ai-generated-candidate-branches.md) as the source of research questions; downstream, the honest-uncertainty discipline operated end-to-end in [`mod-109`](../mod-109-honest-uncertainty-and-anti-hallucination/) sits on top of the verification loop and the research log.

## Learning objectives

- Commission the AI research-assistant stack during desktop research — Perplexity Deep Research, Gemini Deep Research, Claude Research, NotebookLM, bespoke RAG over client-provided corpora — and triangulate results across at least two independent tools before any client-facing claim.
- Design the source-triangulation + verification loop: no AI-generated fact enters a deliverable unverified against a primary source; carry raw-source citations through to the exhibit footnote.
- Operate the AI-confabulation risk register — which categories of claim are high-confabulation-risk (recent numbers, quotes, private data, projections) and which are low; set per-category verification depth.
- Run the competitive-landscape sweep — direct competitors, adjacent players, analogues in other industries; use AI to widen the search then prune with judgement.
- Produce the research charter and the research-log artifact so the engagement partner can audit how a claim reached the deck.

## Chapters

1. [Chapter 1 — Commissioning the AI research-assistant stack](01-commissioning-the-ai-research-assistant-stack.md)
2. [Chapter 2 — Source triangulation and the verification loop](02-source-triangulation-and-the-verification-loop.md)
3. [Chapter 3 — The AI-confabulation risk register and per-category verification depth](03-the-ai-confabulation-risk-register.md)
4. [Chapter 4 — Competitive landscape sweeps: widen with AI, prune with judgement](04-competitive-landscape-sweep-widen-with-ai-prune-with-judgement.md)
5. [Chapter 5 — The research charter and the research log](05-the-research-charter-and-the-research-log.md)

## Exercises

1. [Exercise 01 — Commission two AI research assistants and triangulate](exercises/exercise-01-commission-two-ai-research-assistants-and-triangulate.md) (3 h) — run a scoped research question through two independent AI research assistants, compare on the source side, and produce a triangulated candidate claim with a flagged verification list.
2. [Exercise 02 — Verification loop for one high-stakes claim](exercises/exercise-02-verification-loop-for-one-high-stakes-claim.md) (3 h) — take one load-bearing claim from the triangulated output and run the full five-step verification loop to primary sources and exhibit-footnote shape.
3. [Exercise 03 — Confabulation risk register per category](exercises/exercise-03-confabulation-risk-register-per-category.md) (2 h) — build a one-page confabulation risk register specialised for a specific engagement, with per-category verification depth and minimum source tier.
4. [Exercise 04 — Competitive landscape sweep and prune](exercises/exercise-04-competitive-landscape-sweep-and-prune.md) (3 h) — run the three-sweep widening pass (direct / adjacent / analogue), triangulate, and prune to a final landscape exhibit with honest known-unknown annotations.

Labs and quizzes are authored in subsequent cycles.

## Resources

Primary sources — the Anthropic / OpenAI / Google / Perplexity assistant documentation, Dell'Acqua *et al.* on the jagged frontier, Minto and Rasiel for research discipline, Likierman on judgement, NIST AI RMF and the EU AI Act for the clause-citation discipline, and the hallucination / sycophancy literature that underpins the risk register — are catalogued in [`resources.md`](resources.md).

## Where this fits in the track

Mod-103 is the research-phase depth read. It specialises the research slice of the Chapter 3 lifecycle in [`mod-101`](../mod-101-role-ladder-and-engagement-contract/) and consumes the issue-tree work from [`mod-102`](../mod-102-hypothesis-driven-consulting-with-ai-copilots/).

- The **widening-and-pruning move** that this module applies at the search-strategy layer is the same shape introduced in [`mod-102/01`](../mod-102-hypothesis-driven-consulting-with-ai-copilots/01-issue-trees-and-driver-trees-with-ai-generated-candidate-branches.md); the triangulation discipline is the same diversity move specialised for research tools.
- The **corpus-grounded prompt shape (Shape B)** anchored on NotebookLM / bespoke RAG is reused on interview transcripts in [`mod-104`](../mod-104-ai-augmented-interviews-and-qualitative-synthesis/) for AI-assisted thematic coding under supervision.
- The **confabulation risk register** (Chapter 3) is specialised for quantitative work in [`mod-105`](../mod-105-ai-augmented-quantitative-analysis-and-modelling/) — the "verified-numbers" discipline is this register's per-number instantiation.
- The **exhibit-footnote carry** (Chapter 2) is the first-hour move in every deliverable in [`mod-106`](../mod-106-ai-augmented-deliverable-craft/); the hostile-reviewer pre-flight there consumes the research log.
- The **AI tooling posture** in the charter (Chapter 5) is reconciled against the client-DPA depth read in [`mod-108`](../mod-108-client-side-ai-policy-and-vendor-selection/); for client-confidential corpora, the DPA constraints dictate which tools can be commissioned.
- The **sign-off chain** (Chapter 5) is the per-engagement instantiation of the engagement-team sign-off discipline operated end-to-end in [`mod-109`](../mod-109-honest-uncertainty-and-anti-hallucination/).
- The **verification budget** (Chapter 3) is a direct input to the engagement economics in [`mod-110`](../mod-110-engagement-economics-and-ai-leverage/) — AI leverage is real only if the verification budget is honest.

## Structure

- `01-…md` … `05-…md`: lecture chapters.
- `exercises/`: per-exercise prompts.
- `labs/`: long-form hands-on labs (authored subsequently).
- `quizzes/`: knowledge checks (authored subsequently).
- `resources.md`: external references.
