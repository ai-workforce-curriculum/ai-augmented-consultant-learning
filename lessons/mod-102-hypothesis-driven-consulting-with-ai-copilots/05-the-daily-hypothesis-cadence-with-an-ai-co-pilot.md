# Chapter 5 — The Daily Hypothesis Cadence with an AI Co-Pilot

> *Morning review, afternoon write-up, end-of-day sanity check against the client's stated problem. The ritual stays; the co-pilot joins the ritual in defined roles.*

## Motivation

The first four chapters of this module are the *moves*. This chapter is the *cadence* in which the moves get made. Classical consulting cadence — the shape Rasiel documents in *The McKinsey Mind* and every post-MBA training doc operates — runs on a daily rhythm during the analysis phase: a short morning hypothesis review, focused work in the middle of the day, an afternoon write-up pass, an end-of-day sanity check against the client's stated problem, and a weekly beat with the partner on Friday. The cadence is what keeps the engagement from drifting; the daily touch is what prevents a Monday realisation from becoming a Thursday crisis.

The failure mode this chapter addresses is the slow erosion of cadence in AI-augmented engagements. With AI co-pilots embedded per phase, every step produces artifacts faster — more research, more drafts, more candidate branches, more iterations — and the natural equilibrium tilts toward *always producing, rarely stopping*. Dell'Acqua *et al.* describes the symptom clinically: consultants with AI felt more productive and were often *less accurate*, in part because the pressure to stop and reconcile was replaced by the ease of another prompt. The cadence is the counter-pressure. Mornings commit the frame for the day; afternoons produce under that frame; evenings honestly audit what the day actually learned. The co-pilot has roles in each, but the ritual's authority belongs to the consultant.

This chapter is the operating spec for the daily cadence under AI leverage: the three touchpoints, the specific co-pilot role at each, the artifacts that get updated, and the weekly partner beat that the daily cadence feeds.

## Core concepts

### The three daily touchpoints

The cadence has three fixed beats. On a full engagement day, they total 60–90 minutes of structured time; the rest is work.

- **Morning hypothesis review (15–30 min).** Re-read yesterday's governing thought and the pre-wiring memo (Chapter 3). State today's working hypotheses out loud — one sentence each. Commit to the day's analyses: which signals from the pre-wiring will fire or not fire by end of day, who is running each, what *would* make you update the governing thought. The co-pilot's role: *challenger of the day's plan* (narrow sceptic prompt — "given the governing thought and the signals we expect today, what is weakest in the plan?"). Fifteen-minute cap on the co-pilot — enough to catch a missing signal, not enough to drift into a new tree.
- **Afternoon write-up (30–45 min).** Convert the morning's analyses — as far as they have gone — into a one-paragraph *findings update* and any revised exhibit. The write-up is not a status report; it is the day's compressed claim about what the evidence now says. The co-pilot's role: *drafting assistant* (produce the first-draft paragraph from the day's notes; the consultant rewrites in their voice as per Chapter 2). The written artifact is what gets reviewed at the next partner beat and what seeds tomorrow's morning review.
- **End-of-day sanity check (15 min).** Read the client's one-sentence problem statement from the engagement charter. Read today's updated findings paragraph. Ask: *does the day's work bend the engagement toward answering the client's actual question, or sideways into something else?* The co-pilot's role: *client-voice reader* — prompted as the specific client sponsor or steering stakeholder, asked whether today's finding addresses their question or drifts. If the answer is "drifts", name the drift and decide: adjust tomorrow's plan, or confirm the drift is a real finding that reshapes what the client should be asking.

The three touchpoints are not a Scrum ceremony. Rasiel's canonical form was the engagement manager running a stand-up with the team; the AI-augmented form compresses it for a smaller team (often one consultant plus a model), but the shape is the same: commit the frame → produce under it → audit it against the client question.

### The co-pilot's specific role at each touchpoint

The co-pilot's role is deliberately *bounded* at each beat. Over-scoping the co-pilot — asking it to do the morning review for you — collapses the cadence back into "always producing, rarely stopping."

#### Morning: narrow sceptic, not expansive brainstormer

The morning co-pilot uses a narrow version of the Chapter 4 sceptic prompt:

```
Governing thought (one sentence): {verbatim}
Pre-wiring summary (H, H', one line each): {paste}
Today's planned analyses (3–5 bullets): {paste}
Yesterday's findings paragraph: {paste}

Attack ONE thing: given the governing thought and today's plan,
what is the single weakest link that would make today's work
worthless if it broke? Name it, and name what evidence would catch
it today.

Hard constraint: ONE link, not a list. If you cannot pick one,
say so and explain why.
```

The "one link" constraint is the point. The morning does not need an inventory of risks; it needs *the concern the team should carry into the day's work*. Picking one forces the model to prioritise, which is the opposite of the model's default (produce a comprehensive list).

The morning review is also where the Chapter 1 governing thought gets honestly re-examined: *has yesterday's evidence shifted it?* If yes, update it in writing before the day starts. The co-pilot does not update the governing thought — that is the consultant's call — but the morning sceptic prompt should be re-run on the updated governing thought before the day begins, so the day's work is attacking the current frame, not the old one.

#### Midday: produce under the morning's frame

The midday is where the first four chapters' moves actually happen — issue-tree branches worked, SCQA drafts iterated, pre-wiring signals checked, analyses commissioned, interviews conducted, numbers verified. This is not a cadence touchpoint; it is the work. The co-pilot's role here is the full phase-embedded repertoire covered across the other modules ([`mod-103`](../mod-103-ai-augmented-research-and-competitive-intelligence/) research, [`mod-104`](../mod-104-ai-augmented-interviews-and-qualitative-synthesis/) interviews, [`mod-105`](../mod-105-ai-augmented-quantitative-analysis-and-modelling/) numbers, [`mod-106`](../mod-106-ai-augmented-deliverable-craft/) drafts).

What the cadence contributes to the midday is *discipline about when to stop and write*. The afternoon write-up is a fixed beat, not something you squeeze in when there is time. If the beat is at 15:30, the write-up starts at 15:30 regardless of whether the day's analysis "feels done". Rasiel's point about the cadence is that half the value of writing-up is the *forcing function* on clarity; if you only write when you have a clean answer, you never catch the day where the evidence has drifted without your noticing.

#### Afternoon: drafting assistant, consultant rewrites

The afternoon write-up uses the co-pilot as a first-draft generator:

```
Day's notes (paste the day's raw notes, numbers, interview excerpts,
research findings — 1-3 pages):

Yesterday's findings paragraph: {paste}

Draft tomorrow's version of the findings paragraph. One paragraph,
under 150 words. Include:
- What the day's evidence added
- Whether the evidence pushes the governing thought in any direction
  (towards, away, or sideways with a new sub-question)
- The open questions for tomorrow

Register: internal engagement-team memo, not client-facing. Honest
about uncertainty.
```

The model's first draft is a starting point, not the artifact. The consultant rewrites in their voice (Chapter 2's honest-voice move), reintroduces qualifiers, and specifically checks: does the paragraph *name* any update to the governing thought, or does it quietly keep the governing thought stable even though the day's evidence pushed it? The rewrite is also where the Chapter 3 pre-wiring gets a daily update — did today's signals fire or not, as expected? If an expected signal did not fire, say so in the paragraph.

The afternoon write-up has one non-negotiable: it is written **before** the end-of-day sanity check. The write-up commits the claim; the sanity check tests the claim against the client's question. Reversing the order collapses the test.

#### End-of-day: client-voice reader

The end-of-day sanity check is the beat most consultants let slip and most engagements suffer from skipping. The ritual:

1. Read the client's one-sentence problem statement from the engagement charter. Out loud if you are alone; to a pair if you are not.
2. Read today's rewritten findings paragraph.
3. Ask: *does today's finding, as written, bend the engagement toward answering the client's problem, or sideways?*

The AI co-pilot's role is the client-voice prompt:

```
You are {the specific client sponsor — named role, the voice they use
in steering committees, what they already believe about the problem}.
You are reading today's internal update from our engagement team
(below). Does this move me toward my decision, give me a reason to
reframe the question I asked, or make me wonder if the team is off
track?

Client's stated problem: "{verbatim one sentence from the charter}"

Today's team update: {paste rewritten findings paragraph}

Respond in the client sponsor's voice. 100-150 words.
```

The model's response is not an answer; it is a prompt for the consultant's own judgement. If the model's client-voiced response reads *"this is useful and moves me toward my decision"*, the day's work was on-axis. If it reads *"interesting but I'm not sure how this connects to the question I asked"*, the day's work drifted, and the drift is the first thing on tomorrow's morning review. If the drift is a *real* finding — the client's stated problem was wrong and the team's work has surfaced a better question — that is partner-level news, not a bury-it moment. See "when drift is the finding" below.

### When drift is the finding

Occasionally the end-of-day sanity check surfaces that the engagement is drifting away from the client's stated problem *because the stated problem was mis-framed*. This is one of the highest-value findings a consulting engagement produces, and it is the single easiest thing to miss in a cadence that is only ever scoring work against the charter.

The discipline when drift appears to be real:

1. **Name the drift in writing.** Not "today's work went sideways"; "the client's stated problem is X, but today's evidence suggests the client should be asking Y instead; the drift surfaced because of Z".
2. **Verify the drift against the Chapter 4 sceptic.** Is the reframed question actually better, or is the engagement team collectively anchoring on something interesting but off-charter? A sceptic prompt specifically on *"should we reframe from X to Y?"* is the check.
3. **Walk it to the partner the same day or first-thing next morning.** The partner owns the client relationship; they decide whether to raise the reframing at the next steering. Do not quietly reframe without them.
4. **Update the governing thought and the pre-wiring.** A reframed question changes Chapter 1's tree, Chapter 2's SCQA, Chapter 3's pre-wiring, and Chapter 4's sceptic. Treat the reframe as the end of one hypothesis-testing cycle and the start of another, not a cosmetic edit.

Most drifts are *not* findings — they are anchor-chasing within the engagement team, and the correction is to pull the work back to the charter. The ritual is designed to catch both: the common case where you correct your course, and the rare case where you have found a better question.

### The weekly beat and how the daily cadence feeds it

The daily cadence is the foundation; the Friday partner beat is the roof. Most engagements have a Friday or end-of-week partner touchpoint where the week's progress is reviewed, next week's plan is set, and any reframing is surfaced. The daily cadence makes that beat efficient:

- The **week's narrative** is the five daily findings paragraphs in sequence. The partner reads them in two minutes and knows what the week learned.
- The **open questions** for next week are the end-of-day sanity-check drifts that did not resolve same-day — surfaced explicitly, not buried.
- The **updated governing thought** is the current one, having absorbed the week's evidence through the daily updates.
- The **sceptic-prompt output** from the mid-engagement run (Chapter 4) is the formal pre-partner-review artifact.

Partners who are used to the pre-AI cadence recognise this shape. What is new is only that each daily paragraph may have been drafted with a co-pilot and that a sceptic prompt ran on the week's claim; the governing-thought / SCQA / pre-wiring / sceptic cycle is the classical cycle, specialised. [`mod-110`](../mod-110-engagement-economics-and-ai-leverage/) covers the economics implication — the cadence is a chunk of the leverage-shift evidence.

### The ritual is the author of the sign-off chain

[`mod-109`](../mod-109-honest-uncertainty-and-anti-hallucination/) picks up the honest-uncertainty discipline as the engagement-team sign-off chain: who verified which paragraph, which number, which chart. The daily cadence is where that chain is written, piece by piece.

- The morning sceptic-prompt output has your initials — "I ran it, this is what I kept."
- The afternoon findings paragraph has the sources of its claims — "this number is from the verified back-test in commit abcdef"; "this quote is from interview 3, raw-transcript line 212".
- The end-of-day client-voice prompt output has your judgement on it — "this is on-axis / this is a drift / this is a reframe".

By the time the deliverable is drafted ([`mod-106`](../mod-106-ai-augmented-deliverable-craft/)), the sign-off chain is dense and auditable, because the daily ritual wrote it as it went. The chain is also what makes the honest-disclosure norm practically survivable: a client who asks "how did you get here" gets a traceable answer.

### The two failure modes

Two cadence failures are worth naming explicitly.

- **Cadence-theatre.** The three touchpoints get calendared but become ritualised without content — the morning review is a 5-minute "any blockers" check-in; the afternoon write-up is a Slack message; the end-of-day sanity check is skipped because "we were productive". Cadence-theatre is worse than no cadence, because it provides the illusion of discipline. The fix is to keep the artifacts (the day's findings paragraph is a real paragraph, in the engagement workspace, with sources) rather than the calendar entries.
- **Co-pilot creep.** The co-pilot's role expands at each touchpoint until it is doing the thinking. The morning sceptic prompt becomes the team's day-plan generator; the afternoon write-up becomes an unedited model paragraph; the end-of-day client-voice becomes the consultant's view of whether the day went well. The cadence collapses into a conversation with the model that no one reviews. The fix is to keep the bounded roles: narrow sceptic in the morning, drafting assistant in the afternoon, client-voice reader in the evening, and the consultant's rewriting / judgement / sign-off at every beat.

Both failures are easy to walk into and easy to recover from if you catch them early. The weekly partner beat is one check (a partner can see cadence-theatre at a glance); the mid-engagement Chapter 4 sceptic run is another.

## Example: one day in the merchandising-AI engagement

Set on Wednesday of week three of the eight-week engagement.

- **08:30 — Morning hypothesis review.** Read yesterday's updated findings paragraph: the back-test MAPE delta from Monday's run came in at 4.2%, below the 5% threshold in pre-wiring H+#3. Read the updated governing thought: "the pilot's recommendation stands but confidence on the 2% inventory-cost claim drops; the SCQA Answer rewrites toward a 1-3% range." Today's plan: finish director interviews 5 and 6; read the two pending vendor-reference cases. Narrow sceptic prompt (Claude, fresh session): *"what single link in today's plan would most invalidate the engagement if it broke?"* Model's response: *"the two pending vendor-reference cases — if the references are not scale-comparable, your H+#1 and H+#6 signals both weaken at once, and the 4.2% back-test alone is not enough to support even the 1-3% range."* Kept. Add a specific question to the reference-case read: *are these retailers in the 1–5x scale band?*
- **09:00–15:30 — Midday.** Interviews 5 and 6 (merchandising directors) completed; interview 6 described the forecast-miss as *stochastic / seasonal-shock-driven* — hits H−#4. Research tool read of the two vendor cases: both are in the scale band, but one is a grocery retailer (different inventory dynamics). Analyst walked through the master-data owner's commitment with the client sponsor; owner is named, milestone is committed, calendar is confirmed. H+#5 fires.
- **15:30 — Afternoon write-up.** Co-pilot (Claude) first draft pasted into the workspace. Rewrite in your voice over 20 minutes:

  > *"Wednesday update. Director interviews 5 and 6 completed, taking the total to 6 of 6. Interview 6 described forecast-miss as seasonal-shock-driven rather than systematically model-tractable, partially firing H−#4 (threshold: 3 of 6; currently at 2 of 6 — one more similar description would flip the signal). Vendor-reference cases read; one is scale-comparable and category-comparable (specialty retail), the other is scale-comparable but grocery-category — partial fire of H+#1 and H+#6. Named master-data owner signal (H+#5) fires with a committed milestone on the pilot calendar. Net on the governing thought: the 1–3% range language from Monday still holds; the stochastic-shock framing in interview 6 is the single new concern, and the right next move is to look at the client's own markdown history by category to see whether the pattern is stochastic (supports H−) or systematic-but-currently-unforecast (supports H+). Open question for Thursday."*

- **16:00 — End-of-day sanity check.** Client-voice prompt (GPT, fresh session): *"You are the CDO. You asked us to help you decide whether to invest in AI in merchandising. Read the following internal update. Does it move me toward a decision?"* Paste the paragraph above. Model (as CDO): *"Useful. The master-data owner signal is the thing I was most worried about, so hearing that it fires is important. The 1-3% range language feels honest rather than hedged. The stochastic-vs-systematic distinction is something I didn't know mattered, and I'd want to see the markdown-by-category pull you promised for Thursday. I'm not yet ready to commit to the pilot, but I'm not drifting either; this is on the question I asked."*
- **16:15 — Done.** The day's artifacts in the workspace: the rewritten findings paragraph with its two source references (interview-6 transcript, two vendor-case notes); the morning sceptic output with "kept" note; the end-of-day CDO-voice prompt with the consultant's judgement ("on-axis; no reframe"). Thursday's morning review reads these as starting inputs.

The ritual took about 75 minutes of structured time across the day. It produced a one-paragraph claim that is traceable, honestly uncertain, and aligned with the client's stated question. On Friday, the five daily paragraphs will be the engagement partner's read-in for the weekly beat — faster, more honest, and more auditable than the pre-AI version of the same cadence, because each paragraph carries its co-pilot role and its provenance with it.

## Summary

- The analysis-phase cadence runs three daily touchpoints: morning hypothesis review, afternoon write-up, end-of-day sanity check against the client's stated problem. 60–90 minutes of structured time per day.
- The co-pilot has bounded roles at each beat: *narrow sceptic* in the morning (one weakest link, not a list); *drafting assistant* in the afternoon (first draft of the day's findings paragraph; consultant rewrites in voice); *client-voice reader* at end-of-day (prompted as the specific client sponsor, reads today's paragraph against the charter question).
- The cadence writes the engagement's sign-off chain as it goes. Each daily artifact has its co-pilot role, its source provenance, and the consultant's judgement initials. By deliverable time ([`mod-106`](../mod-106-ai-augmented-deliverable-craft/)), the chain is dense and auditable.
- Drift at the end-of-day sanity check is usually a signal to pull back to the charter; occasionally it is the finding that the client's question needs reframing. Both outcomes are legitimate; the discipline is to name which.
- Two failure modes: *cadence-theatre* (calendared but hollow) and *co-pilot creep* (model does the thinking). Keep the artifacts real; keep the roles bounded.
- The daily cadence feeds the weekly partner beat. Five daily paragraphs are the week's narrative; the governing thought, pre-wiring, and sceptic-prompt output are the pre-review artifacts.
- The module ends here. Chapters 1–5 together are the hypothesis-driven loop under AI leverage — tree, storyline, pre-wiring, sceptic, cadence — run in the specific shape that keeps the consultant's judgement at the centre and the co-pilot in bounded, named roles.
