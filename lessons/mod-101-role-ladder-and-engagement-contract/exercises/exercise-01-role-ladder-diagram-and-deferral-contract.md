# Exercise 01 — Role Ladder Diagram and Deferral Contract

**Estimated effort:** 2 hours.

## Objective

Produce two artifacts for a specific engagement — a one-page **role ladder diagram** that places your own role and the neighbours you actually work with on the AI-Workforce / AI-Engineering / AI-Governance ladder described in Chapter 1, and a one-page **deferral contract** that applies the handoff rubric from Chapter 4 to that engagement. The goal is not a theoretical ladder; it is the ladder you actually sit on, with real counterparts (or named gaps), and the routing rubric you will actually run on week two of the engagement.

## Prerequisites

- Chapter 1 and Chapter 4 of this module.
- A specific engagement context: either (a) one you are on or starting, (b) one you have recently finished, or (c) a representative hypothetical built from one of the three project outlines in [`projects/`](../../../projects/) in this track.
- This track's [`CURRICULUM.md`](../../../CURRICULUM.md) and [`PREREQUISITES.md`](../../../PREREQUISITES.md) for the full list of sibling roles with their levels and families.
- Access to your firm's engagement team roster and (if applicable) your client's org chart.

## Steps

1. **Anchor yourself on the ladder.** In one or two sentences, state the role you are preparing for or currently hold, name your firm (or independent-practice context — Umbrex, Catalant, GLG, Expert360), and justify why it maps to level 30 by the Chapter 1 definition (client-facing, engagement-shaped, IC-plus, AI co-pilots embedded, discipline-agnostic). If any criterion does not fit — you lead a people-management slice, you are on an in-house transformation program, the engagement is multi-year — note which criterion is off and what that means for how you use the track.
2. **Identify your below-you neighbours.** Name every IC role that will contribute to this engagement (or type that would on the hypothetical) and map each to its closest sibling track (`ai-augmented-analyst` L20, `ai-assisted-software-engineer` L20, `ai-governance-analyst` L15). Note in one line per neighbour what you commission from them and what you never try to re-perform.
3. **Identify your sideways neighbours.** Name peer-level roles you work with cross-functionally — AI-feature PM at the client; `applied-ai-engineer`, `agentic-ai-engineer`, `ai-eval-engineer` at L30 if the engagement is build-shaped; `ai-risk-engineer` at L25 for governance-advisory. For each, write (a) the one thing you commission from them on this engagement and (b) the one thing you consume.
4. **Identify your above-you neighbours — firm-side.** Name the managing-consultant / principal / partner on the engagement in firm vocabulary, mapped onto the AI-Workforce ladder (`ai-augmented-team-manager` L40 for people-manager scope; firm-practice leadership is not on the ladder — note it separately). For each that exists in your context, write the one-sentence hand-off ("I bring them X when Y").
5. **Identify your above-you neighbours — client-side.** Name the client-side owners the engagement hands off to at close: `ai-enablement-lead` L45 counterpart for multi-year execution; `ai-engineering-manager` L45 counterpart for engineering delivery; `senior-ai-governance-architect` L50 / `head-of-ai-governance` L60 / `chief-ai-officer` L70 for governance architecture / program / exec scope. If a counterpart does not exist on the client side, write "none; this work routes to …" and route it to whichever existing role has absorbed it (the CIO, the CTO, the CFO, legal, a shared services function). The gap itself is a finding.
6. **Identify your out-of-scope routes.** Name the client-side functions the engagement cannot touch: legal counsel, procurement, HR, IT identity, SecOps / DFIR. Note the named counterparts on the client side where known.
7. **Produce the diagram.** One page. Boxes for your role and the five neighbour layers (below-IC, sideways-peers, above-firm, above-client, out). Arrows with one-sentence labels. Any gaps ("the client has no enablement lead") explicitly marked. Keep it legible to someone who has never seen this engagement — a reviewer should be able to orient in under two minutes.
8. **Draft the deferral contract.** One page. Three sections:
   - **Section A — routing table.** Ten real asks you expect to receive during the engagement (make them specific; invented asks are fine, but make them the shape of real asks). For each: the ask, the routing destination (one of your diagram's neighbours or "mine"), and the one-sentence reason.
   - **Section B — the four-element handoff.** Pick three of the ten asks that route *away from you*. For each, write the clean handoff per Chapter 4: named destination, named artifact, named decision, named back-channel.
   - **Section C — the ambiguous 10%.** Pick one ask that is on the boundary. Write two paragraphs: the case for routing it to the neighbour and the case for owning it yourself. End with your call.

## Starter guidance

- Use the Chapter 1 neighbour table and the Chapter 4 routing rubric as scaffolding; do not copy them verbatim — the point is to replace the generic descriptions with your real counterparts.
- If your engagement has no formal role at one of the levels (e.g., no L45 enablement lead on the client side), write "none; this work routes to …" and route it to whichever existing role has absorbed it. The gap itself is a finding — bring it into the engagement's `mod-111` handover artifact.
- For independent / fractional-practice consultants (Umbrex / Catalant / GLG / Expert360), the "above-you firm-side" layer collapses — you are the engagement's partner. Note this explicitly and adjust Section B's back-channels accordingly.
- For the ten routing-table asks in Section A, draw from Chapter 4's example list and the Chapter 3 lifecycle. Asks shaped like "can we use this tool on this data?", "who should run this analysis?", "what does this DPA clause mean?", "when do we tell the client we're using AI?" are typical.
- Keep the diagram legible to someone who has never seen your engagement. Keep the deferral contract legible to a reviewer on your firm side (partner / principal) *and* to the engagement sponsor at the client.

## Acceptance criteria

The deliverables are complete when:

- Your own role is stated with a one-sentence justification against the Chapter 1 L30 definition, including any criterion that does not fit.
- All five neighbour layers (below-IC, sideways-peers, above-firm, above-client, out-of-scope) are named with the real people, teams, or firm roles that occupy them in your engagement context.
- Every neighbour has a one-sentence hand-off direction labelled on the arrow.
- Every absence is explicitly marked rather than silently omitted.
- The routing table carries ten real-shape asks, each with a destination and one-sentence reason.
- Three of those routed-away asks have a four-element handoff drafted (destination, artifact, decision, back-channel).
- One ambiguous ask carries a two-paragraph judgement write-up with an explicit call.
- The diagram fits on one page and is legible to an outside reviewer; the deferral contract fits on one page and is legible to both firm-side and client-side readers.

## Stretch goals

- Repeat the role-ladder exercise for the role you want to hold **two years from now** on both the AI-Workforce ladder and the firm-side consulting ladder (managing consultant / principal / partner). The diff is the first sketch of your career plan; `mod-112` returns to it.
- Walk the deferral contract past an actual engagement neighbour — the analyst, the applied-ai peer, the engagement principal, or the client sponsor — and capture the one correction you did not see on your own.
- If the engagement touches governance work, walk the contract past an AIGP-certified partner (legal, risk, or governance) at your firm or at the client, and note any disagreement for revisiting after `mod-108` and `mod-110`.
- For an independent-practice consultant: redo Section A as a ten-item **commissioning plan** that names every sub-contracted AI co-pilot or peer expert the engagement will rely on (via Umbrex / GLG / independent analyst marketplaces). This is `mod-110`'s depth read; a first draft here is fine.
