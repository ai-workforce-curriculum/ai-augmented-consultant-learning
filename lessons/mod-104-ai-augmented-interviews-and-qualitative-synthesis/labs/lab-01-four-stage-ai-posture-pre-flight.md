# Lab 01 — Four-Stage AI-Posture Pre-Flight for One Interview

**Duration:** 75 minutes (60 minutes build, 15 minutes review).
**Prerequisites:** Chapters 1 and 2 of this module. Exercises 01 and 04 are *not* prerequisites — if you have done them, you will move faster; if you have not, this lab is good preparation for both.

## Objective

Produce a single-page **AI-posture pre-flight sheet** for one concrete upcoming interview that locates — in one artifact — the four Chapter 1 lifecycle stages (Prep / Pre-call / Live / Post) along two Chapter 1 columns (*what AI will do* / *what AI must not do*), the Chapter 2 data-handling line per artifact the interview will generate (*where / who / how long / how deleted*), and the Chapter 2 record-status posture the consent script will promise. The sheet is pinned to the interview's prep folder; the interviewer reads it in the 15 minutes before the call.

This lab is orthogonal to the module's exercises. Exercise 01 produces the discussion guide; Exercise 04 produces the consent-and-ethics bundle at engagement scope; this lab produces the *per-interview* operational sheet that tells you, for *this* call with *this* interviewee on *this* day, what AI you will use and what AI you will not use at each stage — and what happens to the artifacts after the call is over.

## Setup

Pick one of the three interview contexts below (or use a concrete upcoming interview from your own engagement, if you have one). Use the same context for every step.

- **Context A — CFO, mid-market retailer, strategy diagnostic.** Six-week AI-investment diagnostic (shape of `project-101`). Interviewee: CFO, 11 years with the company, has publicly supported the AI thesis in the last earnings call. Issue-tree branch: *data readiness and governance for AI-assisted forecasting*. Call: 45 minutes, video, next week. Team: you (L30) lead; one analyst (L20) scribe.
- **Context B — Head of Compliance, Fortune-500 bank, governance sprint.** Four-week governance-advisory sprint (shape of `project-102`). Interviewee: Head of Compliance, reporting to the Chief Risk Officer, known skeptic of the engagement's thesis that generative AI can be deployed under NIST AI RMF without a full policy rewrite. Issue-tree branch: *control-mapping gaps between current AI-use posture and EU AI Act obligations*. Call: 30 minutes, video, in three days. Team: you (L30) lead; one governance analyst (L15) on the call as a silent scribe.
- **Context C — Store-operations regional manager, regional retailer, transformation roadmap.** Ten-week AI-transformation roadmap (shape of `project-103`). Interviewee: regional operations manager, responsible for 42 stores, known for being candid and operationally sceptical. Issue-tree branch: *operator interface for forecasting and replenishment overrides*. Call: 45 minutes, phone (interviewee prefers phone to video), scheduled for next Thursday. Team: you (L30) solo — no analyst on the call; part-time applied-AI peer (L30) may be reached async.

Materials to have open before you start:

- Chapter 1 and Chapter 2 of this module.
- The engagement's approved AI-tool stack (name a plausible pair if your context is a hypothetical: e.g. enterprise-tier Otter or Rev for transcription; NotebookLM or enterprise-tier Claude Projects for summarisation and coding).
- A blank pre-flight template (the structure is in Step 1).

## Steps

### Step 1 — Draft the blank pre-flight template (5 min)

Open a fresh page. Lay out the sheet with this structure:

```
Pre-flight — <interview ID / role / date>
Engagement: <A / B / C — one-line charter>
Issue-tree sub-branch: <sub-branch verbatim>
Hypothesis under test: "if the answer is X, we expect to see / not see <Y>"
Record-status posture promised (Ch 2): <attributed / non-attributed-with-role /
  non-attributed-non-quoted / background>

| Stage   | What AI will do (artifact + tool)        | What AI must not do (named)             |
|---------|-------------------------------------------|------------------------------------------|
| Prep    |                                           |                                          |
| Pre-call|                                           |                                          |
| Live    |                                           |                                          |
| Post    |                                           |                                          |

Data-handling (Ch 2) per artifact this interview will generate:
| Artifact          | Where lives | Who has access | Retention | Deletion |
|-------------------|-------------|----------------|-----------|----------|
| Audio             |             |                |           |          |
| Transcript        |             |                |           |          |
| Shape B output    |             |                |           |          |
| Summary (Shape E) |             |                |           |          |

Checklist before the call:
- [ ] Consent script re-read and sayable
- [ ] Discussion guide on paper (not open on screen)
- [ ] Recording tool verified on approved-vendor list
- [ ] No real-time AI copilot running on interviewer's device
- [ ] Scribe briefed (or, if solo, paper notes + pen ready)
```

### Step 2 — Fill the Prep row (10 min)

From Chapter 1's four-stage table, name what AI *will* do in the Prep stage **for this specific interview**:

- Which AI tool you will use for the question-ladder widen (Shape D) — tool, subscription tier, no-train posture confirmed.
- Which pre-reading summary (if any) you will ask NotebookLM / Claude Projects to produce from the engagement's data room — and which documents feed it.
- Whether you will run a Shape C sub-theme widen first (useful if the interviewee's role is one you have not interviewed before on this engagement).

And what AI *must not* do, named explicitly:

- Decide which questions stay in the guide. The pruning and ordering is yours.
- Set the hypothesis under test. The hypothesis comes from the issue tree, not the model.
- Auto-populate the context block with facts about the interviewee you have not verified against a source.

The row is complete when both columns name *specific tools and specific artifacts* for this interview — not generic Chapter 1 wording.

### Step 3 — Fill the Pre-call row (5 min)

The Pre-call stage is the 15 minutes before the call. Name what AI will do:

- Produce (or have produced, in Prep) the one-page brief: who the interviewee is, what we hope to learn, the three questions that must be asked, the two held back for the end.
- Nothing else. The Pre-call stage is attention-recovery, not AI-activity.

And what AI must not do:

- Generate new questions you have not read before the call.
- Auto-populate facts about the interviewee into the brief that you have not verified.

If your "AI will do" cell is longer than two lines, you are probably spilling Prep into Pre-call. Move it back.

### Step 4 — Fill the Live row (10 min)

This is the row where the discipline is strictest and most often broken. Name what AI will do in the live call:

- Transcription (yes/no) via the approved tool — named — under consent per the Chapter 2 script.
- A human scribe present (yes/no); if yes, named, operating in silent-scribe mode.
- Nothing else. The row has two or three lines at most.

And what AI must not do, each listed explicitly (not grouped):

- Real-time copilot prompting the interviewer with suggested follow-ups.
- Auto-generated mid-call summary surfaced to the interviewer's screen.
- Any tool that would put a notification, suggestion, or overlay in the interviewer's attention path during the call.
- Any tool the interviewee has not been told about in the consent script.

For Context C (solo, phone, no scribe): name the paper-notes-plus-pen fallback explicitly. Trying to AI-assist in real time while solo-leading is the specific pattern Chapter 1 warns against; write the fallback in words.

### Step 5 — Fill the Post row (10 min)

The Post stage is where AI leverage pays off. Name what AI will do:

- Clean the transcript (speaker attribution, obvious artifacts) — mechanical, analyst-run if on the team.
- Run Shape B-interview (per Chapter 3) against the cleaned transcript and the hypothesis context.
- Draft the per-interview summary (per Chapter 4 Shape E) against the verified coded output.
- Nothing published before the verbatim-verification pass from Chapter 3.

And what AI must not do:

- "Clean" quotes by smoothing phrasing. The transcript is the authority; the model does not paraphrase inside quotation marks.
- Decide which themes are findings. Theme verdicts are consultant-owned.
- Skip the verbatim-verification pass. Every quote in the summary is verified against the transcript before the summary is used anywhere.

### Step 6 — Fill the record-status posture line and the data-handling table (15 min)

The record-status posture (Chapter 2): write the specific posture this interviewee is being promised. The default in a consulting engagement is non-attributed-with-role; name it. If the interview is a sponsor interview and the attribution is different, name that.

The data-handling table: for each of the four AI-consumable artifacts the interview will generate (audio, transcript, Shape B output, summary), fill the four columns from Chapter 2:

- **Where lives.** Named environment: client tenant / consultancy tenant / vendor cloud. Named vendor if applicable.
- **Who has access.** Named engagement-team members; named client sponsors where relevant; vendor-side access explicitly noted (support staff? training pipeline? "no-train" verified in the contract, not the marketing page).
- **Retention.** Named window: end of engagement + X days; vendor default; the tighter one wins.
- **Deletion.** The operational step. "We will not look at it again" is not a deletion procedure; name the vendor-side purge, the consultancy-side purge, and the derived-artifact purge.

If any cell cannot be filled, the row is incomplete and the interview is not pre-flighted. The fix is a call with the client's legal team or the engagement partner, not a guess.

### Step 7 — Fill the checklist and pressure-test (10 min)

Tick each item on the pre-call checklist. Three of the five items should be non-negotiable:

- **Consent script re-read and sayable.** If you cannot say the consent script smoothly from memory or a short card, re-draft until you can (this is the same discipline Exercise 04 Step 4 operates on).
- **Recording tool verified on approved-vendor list.** Not "I think it is" — named and verified against the engagement's approved-vendor artifact.
- **No real-time AI copilot running on interviewer's device.** Open your meeting software; check that no "AI companion," "meeting assistant," "live-notes" toggle is enabled. If you cannot tell, turn the feature off at the platform level; do not rely on it being default-off.

Pressure-test questions, answered in a short note at the bottom of the sheet:

1. **Is the Live row the shortest row on the sheet?** It should be. If it has as many lines as Prep, you are putting AI in the room; find what you have mis-filed and move it.
2. **Is the record-status posture on the sheet the same as the one in the consent script you will say?** If the consent script says "non-attributed with role" but the sheet says "background," one of them is wrong; fix before the call.
3. **Can every artifact in the data-handling table be walked to a named vendor contract (DPA) or a named client policy?** If any artifact lives in "my personal laptop in a free-tier tool," the data-handling posture has already broken and the interview is not pre-flighted.

Record the answers. If any answer is "no, needs fix," the pre-flight is not complete.

## Expected output

A single-page AI-posture pre-flight sheet. Abbreviated example for Context A:

```
Pre-flight — CFO-2026-01-15 / mid-market retailer CFO / Tue 2026-01-15, 14:00 CT
Engagement: A — six-week AI-investment diagnostic, mid-market retailer, CDO sponsor.
Issue-tree sub-branch: data readiness and governance for AI-assisted forecasting.
Hypothesis under test: "if data readiness is the binding constraint, we expect the CFO
  to describe fragmented data ownership across merch and supply chain, limited analytics-
  team access, and no clear owner for forecasting inputs."
Record-status posture promised: non-attributed-with-role ("a finance leader in the
  leadership team"); identifying quotes require a quote-check email before deliverable.

| Stage    | What AI will do                              | What AI must not do                        |
|----------|----------------------------------------------|--------------------------------------------|
| Prep     | Shape D ladder-widen in Claude Projects      | Decide which questions stay; set order;    |
|          | (enterprise, no-train); NotebookLM read      | auto-populate unverified interviewee facts |
|          | of data-room files on forecasting inputs     |                                            |
| Pre-call | One-page brief (already produced in Prep)    | Generate new questions I have not read;    |
|          |                                              | add unverified facts to the brief          |
| Live     | Transcription via Rev enterprise (approved,  | Real-time copilot; auto-mid-call summary;  |
|          | no-train, under consent); analyst scribe     | any overlay on my screen during the call   |
|          | silent-mode                                  |                                            |
| Post     | Clean transcript (analyst); Shape B-interview| "Clean" quotes by smoothing phrasing;      |
|          | in NotebookLM; Shape E summary draft; every  | decide theme verdicts; skip verbatim       |
|          | quote verbatim-verified by analyst, 20%      | verification                               |
|          | spot-checked by me                           |                                            |

Data-handling (artifacts, per Chapter 2):
| Artifact       | Where lives               | Who has access           | Retention       | Deletion                      |
|----------------|---------------------------|--------------------------|-----------------|-------------------------------|
| Audio          | Client tenant via Rev ent | Engagement team (3); Rev | End + 30 days   | Rev-side purge; conf. of purge|
|                |                           | vendor support (no-train)|                 | by engagement-team sign-off   |
| Transcript     | Client tenant via Rev ent | Engagement team (3)      | End + 30 days   | Same as audio                 |
| Shape B output | NotebookLM, client tenant | Engagement team (3)      | End + 30 days   | Workspace purge at end + 30   |
| Summary        | Engagement workpaper      | Engagement team (3) + CDO| End + engagement| Workpaper purge per DPA       |
|                | (consultancy tenant, DPA) | on share-back            | retention       |                               |

Checklist:
[x] Consent script re-read and sayable (timed: 72s)
[x] Discussion guide on paper
[x] Rev enterprise verified on client approved-vendor list v3 (2025-11)
[x] No AI companion active on Zoom (checked meeting settings)
[x] Analyst briefed on silent-scribe mode

Pressure test:
- Live row is the shortest (2 lines) — ok.
- Posture on sheet matches consent script — ok.
- All four artifacts live under a named client-DPA or approved-vendor contract — ok.
Ready for call.
```

## Checkpoint

You have passed the lab when all of the following are true:

- The sheet names one specific interview — one interviewee, one date, one issue-tree sub-branch, one hypothesis.
- All four lifecycle rows are filled; both columns per row name specific tools and specific artifacts (not generic Chapter 1 wording).
- The Live row is the shortest row on the sheet.
- The record-status posture on the sheet matches the posture the consent script will promise.
- The data-handling table has four rows (audio / transcript / Shape B output / summary); every cell is filled with a named environment, named people, a named retention window, and a named deletion procedure.
- The checklist is ticked, with the consent-script timing recorded and the "no AI companion on the interviewer's device" check explicitly performed (not assumed).
- The pressure-test note records the answers to all three questions, with any "needs fix" items resolved before the sheet is marked ready.
- The sheet fits on a single page.

If you want to stretch: repeat the lab for a *second* interview on the same engagement with a different stakeholder type (e.g. after Context A's CFO, do the merchandising director). Compare the two sheets. The rows that *change* between the two — typically Prep (different sub-theme focus) and record-status posture (different identifying risk given the smaller population of merchandising directors in the engagement) — are where per-interview judgement lives; the rows that *stay the same* are the engagement-level posture you should pin to the engagement wiki, not to each interview's folder.
