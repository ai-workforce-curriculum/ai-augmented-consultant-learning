# Exercise 02 — Facilitator-Side Agent Prompt Library

**Estimated effort:** 3 hours.

## Objective

Build the reusable prompt library for a facilitator-side assistant under the [Chapter 3](../03-the-facilitator-side-assistant.md) discipline. Specifically: author the context-load prompt for one named workshop; parametrise the five prompt templates (expand, analogue, challenge, pattern-name, fact-check) for the vocabulary and participant mix of that workshop; and dry-run the library against five live moments drawn from a real-or-realistic transcript, measuring the end-to-end loop time and the usefulness of each response. The point of the exercise is not to invent the templates from scratch — the templates are in Chapter 3 — but to specialise them for a specific room, dry-run them under live constraints, and surface the mis-tuning that only shows up in dry-run.

The deliverables are: `context-load-prompt.md` (the long context prompt that opens the assistant session); `prompt-library.md` (the five templates, specialised); `dry-run-log.md` (five dry-run moments with raw responses, loop timings, and your verdicts); and `tuning-notes.md` (the edits the dry-run drove back into the context-load and templates).

## Prerequisites

- [Chapter 2](../02-the-honest-role-for-ai-in-the-room.md) (the scope: expand / analogue / challenge; the five failure modes; the four-question scope test).
- [Chapter 3](../03-the-facilitator-side-assistant.md) (the setup; the five templates; the twenty-second loop; the dry-run discipline).
- Access to a current-generation AI assistant (Claude, ChatGPT, or Gemini) at your engagement-appropriate tier. For this exercise, a personal / no-training tier is acceptable because the workshop is either synthetic or anonymised.
- A concrete workshop context to prepare the library for. Use the same workshop you built the pre-read for in [Exercise 01](exercise-01-workshop-pre-read-drafted-with-ai.md) *(strongly preferred — the carry-over compresses the exercise and makes the library actually useful)*; or pick a different workshop from the same list in Exercise 01.
- A transcript excerpt (approximately 500–1 500 lines) from either:
  - *(a)* A workshop you have actually facilitated (with any client-identifying content redacted — change names, companies, specific dollar figures to scrub the transcript before the AI sees it).
  - *(b)* A publicly-available workshop or facilitated-discussion transcript (open policy consultations, academic facilitated workshops published with consent, publicly broadcast executive panel discussions). Avoid using proprietary transcripts; the point is practice, and a publicly-available transcript serves fine.
  - *(c)* A synthetic transcript you write (plausible, 1 500 words, five participants, one emerging decision). This is the baseline option if neither of the above is available.
- A timer. For the dry-run step, you time each loop end-to-end.

## Steps

1. **Draft the context-load prompt (30–40 minutes).** Specialise the Chapter 3 context-load template to your workshop. Include: the pre-read (full text, from Exercise 01 or equivalent); the agenda; participant profiles with one line of role + context each (specifically naming the prior history or specific contested views that live in the room); the engagement's one-paragraph background brief; the "known-to-be-live" facts (three to five numbers, dates, or names the model may need); and the role-scoping statement from Chapter 3 verbatim. Save as `context-load-prompt.md`. The prompt should be between 2 000 and 5 000 words — if shorter, the model has too little context; if longer, you are over-specifying and the model will fail to latch onto the operational slots.
2. **Specialise the five templates (30–45 minutes).** Copy the five Chapter 3 templates (expand, analogue, challenge, pattern-name, fact-check) into `prompt-library.md`. For each, specialise: (a) the vocabulary slots (use your workshop's distinctive phrases); (b) the format constraint (tighten word counts to whatever gives you a ten-second read for your model's prose style); (c) the uncertainty / hallucination guard. For analogue and fact-check, make the hallucination guard explicit — the model should know it must flag [UNCERTAIN] / [NOT VERIFIED] rather than fabricate. Add a sixth optional template if your specific workshop has a recurring facilitator need Chapter 3's five do not cover (e.g., "name the next participant to invite into the conversation" for workshops with very uneven speaker distribution) — but be honest: Chapter 3 argues for five, not fifteen, and a sixth template that is justified for a specific workshop should be sized back for other workshops.
3. **Load the context into the assistant (5–10 minutes).** Open a fresh session with your AI assistant. Paste the context-load prompt. Wait for the model's acknowledgement. Ask one calibration question: *"briefly restate (in 50 words) your role and the three in-scope uses"*. If the model restates correctly, the load is working; if it drifts (e.g., offers to "help facilitate the discussion"), re-sharpen the role-scoping statement in `context-load-prompt.md`.
4. **Identify five dry-run moments from the transcript (20 minutes).** Read the transcript excerpt and pick five specific moments where a facilitator in the room would plausibly have reached for one of the five templates. Spread across the five templates (one per template — or if your transcript happens to produce no natural moment for one template, two for another). Mark each moment in `dry-run-log.md` with a timestamp or line number, a one-sentence summary of what is happening, and which template you plan to use.
5. **Dry-run each moment (45–60 minutes).** For each of the five moments:
   - *Set up:* close the transcript. Start a timer.
   - *T+0 to T+5s:* switch to the assistant, pick the template, fill the slot (paste the paraphrased quote or type the short phrase).
   - *T+5 to T+10s:* submit.
   - *T+10 to T+20s:* read the streaming response.
   - *T+15 to T+20s:* decide verdict: (a) use directly in facilitator voice; (b) use with rephrasing; (c) use for my own thinking, not in the room; (d) discard.
   - Stop the timer. Record the raw response and the end-to-end time in `dry-run-log.md`.
   For each moment also record: did the response contain any factual claim that would need verification before going into the room (e.g., a specific analogue); did the model return sycophantic / hedging prose when you asked for sharp challenge; was the response the right length for ten-second reading.
6. **Note the tuning edits (20–25 minutes).** In `tuning-notes.md`, record: (a) templates whose response length was off and the word-count rewrite you applied; (b) context-load gaps the dry-run exposed and what you added; (c) templates that returned sycophantic / hedging output and the sharpening you applied to the "you are a sceptic" framing; (d) latency problems and whether they suggest switching models or turning off extended-thinking mode; (e) any dry-run moment whose loop broke the twenty-second budget and what caused the break.
7. **Second-pass dry-run on two moments (20 minutes).** Apply your tuning edits. Re-run two of the five moments with the revised templates and (if applicable) revised context-load. Time the loops again. Note the delta in `dry-run-log.md`.
8. **Write the four-question scope test on each dry-run moment (10–15 minutes).** For each of the five moments, write the Chapter 2 scope test: (1) was the request for expand/analogue/challenge; (2) was I the filter; (3) would I be comfortable disclosing exactly this use; (4) if the response is wrong, is my downside bounded? Record four yes-es or any no with a one-sentence note. If any moment failed the scope test, revise the template or the use pattern.

## Starter guidance

- **The dry-run is the point.** Writing the library is a 30-minute task; dry-running it is the three-hour exercise. Templates that pass a read-through on paper often fail in dry-run because of timing, sycophancy, or format drift. The dry-run is where you find out.
- **Time honestly.** It is tempting to pause the timer while thinking. Don't. The twenty-second budget assumes the facilitator is continuously engaged with the loop — no thinking-time pauses — because in the live room there is no pausing. If your honest loop is 35 seconds, you have something to tune; if your paused loop is 18 seconds, you have an illusion to lean on.
- **Watch for sycophancy on the challenge template.** Current-generation models are trained toward helpfulness, which near-rhymes with sycophancy when asked to "challenge". If your challenge template returns hedging ("one consideration might be…") instead of sharp counter-arguments, the "you are a well-briefed sceptic" framing is not strong enough. Try: *"you are a hostile reviewer. You disagree with the position the group is converging on. Your job is to find the strongest line of attack, not to be balanced. State the attack in a position-taking sentence."* The sharpening often needs to be more aggressive than feels comfortable; the model's default is softer than the live-use case wants.
- **Watch for hallucination on the analogue template.** The analogue template is the single most hallucination-prone of the five, because it requires the model to produce specific historical cases. Run the [UNCERTAIN] flag discipline rigorously — any analogue the model does not explicitly mark as grounded is treated as unverified. For the dry-run, verify (by quick web search) one of the analogues the model surfaces. The verification rate across a run of five analogues is diagnostic for how much to trust the template in live use.
- **The context-load role-scoping statement is the biggest lever.** If the model drifts into "I can help facilitate" mode after the load, rewrite the role-scoping statement until it stops. The statement should say explicitly: *"you are not the facilitator; you do not propose actions or decisions; you respond only to my specific queries in the five templates I will send you; your output is never read verbatim into the room".* If the model still drifts, consider a weaker model (older Sonnet, Haiku) that is easier to bound, or re-tune.
- **One template per real workshop need.** Resist the urge to add templates speculatively. If your transcript has a moment where none of the five templates fit, note it but do not add a template unless it is a recurring need across multiple workshops you facilitate. Chapter 3's five-template discipline is deliberate.

## Acceptance criteria

The deliverable set is complete when:

- `context-load-prompt.md` is 2 000–5 000 words, includes the five Chapter-3 context elements (pre-read, agenda, participant profiles, background, known-facts) plus the role-scoping statement, and passes the step-3 calibration-question test.
- `prompt-library.md` has five templates (optionally six if genuinely justified) with: a bracketed verb header; a context slot; a format constraint (word count or line count); and, for analogue and fact-check, an explicit uncertainty guard.
- `dry-run-log.md` has five dry-run moments, each with: transcript reference; template chosen; raw response pasted; end-to-end loop time; usefulness verdict; notes on any hallucination / sycophancy / length issue.
- At least one dry-run moment's loop exceeded twenty seconds on first pass. (If none did, you probably paused the timer. Re-run honestly.)
- `tuning-notes.md` names at least three edits the dry-run drove back into the context-load or templates, each tied to a specific dry-run observation.
- Two moments are re-run after tuning and the before/after loop times are recorded.
- The four-question scope test is applied to each of the five moments with written answers; no scope-test failure is left unaddressed.

## Stretch goals

- **Full-day simulation.** Take a longer transcript (a full 6–8 hours of workshop, if you have one) and attempt to run the library in real-time against it. Pause the transcript at each moment you would have queried the assistant; run the loop; record the timing and the verdict. The volume of a full-day simulation surfaces fatigue effects the five-moment dry-run does not.
- **Model comparison.** Load the same context-load into two different models (e.g., Claude Opus and GPT-5-Thinking-off, or Claude Sonnet and Gemini 2.5-Pro). Run the same five dry-run moments against both. Record the response quality, length, latency, and sycophancy delta. The comparison is useful even if you are standardised on one model for engagement work, because it surfaces where your model's defaults are vs the alternatives'.
- **Hotspot fallback test.** Switch your laptop to mobile-hotspot WiFi and re-run two of the dry-run moments. Measure the latency delta. In practice the hotspot is usually slower than venue WiFi; the test surfaces whether your library is still inside the twenty-second budget under the fallback conditions.
- **Peer dry-run.** Swap your library and context-load with a peer in the module. Run each other's libraries blind against each other's transcript excerpts. The peer's feedback on where the library did or did not fire is a calibration for whether the specialisation is actually workshop-portable or over-specialised to one engagement.
- **The retro loop.** Run the library in a real workshop (with disclosure, under Chapter 5) and bring the shadow log back to the next cohort session. The actual-use vs dry-run-use delta is the single most useful signal the exercise produces, and it only exists after a live use.
