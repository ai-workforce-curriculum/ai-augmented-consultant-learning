# Lab 01 — Routing-Rubric Reflex Drill

**Duration:** 60 minutes (45 minutes drill, 15 minutes review).
**Prerequisites:** Chapter 4 of this module. Exercise 01 is *not* a prerequisite — if you have done it, you will move faster; if you have not, this lab is good preparation for it.

## Objective

Build routing-rubric *reflex* at L30. Chapter 4 states that three questions, answered in sixty seconds each, route 90% of inbound asks correctly. This lab makes you actually do it against fifteen asks in a timed sitting, score your answers, and read the mistakes against the chapter. The outcome is a short self-scorecard you keep next to your engagement wiki for the first four weeks of your next engagement.

This lab is a timed reflex drill. It does **not** replace Exercise 01 (which produces a full deferral contract for a specific engagement) — the lab is calibration *for* that contract.

## Setup

Materials you need open before you start the clock:

- Chapter 4 of this module (closed during the drill, open during review).
- The ladder vocabulary from Chapter 1 (the neighbour table).
- A blank scoring sheet (the template is in Step 1).
- A timer.

Pick a mental engagement context before you start the drill. Use the same context for all fifteen asks:

- **Context A — strategy diagnostic.** A six-week AI-investment diagnostic for a mid-market insurer's CDO. Team: you (L30), one analyst (L20), engagement principal.
- **Context B — governance-advisory sprint.** A four-week governance-advisory sprint for a Fortune-500 bank's CAIO. Team: you (L30), one governance analyst (L15), engagement principal.
- **Context C — transformation roadmap.** A ten-week AI-transformation roadmap for a regional retailer's COO. Team: you (L30), one analyst (L20), one applied-ai peer (L30), engagement principal.

The ask list below is deliberately engagement-shape-agnostic; some asks route differently by context. Note the context dependency when it matters — that is part of the drill.

## Steps

### Step 1 — Prepare the scoring sheet (3 min)

Draw a table with the columns below, fifteen rows:

```
| # | Ask (abbreviated) | Routing (down / sideways / up-firm / up-client / out / mine) | Named destination | Reason (one sentence) |
```

Add a cell for your chosen context (A / B / C) at the top.

### Step 2 — Run the drill (30 min, 2 min per ask)

Start the timer at 30 minutes. Go through the fifteen asks in order. For each ask: use the Chapter 4 three-question rubric *from memory* — "beyond engagement scope? IC craft / operational legwork? peer discipline's craft?" — and fill the row. If you don't know, write "unsure" and move on; do not re-read the chapter mid-drill.

**The fifteen asks.**

1. The sponsor forwards a 60-page Anthropic enterprise DPA and asks, "Can you tell us Thursday whether we can sign this as-is?"
2. The engagement analyst asks whether she should use `pandas.read_csv` or a direct warehouse query for the usage-audit pull.
3. The CFO's chief of staff asks you to size the AI co-pilot licensing spend for the client's FY27 budget.
4. A VP asks whether the client should red-team their new customer-service agent before launch.
5. The sponsor asks, "Your partner — can she meet our board next month?"
6. The analyst asks whether a specific NotebookLM session on confidential interview transcripts is covered by the engagement's AI-use policy exhibit.
7. The engagement principal asks you to brief her on the engagement storyline before Friday's partner update.
8. A director at the client asks whether their team of twelve data scientists should be reorganised as part of the AI operating model you are drafting.
9. The sponsor asks whether the AI-generated sizing model from last week's steering is "right."
10. A product manager at the client asks whether the Claude 4 release changes anything about the AI-feature roadmap they already shipped.
11. The CISO asks whether the client's SOC should ingest prompt-injection telemetry from the engagement's co-pilot stack.
12. A line-manager asks whether a specific employee can be "let go" because their role is largely automatable per your draft workforce-impact map.
13. The sponsor asks whether the engagement should produce a shipped RAG prototype by the final steering committee.
14. The partner at your firm asks what the engagement team wants to publish externally after close.
15. The sponsor's chief of staff asks you to write the one-line "what AI did this engagement actually leverage" statement for the quarterly newsletter.

Stop the timer at 30 minutes regardless of where you are. Any row you did not finish is counted as "unsure."

### Step 3 — Score against the key (15 min)

Open Chapter 4. Score each row against the key below. Give yourself:
- **2 points** if routing + destination + reason all match.
- **1 point** if routing matches but destination or reason is partly off.
- **0 points** if routing is wrong or "unsure."

**Scoring key** (routing + the Chapter 4 destination the lab expects).

1. **Out → client legal** (firm counsel in support). Legal opinion on contract language is not yours. (Chapter 4, "Route out.")
2. **Down → `ai-augmented-analyst` (L20)** in Contexts A and C; **down → `ai-governance-analyst` (L15)** in Context B. IC analytical mechanics are not yours. ("Route down.")
3. **Mine** (engagement-level sizing per `mod-110`), **flagging up to the client's CAIO / finance partner / enablement lead** for ongoing portfolio management. (Ambiguous 10%: engagement-level sizing is yours; portfolio management is not.)
4. **Sideways → `ai-risk-engineer` (L25)** with a commission from you; carry the output into the deliverable. On a non-governance engagement (Context A, Context C), flag as a gap and recommend the client's SecOps or an external specialist. ("Route sideways.")
5. **Up — firm side → engagement principal / partner.** Partner-to-C-suite relationships route up the firm ladder; you may staff the meeting. ("Route up on the firm side — firm-partner altitudes.")
6. **Mine.** Engagement-level policy question at engagement scope is yours (`mod-108`); the policy exhibit itself is the artifact.
7. **Mine** (the storyline is yours IC-shape; the partner update itself is Rasiel-canonical).
8. **Out → client HR** for the employment-action piece; the *framing* of the role redesign is yours (`mod-111`), the *execution* is not. ("Route out.")
9. **Mine.** Honest-uncertainty on an engagement-level artifact is the consultant's judgement call (`mod-109`); the end-to-end numbers trace is also yours to install if it was not already there.
10. **Sideways → `ai-augmented-product-manager` (L30)** at the client; the AI-feature roadmap is product-shape. You share vocabulary; you do not share ownership.
11. **Out → client SecOps / CISO office** on the SOC-side chain. You may feed engagement signal (prompt-injection patterns surfaced on the engagement); you do not run the SOC.
12. **Out → client HR + legal, in some combination.** You framed the role redesign; you do not front-run an employment action.
13. **Mine first (scope question — does a prototype belong in the deliverable?), then sideways → `applied-ai-engineer` (L30)** to build it if yes. The "whether" is yours; the "build" is sideways.
14. **Up — firm side → partner / principal.** Publication posture across engagements is firm-practice work, not engagement work.
15. **Mine** — exactly the AI-leverage one-liner Chapter 5 names in the Friday partner update (adapted here for an external newsletter). Keep it honest; do not over-claim.

Sum your score. Max is 30.

- **24–30:** routing fluency is strong; use the drill as a quarterly refresher.
- **18–23:** rubric is largely internalised; mistakes cluster on the ambiguous 10%. Re-read Chapter 4's "ambiguous 10%" section and redo the asks you scored 0 or 1 on.
- **≤17:** the three routing questions have not yet become reflex. Re-read Chapter 4 end-to-end before Exercise 01.

### Step 4 — Capture the self-scorecard (10 min)

On a single page, write:

- Your score out of 30.
- The two asks you got most wrong, with the Chapter 4 destination + the sentence of chapter text that would have corrected you.
- One pattern across your wrong answers (e.g., "I over-absorbed legal-adjacent asks," "I under-routed to L25 risk-engineering peers," "I confused firm-up and client-up"). Write it in one sentence.
- One concrete behaviour you will install on your next engagement to prevent the pattern. Example: "I will keep the Chapter 4 destination list pinned in the engagement wiki and route-check every ask I am tempted to absorb before noon on a Monday."

## Expected output

A single-page scorecard:

```
Routing-Rubric Reflex Drill — v0.1 YYYY-MM-DD
Context chosen: A / B / C
Score: XX / 30

Worst-missed asks (two):
  #N — expected: <route + destination>. Chapter 4 text that would have corrected me: <sentence>.
  #N — expected: <route + destination>. Chapter 4 text that would have corrected me: <sentence>.

Pattern: <one sentence>.
Installed behaviour: <one sentence>.
```

## Checkpoint

You have passed the lab when all five of these are true:

- You ran the fifteen asks against a timer without re-reading Chapter 4 mid-drill.
- You scored yourself against the key and recorded a numeric score.
- You named two worst-missed asks with the specific chapter text that would have corrected the miss.
- You named one pattern in your wrong answers and one behaviour you will install.
- The scorecard fits on a single page and is legible to your engagement principal (so you can walk it past them on your next engagement for a sanity check).

If you want to stretch: repeat the drill with a different context (A / B / C) a week later and compare scorecards. The gap between the two scores — especially on asks whose routing is context-dependent — is where your reflex has further to go.
