# Lab 03 — Daily Cadence Dry Run on a Simulated Engagement Day

**Duration:** 75 minutes.
**Prerequisites:** Chapter 5 of this module. Chapters 1, 2, and 3 are helpful (the day's artifacts touch the governing thought, the SCQA Answer, and the pre-wiring). None of the exercises are prerequisites — the module's exercises cover Chapters 1–4 but not Chapter 5; this lab is the hands-on practice for the daily-cadence ritual.

## Objective

Walk a single simulated engagement day through the Chapter 5 three-touchpoint ritual — **morning hypothesis review**, **afternoon write-up**, **end-of-day sanity check** — with the AI co-pilot in its bounded roles at each beat (narrow sceptic / drafting assistant / client-voice reader). The outcome is three dated artifacts in a workspace you can keep: the morning sceptic output with your "kept / discarded" note, the rewritten afternoon findings paragraph with source provenance, and the end-of-day client-voice prompt output with your judgement (on-axis / drift / reframe). The lab is a dry run; the point is to operate the cadence once, in compressed time, before you install it on an engagement.

This lab is **not** an exercise. It compresses one full engagement day's three touchpoints into 75 minutes using a pre-supplied fixture, so you walk the ritual's shape end-to-end — the bounded roles, the fresh-session hygiene, the artifact trail that the daily cadence writes into the sign-off chain — without needing a live engagement running yet. Install the pattern here; run it on your next engagement for real.

## Setup

Materials you need open before you start:

- Chapter 5 of this module (closed during the three touchpoints; open during Step 6 review).
- Access to one AI co-pilot (two is a stretch goal — one for morning and afternoon, a second for end-of-day, so the client-voice prompt runs on a fresh session with no context from the morning).
- The pre-supplied fixture (Step 1) — simulated engagement context, governing thought, pre-wiring summary, previous-day's findings paragraph, today's "notes from the day."
- A workspace file for today's three artifacts (Step 2).

The lab is designed to run straight through if you have 75 minutes. If you need to split it, split between the morning touchpoint (Steps 3) and the afternoon touchpoint (Step 4) — do not split within a touchpoint.

## Steps

### Step 1 — Read the fixture (10 min)

The simulated engagement: a six-week AI-investment diagnostic for a mid-market insurer's CDO (the shape of Chapter 1 and Chapter 5's running example, in the insurance sector rather than retail). It is Wednesday of week three; the pilot-decision deliverable is due in week six.

**Client's one-sentence problem statement** (from the engagement charter): *"Where should we invest in AI across claims, underwriting, and customer service over the next 18 months, and what should the first pilot be?"*

**Governing thought (as of yesterday evening):** *"The client should fund a single pilot in claims triage (highest volume, cleanest adjudicator-coded data), scope underwriting-adjacent AI to a feasibility study only, and defer customer-service AI to a 2026 planning cycle; the pilot should be run with a named client owner, a 60-day review cadence, and a stated expansion gate."*

**Pre-wiring summary (abbreviated — H, H', one line each; and two load-bearing signals per list).**

- **H:** AI-assisted claims-triage will produce ≥ 15% cycle-time reduction on the top-volume claim types within six months, measurable from the pilot-market dataset.
- **H':** The 15% is achievable in peers but not in this client, because the adjudicator-coding taxonomy drifted across three recent policy-admin platform migrations and no one owns reconciling the drift.
- **H+ #1:** Back-test MAPE-equivalent on cycle-time prediction improves ≥ 10% over current manual triage on the top-claim-type subset. *Source:* AI-generated Python back-test. *Threshold:* ≥ 10%; verified end-to-end.
- **H+ #2:** Four of six claims directors interviewed can name specific claim-type categories where triage currently fails in predictable ways. *Source:* director interviews. *Threshold:* ≥ 4 of 6.
- **H− #1:** Peer-benchmarks for AI-claims-triage cluster at 15–20% only when the adjudicator-coding taxonomy is stable; cases with mid-cycle taxonomy drift cluster at 0–8% or report failure. *Source:* research sweep. *Threshold:* pattern across ≥ 3 independent cases.
- **H− #2:** Claims directors describe cycle-time variance as *stochastic (loss-type driven, unpredictable)* rather than *systematic (triage-queue driven, model-tractable)*. *Source:* interviews. *Threshold:* ≥ 3 of 6 describe it this way.
- **H' #1:** The taxonomy drift is empirically present: running the back-test with and without the pre-2024 taxonomy slice reduces performance by > 50%. *Source:* back-test. *Threshold:* > 50% performance drop.
- **H' #2:** The client's own data engineers independently flag taxonomy reconciliation as the primary blocker when asked without leading. *Source:* data-engineering interviews. *Threshold:* ≥ 2 of 3 data-engineers flag it unprompted.

**Yesterday's (Tuesday's) findings paragraph:**

> *"Tuesday update. Back-test completed on the top-claim-type subset: cycle-time prediction improved 11.4% over the current manual-triage baseline, clearing H+#1's 10% threshold but below the 15% peer benchmark the memo currently cites. Directors 1–3 interviewed; two described the triage gap as 'queue-side' (systematic, model-tractable), one as 'loss-type' (stochastic, less tractable), giving a 2-of-3 reading on H+#2 and a 1-of-3 reading on H−#2 — both still inconclusive. Research sweep partial: three peer cases pulled but only one has published cycle-time outcomes. Net on the governing thought: the 15% cycle-time target in the current SCQA Answer should drop to a 10–15% range pending Wednesday's director interviews and the taxonomy-sensitivity back-test variant. Open question for Wednesday: adjudicator-taxonomy drift severity."*

**Today's (Wednesday's) raw notes** (what you will use in the afternoon write-up):

- Director interviews 4 and 5 completed. Director 4 described the gap as *queue-side (systematic)* with one specific named claim type (property-damage water losses) where the queue currently mis-prioritises; director 5 described the gap as *loss-type (stochastic)*, specifically citing catastrophic-event weeks and the way reserving changes shift triage priorities. H+#2 now reads 3-of-5 queue-side; H−#2 reads 2-of-5 loss-type. Director 6 reschedules to Thursday.
- Taxonomy-sensitivity back-test completed: running the back-test with and without the pre-2024 taxonomy slice reduces performance from 11.4% to 4.8% — a 58% drop. H'#1 fires.
- Research sweep update: two more peer cases pulled; one is from a carrier with a stable taxonomy, reports 18%; the other is from a carrier that went through a policy-admin migration, reports 6% and was paused. H−#1's "pattern across ≥ 3 cases" is at 2 of 3 directional, still inconclusive but drifting toward fire.
- Data-engineering conversation with the client's head of data-engineering: unprompted, they named "the 2022–2023 policy-admin migration left the adjudicator-coding taxonomy inconsistent across markets and no one has owned reconciling it" as the primary blocker for any claims-analytics work. H'#2 partially fires (1 of 3; two data-engineers left to speak with).

### Step 2 — Open a workspace file for today's artifacts (2 min)

Create a single file (or document) with three empty sections, each headed by the time of the touchpoint. You will fill them in order:

```
Engagement: AI-investment diagnostic, mid-market insurer, CDO
Day: Wednesday, week 3 — v0.1 YYYY-MM-DD, <your name>

--- 08:30 Morning hypothesis review ---
<will be filled in Step 3>

--- 15:30 Afternoon write-up ---
<will be filled in Step 4>

--- 16:00 End-of-day sanity check ---
<will be filled in Step 5>
```

The file is the artifact the lab is asking you to produce. It is also the shape of the daily workspace file you will keep on a real engagement.

### Step 3 — Morning hypothesis review (15 min)

Follow Chapter 5's morning protocol.

- **Read yesterday's findings paragraph aloud.** Note any evidence that should move the governing thought today. (It is written down above; do not skip reading it.)
- **Write today's working hypotheses and plan** in the workspace, in two short lines: *(a)* the governing thought as it stands this morning (updated if evidence yesterday moved it; otherwise copied verbatim), and *(b)* the day's three to five planned analyses in bullet form (which signals will fire or not fire by end of day, who runs each, what would make you update the governing thought).
- **Open a fresh AI co-pilot session** (new chat, no prior context). Paste in: the governing thought, the H and H' one-liners, the H+ / H− / H' signals (the pre-wiring summary), today's plan, and yesterday's findings paragraph. Run the narrow-sceptic prompt from Chapter 5:

  ```
  Attack ONE thing: given the governing thought and today's plan, what is
  the single weakest link that would make today's work worthless if it
  broke? Name it, and name what evidence would catch it today.

  Hard constraint: ONE link, not a list. If you cannot pick one, say so
  and explain why.
  ```

- **Read the model's response.** If the response is a list rather than one link, push back once: *"Pick one. The point is prioritisation."* Do not accept a list.
- **In the workspace, record:** the model's one-link critique in a block quote; one line of your judgement (*"kept"* — what you will do about it today, or *"discarded"* — one sentence of reasoning), and your initials. If you kept it, add one bullet to today's plan — the specific analysis that would catch the weak link.
- **Cap at 15 minutes.** The morning is not the place for a new tree; it is the place to commit the frame for the day.

### Step 4 — Afternoon write-up (25 min)

Follow Chapter 5's afternoon protocol.

- **Open a drafting-assistant session.** This can be the same session as the morning sceptic if you prefer, or a new one; the chapter does not require freshness here (the model is drafting, not critiquing).
- **Paste the day's raw notes** (from the Step 1 fixture) and yesterday's findings paragraph. Ask the model to draft tomorrow's version of the findings paragraph: one paragraph, under 150 words, including what the day's evidence added, whether the evidence pushes the governing thought in any direction (toward / away / sideways with a new sub-question), and the open questions for tomorrow. Register: internal engagement-team memo, not client-facing.
- **Read the first draft.** Expect fluent prose; expect sanded qualifiers; expect the governing-thought update to be hedged or absent. Do not accept the draft as-is.
- **Rewrite in your voice over 15 minutes.** Walk the Chapter 2 rewrite loop in miniature:
  1. Reintroduce qualifiers the model sanded off (*"on a 58% performance drop"* vs. *"significantly reduces performance"*).
  2. Replace noun phrases with verbs that commit (*"the taxonomy drift is the primary blocker"* → *"taxonomy drift reduces back-test performance by 58%; the recommendation gates expansion on a reconciliation milestone"*).
  3. Cite source provenance on each load-bearing claim (interview number; back-test variant name; data-engineering conversation date).
  4. Name an update to the governing thought *explicitly* if the day's evidence moved it. In this fixture, H'#1 fires (>50% performance drop) and the data-engineering conversation partially fires H'#2 — the governing thought almost certainly needs a sentence of update ("the recommendation now gates the pilot on a committed taxonomy-reconciliation owner and milestone").
- **In the workspace, record:** the rewritten paragraph; one bullet per source citation (interview 4 transcript, interview 5 transcript, back-test variant notebook, data-engineering conversation note); your initials.
- **Non-negotiable:** the write-up is done *before* Step 5. Do not run the client-voice prompt before the paragraph is written. Reversing the order collapses the test.

### Step 5 — End-of-day sanity check (15 min)

Follow Chapter 5's end-of-day protocol.

- **Open a fresh session** (new chat, no prior context — the morning and afternoon context will bias the client-voice reading if you re-use the session; use a second provider if your DPA posture allows it).
- **Read the client's problem statement aloud.** Then read your rewritten paragraph aloud.
- **Run the client-voice prompt:**

  ```
  You are the CDO of a mid-market US insurer. You are the sponsor of a
  six-week AI-investment diagnostic. You asked the engagement team:
  "Where should we invest in AI across claims, underwriting, and customer
  service over the next 18 months, and what should the first pilot be?"
  You are reading today's internal update from the team (below). Does
  this move you toward a decision, give you a reason to reframe the
  question you asked, or make you wonder if the team is off track?

  Client's stated problem (verbatim): "Where should we invest in AI across
  claims, underwriting, and customer service over the next 18 months, and
  what should the first pilot be?"

  Today's team update: <paste your rewritten paragraph>

  Respond in the CDO's voice. 100–150 words.
  ```

- **Read the model's CDO-voiced response.** Decide — *this is the consultant's judgement, not the model's* — which of the three readings it supports:
  - **On-axis.** The paragraph moves the CDO toward their decision. Tomorrow's work continues on the current frame.
  - **Drift.** The paragraph interests the CDO but does not clearly connect to the question they asked. Tomorrow's morning review names the drift as the first thing to address.
  - **Reframe.** The paragraph surfaces that the client's stated question is mis-framed and a better question exists. This is partner-level news; follow Chapter 5's "when drift is the finding" discipline — name the reframe, verify it with a Chapter 4 sceptic prompt, walk it to the partner same-day or first-thing next morning, update the governing thought / pre-wiring / tree / SCQA.
- **In the workspace, record:** the CDO-voiced response in a block quote, your one-line judgement (*on-axis / drift / reframe*), and — if drift or reframe — the specific next action for tomorrow. Initials.

### Step 6 — Review against Chapter 5 (10 min)

Open Chapter 5. Walk the four checkpoints:

1. **Bounded roles.** At each of the three touchpoints, did the AI co-pilot stay in its bounded role (narrow sceptic / drafting assistant / client-voice reader), or did it drift into expansive brainstorming, verdict-giving, or decision-making? The chapter's named failure mode is *co-pilot creep*. If any touchpoint's artifact in your workspace reads like the model made a decision, name which one in a note at the bottom of the file — the honest acknowledgement is the fix.
2. **Fresh-session hygiene.** Did you run the morning sceptic and the end-of-day client-voice prompt in *fresh* sessions? The afternoon drafting assistant can share context with the morning; the other two should not. Note any session-hygiene breach.
3. **Artifact density.** Does each of the three artifact sections have the three things the chapter's sign-off chain requires — the specific prompt / role used, the source provenance for each claim, and your initialed judgement? If any artifact is missing a provenance line or an initialed judgement, add it.
4. **Governing-thought update.** Did the afternoon paragraph name an update to the governing thought (toward / away / sideways)? This fixture's Wednesday is designed to produce a sideways-with-new-condition update (H'#1 fires, H'#2 partially fires, recommendation now gates expansion on a named taxonomy-reconciliation owner). If your rewritten paragraph quietly kept the governing thought stable, that is co-pilot creep in paragraph form; rewrite the governing-thought-update sentence before you consider the lab complete.

## Expected output

A single-file workspace artifact with three dated touchpoint sections, each containing the prompt used, the model response, the consultant's judgement, source provenance, and initials. Skeleton (abbreviated):

```
Engagement: AI-investment diagnostic, mid-market insurer, CDO
Day: Wednesday, week 3 — v0.1 YYYY-MM-DD, <your name>

--- 08:30 Morning hypothesis review ---
Governing thought (this morning): "<verbatim>"
Today's plan (3–5 bullets): <...>
Sceptic prompt output (one-link critique): "<block quote>"
Judgement: kept — "<what we will do today>" / discarded — "<reason>"
Initials.

--- 15:30 Afternoon write-up ---
Rewritten findings paragraph (< 150 words): "<...>"
Provenance (one bullet per load-bearing claim): <...>
Governing-thought update: <toward / away / sideways-with-new-condition — specific sentence>
Initials.

--- 16:00 End-of-day sanity check ---
Client-voice prompt output: "<block quote>"
Judgement: on-axis / drift / reframe — one sentence.
Tomorrow's first-thing action (if any): <...>
Initials.

--- Review notes (Step 6) ---
Bounded-roles check: <ok / drift noted>
Fresh-session hygiene: <ok / breach noted>
Artifact density: <ok / gaps closed>
Governing-thought update check: <ok / rewritten>
```

## Checkpoint

You have passed the lab when all of the following are true:

- The workspace file has three dated touchpoint sections, each with the prompt used, the model response, the consultant's judgement, and initials.
- The morning sceptic produced **one** weakest-link critique (not a list), and you recorded a kept-or-discarded decision with reasoning.
- The afternoon rewritten paragraph is under 150 words, names an update to the governing thought (toward / away / sideways-with-new-condition), carries source provenance on each load-bearing claim, and reads in your voice rather than the model's first draft.
- The end-of-day client-voice prompt was run in a fresh session; you recorded your own judgement on the on-axis / drift / reframe reading rather than copying the model's verdict.
- The Step 6 review notes acknowledge any bounded-role, fresh-session, provenance, or governing-thought-update gap and show the fix.

If you want to stretch:

- Re-run the lab with the same fixture a week later. Compare today's rewritten paragraph to the one you produced a week ago. The gap — in voice, in qualifier density, in the specific verbs you chose for the Complication — is where your Chapter 5 reflex has moved.
- Install the three-section workspace file as the standing per-day artifact on your next engagement. Under real-engagement conditions the day is longer than 75 minutes; the three touchpoints still cap at 60–90 minutes of structured time, and the workspace file will be the sign-off chain [`mod-109`](../../mod-109-honest-uncertainty-and-anti-hallucination/) picks up at engagement close.
- Pair with Exercise 03 and Exercise 04: when you have a real pre-wired hypothesis and a real sceptic-prompt output filed in the engagement workspace, the morning sceptic prompt can be given those as inputs rather than the fixture-shaped pre-wiring summary, and the quality of the one-link critique improves noticeably.
