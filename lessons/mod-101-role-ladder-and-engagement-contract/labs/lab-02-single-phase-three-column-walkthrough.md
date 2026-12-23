# Lab 02 — Single-Phase Three-Column Walkthrough

**Duration:** 75 minutes.
**Prerequisites:** Chapter 3 of this module. Chapter 4 helpful for the deferral destinations. Exercise 02 is *not* a prerequisite — it spans all seven phases of an engagement; this lab drills *one* phase in depth so the frame becomes concrete.

## Objective

Walk the Chapter 3 three-column ownership frame — IC-shape / orchestrator-of-AI / deferred — through a **single** engagement phase in enough detail that every row in each column is tied to a specific artifact, a specific tool or peer, and a specific verification step. The outcome is a one-page phase-ownership sheet you can pin to an engagement wiki on the first day of the phase, plus a written AI-augmentation-tell watchlist you carry into the phase.

This lab is *orthogonal* to Exercise 02. Exercise 02 asks you to fill five columns (canonical / AI-layer / jagged-frontier / verification / honest-disclosure) across all seven phases; this lab asks you to fill the three Chapter 3 columns (IC-shape / orchestrator-of-AI / deferred) for one phase with enough artifact-level specificity that you could hand the sheet to your analyst on day one and they could operate from it. Think of it as an operational pre-flight checklist for the phase, not a crosswalk.

## Setup

Pick one of the three mental engagements below. Use the same engagement for every step in this lab.

- **Engagement A — strategy diagnostic (shape of `project-101`).** Six weeks for a mid-market insurer's CDO: "Where should we invest in AI across claims, underwriting, and customer service over the next 18 months?" Team: you (L30), one analyst (L20), engagement principal. No prototype in scope.
- **Engagement B — governance-advisory sprint (shape of `project-102`).** Four weeks for a Fortune-500 bank's CAIO: "Is our current AI-use posture consistent with NIST AI RMF and the pending EU AI Act obligations, and where are the gaps?" Team: you (L30), one governance analyst (L15), engagement principal.
- **Engagement C — transformation roadmap (shape of `project-103`).** Ten weeks for a regional retailer's COO: "What does a credible 18-month AI operating model look like for merchandising, store operations, and customer service?" Team: you (L30), one analyst (L20), one applied-ai peer (L30), engagement principal. Prototype in scope.

Pick one of these seven Chapter 3 phases to walk in this lab. Choose the phase that is **hardest on your chosen engagement** — the one where you are least sure what belongs in which column.

- Scoping
- Research
- Analysis
- Synthesis
- Deliverable
- Workshop (skip if your engagement does not include one)
- Handover

Materials you need open before you start:

- Chapter 3 of this module (the phase section for your chosen phase).
- Chapter 4 of this module (for the deferred-column destinations).
- A blank three-column template (Step 1).

## Steps

### Step 1 — Draft the blank template (5 min)

Open a fresh page. Lay it out as a three-column table with a short header and the following structure:

```
Engagement: A / B / C — <one-line summary>
Phase: <phase name>
Date / version: v0.1 YYYY-MM-DD, <your name>

| IC-shape (you personally)           | Orchestrator-of-AI (you commission + verify)      | Deferred (you route, you do not do)    |
|-------------------------------------|---------------------------------------------------|----------------------------------------|
| Artifact — one line, concrete       | Artifact — tool + trust level + reviewer          | Destination — one of Ch4's roles + why |
| ...                                 | ...                                               | ...                                    |

AI-augmentation tells to watch (3–5 bullets):
- ...
```

### Step 2 — Fill the IC-shape column (15 min)

For the phase you chose, read the phase's "IC-shape work" paragraph in Chapter 3 and list every artifact it names. For *each* artifact, add one concrete-engagement sentence:

- **What** the artifact is on this engagement — not "SCQA" but "the SCQA opener for the week-four steering memo to the CDO."
- **Why it is IC-shape** on this engagement — not "judgement" but "the sequencing of the claims-vs-underwriting-vs-customer-service recommendation depends on the sponsor's prior comments at kickoff, which no model has access to."

Aim for 4–7 artifacts. If your list is shorter than four, you are probably hiding IC-shape work inside the orchestrator column; if it is longer than seven, you are probably absorbing work that should be deferred. Revisit.

### Step 3 — Fill the orchestrator-of-AI column (15 min)

For each item in Chapter 3's "Orchestrator-of-AI work" paragraph for your phase, write a row with three sub-fields separated by `—`:

- **Artifact** — what the AI produces (e.g., "three candidate storyline alternatives").
- **Tool + trust level** — which tool (Claude / ChatGPT / Gemini / Perplexity Deep Research / Gemini Deep Research / Claude Research / NotebookLM / Cursor / Claude Code / Copilot) at which trust level (draft-only / draft-then-verify / co-produce). Use the Chapter 2 vocabulary.
- **Reviewer** — the named human who checks the artifact before it leaves the orchestrator column for the deliverable. If "the reviewer is me," note that; if "the reviewer is the analyst," note that; if the reviewer is unnamed, the row is incomplete.

Aim for 3–6 rows. Every row's reviewer must be a named human — not "the team," not "AI reviewer." If a row has no named reviewer, it is not yet an orchestrated artifact; it is an AI draft waiting to become a problem. Fix the row by naming the reviewer.

### Step 4 — Fill the deferred column (15 min)

For each item in Chapter 3's "Deferred work" paragraph for your phase, add a row with two sub-fields:

- **Destination** — one of the Chapter 4 roles (down / sideways / up-firm / up-client / out), with the specific role on this engagement (if your engagement has no L45 enablement lead on the client side, write "none; routes to <CIO / CTO / CFO / shared-services function>" — the absence is itself a finding).
- **Why** — one sentence tying the deferral to the Chapter 4 rubric.

Aim for 2–4 rows. If the column is empty, re-read Chapter 3's example table and the chapter's explicit warning: "an empty 'deferred' column in a phase of this scope is almost always a miss." A one-person engagement is the only case where the deferred column can be short, and even there the destinations should be named — you *do* defer, you just defer to future-you or external help.

### Step 5 — Write the AI-augmentation-tell watchlist (10 min)

Read the phase's "AI-augmentation tells to watch" paragraph in Chapter 3. Pick the three tells most relevant to your chosen engagement — not the three the chapter emphasises, the three *you* are most likely to miss on *this* engagement.

For each tell, write one sentence:

- **What you will see** — the specific symptom in an engagement artifact (e.g., "a recent-numbers claim in a slide whose footnote cites 'Gemini Deep Research run on 2026-02-14' and nothing else").
- **What you will do** — the one concrete verification move from Chapter 3 or `mod-109` that defeats the tell (e.g., "primary-source open on screen during review; if the primary source cannot be located, the claim is removed from the slide").

### Step 6 — Pressure-test with the "empty column" check (5 min)

Final pass. Ask three questions, in order:

1. **Is the IC-shape column shorter than four rows?** If yes, you are probably hiding IC-shape work in the orchestrator column. Which judgement call have you handed to a model that is actually yours? Add the row.
2. **Does every orchestrator-of-AI row name a human reviewer?** If not, which row's AI draft has nobody checking it? Add the reviewer or move the row to deferred.
3. **Is the deferred column empty?** If yes, which piece of IC-craft, peer-craft, or client-side function have you silently absorbed? Add the row.

Record the answers in a short "pressure-test" note at the bottom of the sheet. If all three answers are "no change needed," note that explicitly — it is unusual on a first draft and worth flagging to a reviewer.

### Step 7 — Capture the one-page artifact (10 min)

Clean the sheet so it fits on one page. Add the change-log entry (`v0.1 YYYY-MM-DD <your name>, phase <phase>, engagement <A / B / C>`). Walk it — if possible — past the engagement principal or a peer who has run the phase before. Capture one correction they offer; mark it as `v0.2`.

## Expected output

A single-page three-column phase-ownership sheet for one phase of one engagement, plus a short AI-augmentation-tell watchlist. Example skeleton (abbreviated):

```
Engagement: A — six-week AI-investment diagnostic, mid-market insurer, CDO sponsor
Phase: Analysis
Date / version: v0.1 2026-12-23, <your name>

| IC-shape                                | Orchestrator-of-AI                                             | Deferred                                      |
|-----------------------------------------|----------------------------------------------------------------|-----------------------------------------------|
| Working hypothesis per workstream       | Claims-sizing model — Claude Code + analyst, draft-then-verify | Deep SQL over claims DB — L20 analyst         |
| Driver tree with MECE check             | Interview thematic coding — NotebookLM, draft-then-verify;     | Engineered red-team on vendor rig — flag as   |
|                                         | reviewer: me                                                   | gap; no `ai-risk-engineer` staffed            |
| 80/20 call on which branches get depth  | ...                                                            | ...                                           |
| Honest reading when analysis disconfirms| ...                                                            |                                               |
| sponsor's working view                  |                                                                |                                               |

AI-augmentation tells to watch:
- A number in a pivot that nobody has traced end-to-end → pull the raw source open on screen before deck entry.
- An interview theme with no raw quote → hunt the quote in the NotebookLM corpus; if there is no quote, the theme is cut.
- An AI-drafted sensitivity table that cannot be re-run → analyst re-runs it from the notebook before week-three steering.

Pressure test: IC-shape has 5 rows (ok); every orchestrator row has a reviewer; deferred has two rows and one gap flagged. v0.1 ready for principal review.
```

## Checkpoint

You have passed the lab when all of the following are true:

- The sheet names *one* engagement and *one* phase.
- The IC-shape column has 4–7 concrete-artifact rows, each tied to the specific engagement (not generic Chapter 3 wording).
- Every orchestrator-of-AI row names a tool, a trust level, and a named human reviewer.
- The deferred column has at least one row with a Chapter 4 destination, or explicitly marks a gap where no counterpart exists.
- The AI-augmentation-tell watchlist has three tells, each with a "what you will see" symptom and a "what you will do" verification move.
- The pressure-test note is present with answers to all three empty-column questions.
- The whole artifact fits on one page with a change-log entry.

If you want to stretch: repeat the lab for a *second* phase (for example, if you drilled Analysis first, now drill Handover). The two sheets together are the start of the Exercise 02 crosswalk.
