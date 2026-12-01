# mod-104 — AI-Augmented Client Interviews and Qualitative Synthesis

**Estimated effort:** 14 hours.

## What this module does

Teaches the AI-augmented form of the interview phase of a consulting engagement: **use AI in prep (to widen the question ladder against the issue tree) and in post (to draft per-interview summaries and surface cross-interview themes); keep AI out of the live call; verify every AI-proposed theme and quote verbatim against a transcript before it reaches a finding; carry raw-quote provenance through to the voice-of-stakeholder exhibit and pass the recognition test ("would the interviewee recognise themselves?"); operate the consent, data-handling, and record-status discipline the whole programme depends on**.

The classical interview-method canon — Kvale and Brinkmann, Rubin & Rubin, Weiss, Spradley; Braun & Clarke, Saldaña, Miles-Huberman-Saldaña for coding; Lincoln & Guba for member checking; the Belmont-derived research-ethics canon — is the assumed baseline (see [`PREREQUISITES.md`](../../PREREQUISITES.md)). What this module adds is the specific operating discipline for the current AI stack — NotebookLM, enterprise Claude / ChatGPT / Gemini under a no-train posture, dedicated transcription services, bespoke RAG over interview corpora — and the specific failure modes of that stack: confabulated themes, slightly-paraphrased quotes, composited quotes, framework-smuggled theme labels, sentiment-overreach, single-anchor inflation.

The module runs the interview-phase slice of the engagement lifecycle framed in [`mod-101/03`](../mod-101-role-ladder-and-engagement-contract/03-the-engagement-lifecycle-under-ai-leverage.md). Upstream, it uses the issue-tree work from [`mod-102/01`](../mod-102-hypothesis-driven-consulting-with-ai-copilots/01-issue-trees-and-driver-trees-with-ai-generated-candidate-branches.md) as the source of the hypotheses each interview pressure-tests, and it specialises the Shape B corpus-grounded prompt from [`mod-103/01`](../mod-103-ai-augmented-research-and-competitive-intelligence/01-commissioning-the-ai-research-assistant-stack.md) for interview transcripts; downstream, the honest-uncertainty discipline operated end-to-end in [`mod-109`](../mod-109-honest-uncertainty-and-anti-hallucination/) sits on top of the recognition-test pass and the engagement-team sign-off chain.

## Learning objectives

- Design the client-interview lifecycle with AI assistance — consent-aware transcription (where legally permissible), AI-generated question-ladders, real-time note-support (without stealing attention from the interviewee).
- Run AI-assisted thematic coding and synthesis under supervision — have the model propose themes, then verify each theme traces back to actual raw quotes; purge confabulated themes before they reach a finding.
- Produce interview-to-insight artifacts — the per-interview summary, the cross-interview matrix, the stakeholder-sentiment map — with raw-quote provenance preserved per finding.
- Shape voice-of-customer and voice-of-stakeholder exhibits that pass the 'would the interviewee recognise themselves' test; defer the IC-level transcription + coding mechanics to `ai-augmented-analyst` (level 20) when the engagement team includes an analyst.
- Operate the ethics of AI-assisted interviews — consent, data-handling (does the audio leave the client?), on-the-record vs. off-the-record.

## Chapters

1. [Chapter 1 — The AI-augmented interview lifecycle: question ladders and live support](01-the-ai-augmented-interview-lifecycle-question-ladders-and-live-support.md)
2. [Chapter 2 — Consent, data-handling, and the ethics of AI-assisted interviews](02-consent-data-handling-and-the-ethics-of-ai-assisted-interviews.md)
3. [Chapter 3 — AI-assisted thematic coding under supervision](03-ai-assisted-thematic-coding-under-supervision.md)
4. [Chapter 4 — Interview-to-insight artifacts: per-interview summary, cross-interview matrix, stakeholder-sentiment map](04-interview-to-insight-artifacts-summary-matrix-and-sentiment-map.md)
5. [Chapter 5 — Voice-of-customer exhibits and when to delegate to the analyst](05-voice-of-customer-exhibits-and-when-to-delegate-to-the-analyst.md)

## Exercises

1. [Exercise 01 — AI-assisted question ladder for one stakeholder type](exercises/exercise-01-ai-assisted-question-ladder-for-one-stakeholder-type.md) (2 h) — run Shape D against a hypothesis-anchored context block; prune and order to a one-page discussion guide in your own voice.
2. [Exercise 02 — Thematic coding with a provenance check](exercises/exercise-02-thematic-coding-with-provenance-check.md) (3 h) — run the five-step coding loop over one transcript; verify every proposed quote verbatim; purge confabulated and framework-smuggled themes; produce the per-interview verified coded summary and a purge log.
3. [Exercise 03 — Cross-interview synthesis matrix](exercises/exercise-03-cross-interview-synthesis-matrix.md) (3 h) — run Shape B-corpus across a bundle of coded interviews; audit for cross-interview failure modes; build and patch the matrix; preserve divergence; draft finding sentences and a synthesis memo.
4. [Exercise 04 — AI interview ethics and consent script](exercises/exercise-04-ai-interview-ethics-and-consent-script.md) (2 h) — answer the three pre-invite questions; draft the written preamble and the spoken consent script; build the data-handling table; walk the edge-case register; produce the pre-kickoff sign-off checklist.

Labs and quizzes are authored in subsequent cycles.

## Resources

Primary sources — the classical interview-method and thematic-analysis canon (Kvale & Brinkmann, Rubin & Rubin, Braun & Clarke, Saldaña, Miles-Huberman-Saldaña, Lincoln & Guba), the Belmont Report and Nuremberg Code, GDPR / UK GDPR / CCPA / CPRA / EU AI Act Article 50 and the Reporters Committee state-by-state recording-consent guide, NIST AI RMF and its GenAI Profile, Anthropic / OpenAI / Google / NotebookLM provider documentation, Dell'Acqua *et al.* on the jagged frontier, Ji *et al.* and TruthfulQA on hallucination, Minto / Rasiel / Likierman as the consulting discipline, and Griffin & Hauser on the classical Voice of the Customer — are catalogued in [`resources.md`](resources.md).

## Where this fits in the track

Mod-104 is the interview-phase depth read. It specialises the interview slice of the Chapter 3 lifecycle in [`mod-101`](../mod-101-role-ladder-and-engagement-contract/) and consumes the issue-tree work from [`mod-102`](../mod-102-hypothesis-driven-consulting-with-ai-copilots/) as the source of its hypotheses-under-test.

- The **Shape B corpus-grounded prompt** from [`mod-103/01`](../mod-103-ai-augmented-research-and-competitive-intelligence/01-commissioning-the-ai-research-assistant-stack.md) is specialised in Chapter 3 for interview transcripts; the verification invariant from [`mod-103/02`](../mod-103-ai-augmented-research-and-competitive-intelligence/02-source-triangulation-and-the-verification-loop.md) specialises for quotes, and the per-category depth setting from [`mod-103/03`](../mod-103-ai-augmented-research-and-competitive-intelligence/03-the-ai-confabulation-risk-register.md) sets the verbatim-verification budget for interview content.
- The **widening-and-pruning move** from [`mod-102/01`](../mod-102-hypothesis-driven-consulting-with-ai-copilots/01-issue-trees-and-driver-trees-with-ai-generated-candidate-branches.md) is applied at the question-ladder layer in Chapter 1 as Shape D; the **disconfirming-shape prompting** from [`mod-102/04`](../mod-102-hypothesis-driven-consulting-with-ai-copilots/04-the-model-as-sceptic-disconfirming-evidence-and-counter-hypothesis-prompting.md) is the explicit constraint on the question set.
- The **cross-interview matrix** (Chapter 4) is the direct input for the voice-of-stakeholder exhibits shaped in Chapter 5 and consumed in [`mod-106`](../mod-106-ai-augmented-deliverable-craft/).
- The **stakeholder-sentiment map** (Chapter 4) is the direct input for workshop and facilitation design in [`mod-107`](../mod-107-workshop-and-facilitation-design-with-ai-assistants/) — the map is who is in the room and why.
- The **consent script and data-handling table** (Chapter 2) are reconciled against the client-side AI policy and the DPA chain in [`mod-108`](../mod-108-client-side-ai-policy-and-vendor-selection/); for client-confidential interview corpora, [`mod-108`](../mod-108-client-side-ai-policy-and-vendor-selection/) is the depth read on which tools can be commissioned at all.
- The **recognition-test log, purge log, and matrix snapshot** (Chapters 3–5) feed the engagement-team sign-off chain in [`mod-109`](../mod-109-honest-uncertainty-and-anti-hallucination/).
- The **analyst-vs-consultant delegation** (Chapter 5) is the per-interview instantiation of the role-ladder discipline from [`mod-101/01`](../mod-101-role-ladder-and-engagement-contract/01-level-30-scope-and-the-ladder-around-you.md); the economics of that delegation under AI leverage are the depth read in [`mod-110`](../mod-110-engagement-economics-and-ai-leverage/).
- The **interview programme discipline** handed over to the client's in-house AI Transformation Lead is the change-management move in [`mod-111`](../mod-111-change-management-for-client-side-ai-adoption/).

## Structure

- `01-…md` … `05-…md`: lecture chapters.
- `exercises/`: per-exercise prompts.
- `labs/`: long-form hands-on labs (authored subsequently).
- `quizzes/`: knowledge checks (authored subsequently).
- `resources.md`: external references.
