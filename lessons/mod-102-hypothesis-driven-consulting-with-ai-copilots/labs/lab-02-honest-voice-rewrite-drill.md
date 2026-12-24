# Lab 02 — Honest-Voice Rewrite Drill on a Pre-Supplied SCQA

**Duration:** 60 minutes (10 minutes read, 40 minutes rewrite, 10 minutes review).
**Prerequisites:** Chapter 2 of this module. Exercise 02 is *not* a prerequisite — if you have done it, you will move faster; if you have not, this lab is good calibration for it.

## Objective

Build the reflex Chapter 2 asks for: catching the three AI-draft failure modes — **confidence inflation**, **voice homogenisation**, and **disconfirming-evidence erasure** — in an SCQA paragraph that has already been drafted for you, then running the three honest-voice rewrite passes (qualifiers; your voice; verbs that own the disconfirming evidence) against a clock. The outcome is a rewritten SCQA plus a sentence-by-sentence change log that shows which specific words changed and why.

This lab is **not** Exercise 02. Exercise 02 asks you to run the full three-draft prompt against a real deliverable and to pick a draft against the four Chapter 2 criteria; this lab short-circuits the drafting steps so the drill is specifically on the *rewrite* — the chapter's slowest, most non-delegable move — and surfaces whether your honest-voice reflex catches the three failure modes without the model's help.

You will not use an AI co-pilot during this lab. The draft below is already in the shape an AI co-pilot would plausibly produce; your job is to diagnose it, rewrite it, and log every change.

## Setup

Materials you need open before you start:

- Chapter 2 of this module (closed during the rewrite; open during Step 2 diagnosis and Step 6 review).
- The provided engagement context and AI-drafted SCQA (Step 1).
- A blank rewrite-log template (Step 3).
- A timer.

## Steps

### Step 1 — Read the engagement context and the AI draft (10 min)

Read the context and the draft below. Read them twice. Do **not** start rewriting yet.

**Engagement context.** A Fortune-500 US health insurer's Chief Operating Officer has asked whether the company should fund a 12-month, multi-market rollout of an AI-assisted prior-authorisation review tool. You are a level-30 consultant two weeks into a six-week diagnostic. The deliverable is a one-page pre-read for a steering committee chaired by the COO on Thursday; the audience includes the Chief Medical Officer (a physician with limited AI exposure) and the CFO (numbers-first; last year signed off on two AI pilots that stalled). The decision the deliverable supports is a Go / Scope / Defer call at Thursday's steering.

**Governing thought (held by you).** The client should scope the rollout to two markets (the two highest prior-authorisation volume, cleanest claims-coding data) for a 12-month phased rollout rather than funding a full multi-market deployment now, and should condition expansion on month-six audit-pass rate and clinician-override-rate thresholds.

**Top-3 supporting evidence.** (i) Two peer-published AI-prior-auth pilots (regional Blues plans) reported 18–24% administrative-cost reduction with no measurable rise in denied-care appeals in the pilot window. (ii) The client's own historical prior-authorisation audit data shows 34% of current manual decisions take >5 business days, with the longest tail in the two markets being considered for phase one. (iii) Four of six medical directors interviewed independently flagged prior-auth review as the single most time-consuming non-clinical work in their week.

**Top-2 disconfirming evidence.** (i) The two peer-published pilots used a single-market, single-line-of-business rollout; multi-market multi-LOB rollouts at comparable insurers have no published outcomes and at least one has quietly been paused per reference-call notes. (ii) The client's claims-coding completeness varies by market — two markets are at >95% completeness, three are at 70–85%, one is at 60% — and the AI tool's reference implementation assumes >90% completeness as a floor.

**AI-drafted SCQA (what to rewrite).**

> *"The health insurance industry is undergoing a rapid transformation as leading payers deploy AI-assisted prior-authorisation review tools to streamline administrative workflows and improve member experience (Situation). Peer organisations have reported strong results from these deployments, with industry-leading plans achieving material cost reductions and operational efficiencies, raising the strategic imperative for {Client} to move decisively (Complication). Should {Client} invest in AI-assisted prior-authorisation review, and at what scale (Question)? We recommend a comprehensive 12-month multi-market rollout of AI-assisted prior-authorisation review, leveraging the technology's proven impact to drive significant administrative-cost reduction and position {Client} as a leader in AI-enabled utilisation management (Answer)."*

This paragraph is the lab's fixture. It has the three failure modes baked in on purpose. You are going to diagnose them, then rewrite.

### Step 2 — Diagnose the three failure modes (5 min, open-book)

With Chapter 2 open, write a short diagnosis — one bullet per failure mode — identifying *where in the paragraph* the failure sits and *which fact from the evidence block* reveals it. Use the chapter's own vocabulary.

Diagnosis template (3 bullets):

```
Confidence inflation — sentence: "<quote>". The model's qualifier-sanding shows up because: <reason>.
Voice homogenisation — sentence(s): "<quote>". The register drift toward the corporate consensus voice shows up because: <reason>.
Disconfirming-evidence erasure — missing fact(s): <which of the two disconfirming facts is absent, and where it should sit in the Complication>.
```

### Step 3 — Prepare the rewrite log (2 min)

Open a blank log with four columns:

```
| Pass | Sentence (before) | Sentence (after) | Reason |
```

Rows will accumulate over the next three passes. Keep the original paragraph visible for reference.

### Step 4 — Rewrite pass 1: reintroduce qualifiers (10 min)

Close Chapter 2. Start the timer at 10 minutes. Walk the AI draft sentence by sentence. Wherever the paragraph is making a claim at a confidence level the evidence does not support, reintroduce the honest qualifier that belongs: *"on current data"*, *"based on interviews with four of six medical directors"*, *"in the two markets with >95% claims-coding completeness"*, *"contingent on claims-coding remediation in the remaining four markets"*, *"subject to validation in a pilot"*. Log every re-introduction.

Hard rule: if a sentence reads worse after you add the qualifier, the sentence was over-claimed. The fix is the qualifier, not removing it.

### Step 5 — Rewrite pass 2: your voice (15 min)

Read the pass-1 paragraph aloud. Wherever it sounds like a McKinsey report or a vendor brochure and not like you briefing a COO and CMO at 7 am, rewrite the sentence. Target the specific symptoms the chapter names:

- Abstract nouns ("transformation", "imperative", "operational efficiencies") → specifics the audience will recognise ("18–24% administrative-cost reduction in two peer pilots", "prior-authorisation decisions currently taking > 5 business days 34% of the time").
- Hedged noun phrases ("leveraging the technology's proven impact") → verbs that commit ("sequencing the rollout to the two highest-volume markets with claims-coding completeness > 95%").
- Generalities about the industry → statements about *this* client.

Log every change with the specific quality you were going for (e.g., "replaced 'industry-leading plans' with 'two regional Blues plans' — named, auditable, physician-audience legible").

### Step 6 — Rewrite pass 3: name disconfirming evidence with a verb (10 min)

Walk the Complication beat specifically. The two disconfirming facts from the evidence block — multi-market multi-LOB pilots have no published outcomes (and at least one was paused); claims-coding completeness varies by market from 60% to >95% — must be at the pivot, named with verbs that own an implication, not noun phrases that hide the fact.

Weakest: *"despite data variation across markets, ..."* — noun phrase, decorative.
Stronger: *"because claims-coding completeness is below the 90% implementation floor in four of six markets, we scope phase one to the two markets at >95% completeness and condition market-three-through-six on remediation milestones."*

The Complication's verbs are what make the C → A pivot a real pivot. The Chapter 2 test: if you delete the Complication sentence, does the Answer still follow from the Situation? If yes, the Complication is decorative — rewrite until the answer is no.

Log each change.

### Step 7 — Cross-check against the governing thought and sanity-check (8 min)

Read the final Answer sentence. Does it match the governing thought held by you at the top of the lab — "scope to two markets, 12-month phased, condition expansion on month-six audit-pass rate and clinician-override-rate thresholds"? If not, one of two things is true:

- Your rewrite drifted. Fix the Answer.
- The pass-2 and pass-3 rewrites surfaced a reason to update the governing thought. If so, note it explicitly — this is Chapter 5's "end-of-day update the governing thought" move happening in miniature.

Then read the final paragraph aloud against the audience: *CMO (physician, limited AI exposure) + CFO (numbers-first, two stalled pilots in his history)*. Would both read it in their voice and believe it? Note any remaining audience-register concern.

## Expected output

A rewritten SCQA (one paragraph, under 180 words), plus the rewrite log (one page). Skeleton of the artifact:

```
Honest-Voice Rewrite Drill — v0.1 YYYY-MM-DD

Diagnosis (3 bullets): <confidence inflation / voice homogenisation / disconfirming-evidence erasure>.

Rewrite log (one row per change, across passes 1 / 2 / 3):
| Pass | Before | After | Reason |

Final SCQA (< 180 words, S / C / Q / A beats visible):

Governing-thought cross-check: matches / updated (note) / Answer rewritten (note).
Audience-register note: 1–2 sentences on CMO + CFO read.
```

## Checkpoint

You have passed the lab when all of the following are true:

- The diagnosis names all three failure modes with a specific sentence or missing-fact citation from the fixture paragraph.
- The rewrite log has entries for passes 1, 2, and 3, each with a *before* quote, an *after* quote, and a *reason* tied to Chapter 2 vocabulary.
- The final SCQA has distinct S / C / Q / A beats, contains both disconfirming facts (claims-coding completeness variation and the multi-market-multi-LOB-pilot absence) in the Complication named with verbs that own an implication, states confidence honestly (qualifiers intact), and matches the stated governing thought — or you noted the governing-thought update explicitly.
- The final paragraph is under ~180 words.
- The audience-register note names at least one specific CMO or CFO-side read.

If you want to stretch: hand the fixture draft and your rewrite to a peer and ask them to score your rewrite against the four Chapter 2 criteria (pivot really pivots, disconfirming evidence in the Complication, confidence matches evidence, audience register fits). Capture the one criterion they score you lowest on; the pattern across drills is where your rewrite reflex has the furthest to go. The paired workout with Exercise 02 is: do this lab first to build reflex on a fixture, then run Exercise 02 on a live deliverable where you also have to do the drafting work.
