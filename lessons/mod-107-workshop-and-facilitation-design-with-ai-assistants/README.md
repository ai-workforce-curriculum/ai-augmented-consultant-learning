# mod-107 — Workshop and Facilitation Design with AI Assistants

**Estimated effort:** 14 hours.

## What this module does

Teaches the AI-augmented form of the workshop-and-facilitation phase of a consulting engagement: **design the client workshop lifecycle with AI assistance from the pre-read through the post-workshop synthesis; scope an honest role for AI in the room that does not pretend the model is the facilitator; operate a facilitator-side assistant that offers counter-examples, pattern names, and analogues on demand without taking the room over; produce a post-workshop synthesis whose themes trace back to specific exchanges, whose decisions carry their rationale, and whose action items carry owners; handle the AI-disclosure norm with the client — when and how to tell participants AI is in the loop, what data leaves the room, and what consent AI-assisted transcription requires.**

The classical facilitation canon — Doyle and Straus on the facilitator role, Kaner on participatory decision-making, Brown and Macanufo on structured group exercises, the Rogers RACI frame on decision rights, the harm-reduction instincts of sensitive-conversation facilitation — is the assumed baseline (see [`PREREQUISITES.md`](../../PREREQUISITES.md)). What this module adds is the specific operating discipline for the current AI stack in a live-workshop context: the prompt shapes that commission pre-reads and candidate breakout prompts, the live-use discipline for a facilitator-only assistant that does not read the room, the post-workshop synthesis loop that keeps participant voice while leveraging model recall, and the disclosure script that treats AI in the room as a named participant rather than an invisible tool.

The module runs the workshop slice of the engagement lifecycle framed in [`mod-101/03`](../mod-101-role-ladder-and-engagement-contract/03-the-engagement-lifecycle-under-ai-leverage.md). Upstream, it consumes the hypothesis-tree work from [`mod-102`](../mod-102-hypothesis-driven-consulting-with-ai-copilots/) as the structure the workshop is designed to test, the research artifacts from [`mod-103`](../mod-103-ai-augmented-research-and-competitive-intelligence/) as the pre-read content, the interview-synthesis themes from [`mod-104`](../mod-104-ai-augmented-interviews-and-qualitative-synthesis/) as the Voice-of-Customer the pre-read cites, the verified-numbers workpapers from [`mod-105`](../mod-105-ai-augmented-quantitative-analysis-and-modelling/) as the quantitative content of pre-read exhibits, and the deliverable-craft loop from [`mod-106`](../mod-106-ai-augmented-deliverable-craft/) as the drafting discipline for the pre-read itself. Downstream, the workshop synthesis feeds the engagement-team sign-off chain in [`mod-109`](../mod-109-honest-uncertainty-and-anti-hallucination/), the disclosure clause is the specific instantiation of the Layer-4 norm from [`mod-101/02`](../mod-101-role-ladder-and-engagement-contract/02-the-operating-contract-classical-canon-plus-ai-augmented-specifics.md) that [`mod-108`](../mod-108-client-side-ai-policy-and-vendor-selection/) governs, and the economics of AI-leveraged workshop design is the depth read in [`mod-110`](../mod-110-engagement-economics-and-ai-leverage/).

## Learning objectives

- Design the client workshop lifecycle with AI assistance — AI-drafted pre-reads, AI-generated candidate prompts for breakout exercises, real-time pattern-naming during discussion, post-workshop synthesis.
- Scope the honest role for AI in the room — the model can expand ideas, surface analogues, and challenge; it does NOT own decisions, does NOT read the room, and does NOT replace facilitation craft.
- Operate agent-assisted live facilitation — a prompted assistant (visible to the facilitator but not the room) that offers counter-examples, pattern names, and historical analogues on demand.
- Produce the post-workshop synthesis — participant-voiced themes with traceability back to specific exchanges, decisions logged with their rationale, action items with owners.
- Handle the AI-disclosure norm with the client — when and how to tell participants that AI is in the loop; what data leaves the room; consent for AI-assisted transcription.

## Chapters

1. [Chapter 1 — The AI-augmented workshop lifecycle](01-the-ai-augmented-workshop-lifecycle.md)
2. [Chapter 2 — The honest role for AI in the room](02-the-honest-role-for-ai-in-the-room.md)
3. [Chapter 3 — The facilitator-side assistant: prompt library and live use](03-the-facilitator-side-assistant.md)
4. [Chapter 4 — Post-workshop synthesis with provenance](04-post-workshop-synthesis-with-provenance.md)
5. [Chapter 5 — AI disclosure, consent, and the data boundary](05-ai-disclosure-consent-and-the-data-boundary.md)

## Exercises

1. [Exercise 01 — Workshop pre-read drafted with AI](exercises/exercise-01-workshop-pre-read-drafted-with-ai.md) (2 h) — commission a four-page workshop pre-read under the Chapter-1 lifecycle; ship it with the workshop brief, three candidate framings, the drafted pre-read, and a named reviewer.
2. [Exercise 02 — Facilitator-side agent prompt library](exercises/exercise-02-facilitator-side-agent-prompt-library.md) (3 h) — build a reusable prompt library for the facilitator-only assistant covering the five common live-use cases; dry-run it against a transcript excerpt from a prior workshop.
3. [Exercise 03 — Post-workshop synthesis with provenance](exercises/exercise-03-post-workshop-synthesis-with-provenance.md) (3 h) — run the Chapter-4 synthesis loop on a real or synthetic transcript; produce themes, decisions, and action items with traceable provenance rows.
4. [Exercise 04 — AI-disclosure norm for one workshop](exercises/exercise-04-ai-disclosure-norm-for-one-workshop.md) (2 h) — draft the disclosure, consent, and data-handling package for one upcoming or hypothetical workshop; defend it against a realistic hostile-participant objection set.

Labs and quizzes are authored in subsequent cycles.

## Resources

Primary sources — Doyle and Straus, Kaner, Brown and Macanufo, Schwarz, Rogers RACI, Dell'Acqua *et al.*, provider documentation for the current AI stack, OWASP LLM Top 10, NIST AI RMF, EU AI Act Article 50 — are catalogued in [`resources.md`](resources.md).

## Where this fits in the track

Mod-107 is the workshop-and-facilitation depth read. It specialises the facilitated-conversation slice of the Chapter 3 lifecycle in [`mod-101`](../mod-101-role-ladder-and-engagement-contract/) for the live-session shape, where the deliverable is a decision reached in a room, not an artifact left on a client laptop — and the consultant's job is to carry the room while the AI carries the recall.

- The **hypothesis trees** from [`mod-102`](../mod-102-hypothesis-driven-consulting-with-ai-copilots/) are the structure the workshop is designed to pressure-test; Chapter 1's pre-read lifts its sub-claims from the tree.
- The **research charters and verification loops** from [`mod-103`](../mod-103-ai-augmented-research-and-competitive-intelligence/) supply the sources cited in pre-read body text and exhibit footnotes.
- The **interview synthesis artifacts** from [`mod-104`](../mod-104-ai-augmented-interviews-and-qualitative-synthesis/) — summary matrices, Voice-of-Customer exhibits, raw-quote provenance — supply the qualitative evidence the pre-read uses to orient participants; the consent and raw-quote discipline specialised there applies again in the live-transcript context of Chapters 4 and 5.
- The **verified-numbers workpapers** from [`mod-105`](../mod-105-ai-augmented-quantitative-analysis-and-modelling/) are what every quantitative exhibit in the pre-read traces back to.
- The **Minto-standard drafting loop** from [`mod-106`](../mod-106-ai-augmented-deliverable-craft/) is the drafting discipline the Chapter-1 pre-read runs inside; the Chapter-5 provenance log from mod-106 is the per-artifact discipline this module's post-workshop synthesis also carries.
- The **DPA and honest-disclosure norms** that gate what AI tool can touch workshop transcripts and participant quotes are the depth read in [`mod-108`](../mod-108-client-side-ai-policy-and-vendor-selection/); Chapter 5 of this module is the specific instance of that norm in a live-room context.
- The **engagement-team sign-off chain** and the **honest-uncertainty retro** are operated in [`mod-109`](../mod-109-honest-uncertainty-and-anti-hallucination/); the post-workshop synthesis in Chapter 4 is a key input to that retro.
- The **economics of AI-leveraged workshop design** — how much facilitation time the AI pre-read actually saves, where live-support cost shows up, how the leverage pyramid shifts — is the depth read in [`mod-110`](../mod-110-engagement-economics-and-ai-leverage/).

## Structure

- `01-…md` … `05-…md`: lecture chapters.
- `exercises/`: per-exercise prompts.
- `labs/`: long-form hands-on labs (authored subsequently).
- `quizzes/`: knowledge checks (authored subsequently).
- `resources.md`: external references.
