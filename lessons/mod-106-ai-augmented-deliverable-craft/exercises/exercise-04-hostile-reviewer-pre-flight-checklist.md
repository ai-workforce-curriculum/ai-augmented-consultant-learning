# Exercise 04 — Hostile-Reviewer Pre-Flight Checklist

**Estimated effort:** 3 hours.

## Objective

Operate the [Chapter 4](../04-demo-discipline-and-the-hostile-reviewer-pre-flight.md) hostile-reviewer pre-flight end-to-end against a near-final deliverable. Produce: a persona library of three to five named hostile reviewers specific to your engagement context; the pre-flight prompt instantiated for each persona; the raw attack output for each persona; your triage of every attack into must-fix / must-acknowledge / defend-in-the-room / discard; the rewritten deliverable; a second-pass pre-flight to confirm the rewrites survive; and a short reflection on the catches the pre-flight made that your Chapter 1 judge step missed.

The deliverables are: `personas.md` (the hostile-reviewer library), `prompts/` (the instantiated pre-flight prompts per persona), `runs/` (the raw attack outputs), `triage.md` (the per-attack triage with dispositions), `deliverable-v2.md` (the rewritten deliverable or the diff from v1), `confirm-run.md` (the second-pass pre-flight output), and `reflection.md`.

## Prerequisites

- [Chapter 4](../04-demo-discipline-and-the-hostile-reviewer-pre-flight.md) of this module (the three failure modes; the five-part pre-flight prompt; persona choice; triage categories).
- At least one of the module's drafting chapters ([Chapter 1](../01-the-minto-standard-ai-augmented-drafting-loop.md), [Chapter 2](../02-exhibits-that-pass-the-tufte-knaflic-bar.md), or [Chapter 3](../03-the-one-page-exec-memo-scqa-with-ai.md)) completed as the source of the deliverable you will pre-flight.
- A current-generation AI assistant used in a fresh context (no prior conversation about the deliverable — the pre-flight model must come to the artifact cold).
- A near-final deliverable. Pick one of:
  - *(a)* The five-slide deck from Exercise 01 (preferred — the loop is end-to-end).
  - *(b)* The one-page memo from Exercise 03.
  - *(c)* A near-final deliverable from a live engagement — with client-identifying information scrubbed if you are working outside an enterprise tier.
  - *(d)* A deliverable from one of the three [`projects/`](../../../projects/) outlines, drafted to near-final by the Chapter 1 loop.
- A workpaper folder with `prompts/`, `runs/`, and `drafts/`.

## Steps

1. **Build the hostile-reviewer persona library (25 minutes; no AI).** In `personas.md`, name three to five hostile personas specific to your engagement context. For each, write:
   - *Name and role* (e.g., "VP Procurement at client, 5-year Zendesk relationship").
   - *Prior interests / commitments* that shape their attack surface (budget targets, vendor loyalties, team KPIs, prior failed initiatives).
   - *Their likely opening move in the meeting* (one sentence).
   - *The two or three specific claims in the deliverable they will test hardest.*

   At least three personas should come from: (i) a named client-side sceptic, (ii) the pre-wiring partner or EM at your firm, (iii) an archetypal hostile role (CFO / CISO / Chief Legal / Board member). If your engagement does not have a named client-side sceptic, invent one that would plausibly exist and justify the invention in two sentences.
2. **Instantiate the pre-flight prompt for each persona (15 minutes).** For each persona in the library, write a complete version of the Chapter 4 five-part prompt — role (the named persona), context (the deliverable pasted or linked), task (three strongest attacks), second task (confidence audit), third task (selective-evidence audit), negative constraints (no politeness, no praise). Save to `prompts/preflight-{persona-slug}.md`.
3. **Run each pre-flight (10 minutes per persona; 30–50 minutes total).** For each persona, run the prompt in a fresh model context. Paste the raw output to `runs/preflight-{persona-slug}-{tool}-{YYYY-MM-DD-HHMM}.md` verbatim.
4. **Reconcile the attack lists across personas (15 minutes).** In `triage.md`, lay out a table with rows per attack (deduplicated across personas when two personas raise the same attack) and columns for:
   - *Attack ID* (A01, A02, …).
   - *Specific location in the deliverable* (slide N, paragraph M, exhibit X).
   - *Which persona raised it* (and whether multiple personas raised it — multi-persona catches are the most load-bearing).
   - *The attack itself in one sentence.*
   - *The confidence-audit finding or selective-evidence finding, if applicable.*
   - *The disposition.*
5. **Triage every attack (30 minutes).** Assign every row one disposition:
   - **Must fix** — the attack is legitimate and the deliverable will not survive it. Rewrite required.
   - **Must acknowledge** — the attack is legitimate but the deliverable's position is defensible if the counter is named. Add an acknowledgement.
   - **Can defend in the room** — the attack is answerable but adding the answer would dilute the deliverable. Note on the pre-wiring prep.
   - **Discard** — the attack is weak, off-target, or based on a confabulated premise.

   For each **must fix** and **must acknowledge**, record the specific edit you will make in a note column.
6. **Rewrite the deliverable (45–60 minutes).** Apply every must-fix and must-acknowledge edit to the deliverable. Save as `deliverable-v2.md` (or `-v2.pdf` for a slide artifact). Keep the v1 and the diff visible. For a slide deck, the rewrite might be a replaced body on three slides; for a memo, it might be a tightened Answer sentence and an added acknowledgement in the second body paragraph.
7. **Second-pass pre-flight — the confirm run (15 minutes).** Pick the single most-cited hostile persona (the one that found the most catches in step 3) and run the pre-flight prompt a second time against the rewritten deliverable. In `confirm-run.md`, record the second-pass attacks and whether each is: (a) a new issue, (b) a residual of a step-5 "defend in the room" that the second pass surfaces again, or (c) a different formulation of a step-5 attack that the rewrite did not fully close. Any new must-fix issue goes back through the triage.
8. **Compare to the Chapter 1 judge pass, if applicable (15 minutes).** If the source deliverable came from Exercise 01 (or any Chapter 1 end-to-end loop), compare the pre-flight catches to the Chapter 1 judge catches on the same deliverable. In `reflection.md`, list which catches the pre-flight made that the judge pass missed. Those catches are the Chapter 4 value-add over the Chapter 1 loop — and the single most useful diagnostic for where your judge discipline has blind spots.
9. **Reflection (15 minutes).** On one page in `reflection.md`:
   - Which persona produced the most load-bearing attacks? Why?
   - Which attack type (three-attacks / confidence-audit / selective-evidence) was most productive for your deliverable?
   - Which catches would have survived into the real meeting without the pre-flight? Specifically — pick one or two attacks and describe the exact moment in the meeting they would have landed.
   - Which model-generated attack did you initially want to discard, then re-triaged as legitimate? The honest answer to this question is the Likierman-detachment move specialised.
   - What is the one change you would make to the persona library for the next engagement?

## Starter guidance

- **Specificity in the persona is where the attack quality lives.** "A hostile CFO" is a weak persona; "the CFO of a mid-market retailer whose Q3 EPS miss was blamed on IT-vendor over-spend and who has publicly committed to a 10% opex reduction in FY26" produces attacks the first prompt will not. Spend the time on the persona library before you spend it on the prompt.
- **Run each pre-flight in a fresh context.** If the model has been drafting the deliverable all week, it has blind spots that match yours. The pre-flight only works if the model comes to the artifact cold. Open a new conversation or a new session.
- **Resist the temptation to defend the deliverable to the model.** If the model's first attack is one you believe is unfair, note it in the triage with your reasoning — do not re-prompt to "fix" the attack. The pre-flight is a reading, not a debate.
- **Look for multi-persona catches first.** An attack raised independently by two or three personas is almost always legitimate and almost always must-fix. Single-persona attacks are more variable — triage normally.
- **The "discard" disposition is dangerous.** Using it is the Chapter 4 failure mode specialised. If you catch yourself rationalising why an attack is wrong, re-read the attack and re-triage. Discard only when the attack rests on a confabulated premise (the model invented a fact about the engagement) or is clearly off-target.
- **The confirm run is cheap.** Fifteen minutes. Run it. A rewrite that solves the first attack but introduces a new problem is common; the confirm run catches it.
- **For memos (Exercise 03 source):** the confidence-audit output is usually the most productive — the model flags the specific sentences that over-claim. For decks (Exercise 01 source): the selective-evidence output is usually the most productive — the model flags the slides that showed one side of a trade-off.

## Acceptance criteria

The deliverable set is complete when:

- `personas.md` names three to five hostile personas. Each has a named role, specific prior interests, likely opening move, and two or three claims they will test. At least three personas represent distinct origin categories (client-side sceptic, firm-side partner / EM, archetypal role).
- `prompts/preflight-{persona-slug}.md` carries the full five-part prompt for each persona.
- `runs/preflight-{persona-slug}-...` has raw output for every persona, with tool / model / date metadata.
- `triage.md` reconciles attacks across personas. Every attack has an ID, location, originating persona(s), attack text, and disposition. Multi-persona catches are marked.
- Every **must-fix** and **must-acknowledge** attack has a specific edit note and is reflected in `deliverable-v2.md`.
- `confirm-run.md` records the second-pass pre-flight against the rewrite. Any new must-fix issue is triaged back.
- `reflection.md` names the most load-bearing persona, the most productive attack type, at least one meeting-moment where an attack would have landed without the pre-flight, at least one attack you initially wanted to discard and then re-triaged, and one change to the persona library.
- Across the exercise, the pre-flight catches at least one issue the Chapter 1 judge pass missed (if the deliverable came from Exercise 01); or at least one issue that would plausibly have surfaced in a real meeting (if the deliverable came from live work).

## Stretch goals

- **Team-mode pre-flight.** Run the exercise again with three peers. Each of you takes a different persona from the library and runs the prompt live in parallel. Reconcile the attack list as a group in a 20-minute standing meeting. Compare the catch rate and the triage debate to the solo run.
- **Partner-review proxy.** Share the rewritten deliverable with your EM or a senior peer and ask them to do a 15-minute cold read as a hostile reviewer. Compare their catches to the model's. The gap is diagnostic of where the model's pre-flight is weak (institutional memory, voice calibration) and where it is strong (confidence-audit, selective-evidence).
- **Adversarial-prompt variation.** Rewrite one of the persona prompts to be *maximally hostile* — e.g., "your explicit goal is to produce a meeting outcome where this recommendation is tabled, not approved". Compare the catches to the base persona. Note whether the maximally-hostile prompt produced more useful catches or just more theatrical ones; some of both is typical.
- **Cross-format pre-flight.** If you ran Exercise 01 (deck) and Exercise 03 (memo) on the same governing thought, run the pre-flight against both in sequence with the *same* persona. Note which format the attacks hit harder. Decks tend to attract attacks on the exhibits and the headlines; memos tend to attract attacks on the Complication and the Answer sentence. The asymmetry is itself diagnostic.
- **Chapter 5 integration.** Attach the triage table to the Chapter 5 provenance log for the deliverable. Each must-fix / must-acknowledge rewrite gets a new `verified_on` entry naming the pre-flight as the source of the edit and the rewriter as the verifier. The audit trail from pre-flight → rewrite → verifier is the shape the full shipped-deliverable audit trail will take.
- **Persona library as a living artifact.** The persona library you built in step 1 is reusable. Save it in your engagement folder, add a new persona at the end of every engagement from any hostile reviewer you encountered live, and carry the library forward. Over three to five engagements, the library becomes a real asset.
