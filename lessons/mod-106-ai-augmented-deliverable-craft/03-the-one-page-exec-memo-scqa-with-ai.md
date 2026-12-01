# Chapter 3 — The One-Page Exec Memo: SCQA With AI

> *The model drafts three SCQA openings. You pick the honest one. You rewrite it in the firm's voice. That is the whole discipline — and it is harder than it looks.*

## Motivation

The one-page memo is the most load-bearing single artifact in a modern consulting engagement. A CFO or board member who has fifteen minutes between back-to-back meetings will read a memo that fits on one page before they open the deck. If the memo lands the recommendation, the deck is ratification; if it does not, the deck is remedial. More often than the deck acknowledges, the memo *is* the deliverable — pre-reads to steering committees, read-aheads to boards, written-decisions for busy executives.

The classical structure for the opening paragraph is Minto's SCQA — **Situation**, **Complication**, **Question**, **Answer** — compressed into four sentences that take the reader from "what is going on" to "what we recommend" in under thirty seconds of reading time. The rest of the memo (three body paragraphs plus a sign-off line) supports the Answer with the three strongest arguments and names the decision the reader must take.

Current-generation AI assistants draft plausible-sounding SCQA openings in seconds. That capability is a genuine productivity gain. It is also the surface where the "AI makes you feel confident about a worse answer" failure mode is most acute, because:

- **The model wants to pick a safe opening.** The safest opening is the one that under-states the complication and over-hedges the answer — exactly the opening the client has read a hundred times, and exactly the opening the engagement is not supposed to deliver.
- **The model's "answer" sentence will often summarise rather than recommend.** Summarising is not an answer; Minto is explicit about this. A memo whose "A" line reads *"we examined three options"* has no answer.
- **The model's voice drifts toward management-consulting cliché.** "Levers", "value drivers", "unlock potential", "meaningful uplift". The first three openings the model produces will contain at least one of these unless prompted otherwise.

This chapter is the operating discipline for using AI to draft exec memos *without* letting any of those failure modes ship. The core move is a three-draft loop: the model produces three distinct SCQA openings, the consultant picks the honest one, the consultant rewrites it for voice and specificity. The rest of the memo is structured around the chosen opening using the Chapter-1 four-step drafting loop.

## Core concepts

### The one-page exec memo shape

A one-page memo has one legitimate shape at executive altitude. Variations exist, but the bar for departing is high.

```
From: [Partner / EM / Consultant]  To: [Named recipient]  Date: [YYYY-MM-DD]
Re:   [Specific decision this memo supports]

[Opening paragraph — SCQA, four sentences, 60-80 words.]

[Body paragraph 1 — the strongest supporting argument.]
[Body paragraph 2 — the second supporting argument.]
[Body paragraph 3 — the third argument, or the risk / counter the decision has to carry.]

Decision requested: [One sentence stating what you need the reader to do, by when.]

Prepared by [Consultant]. Reviewed by [Partner / EM]. Numbers verified against [workpaper reference].
```

Why this shape:

- **Four sentences at the top.** The reader can skim them in fifteen seconds and have the entire answer. If they read nothing else, they have what they need.
- **Three body paragraphs.** The pyramid's three supports. Each paragraph starts with a claim sentence (not a topic sentence), supports it in three to five sentences, and stops. Four paragraphs is one too many for a one-pager; two is probably hiding something.
- **One decision line.** Explicit, named, time-bound. The reader cannot wonder what you want them to do.
- **One provenance line.** Named reviewer and verification tie-back — the Chapter 5 move in its atomic form.

Two sizes are legitimate. The *tight* version — 350–400 words — is for high-altitude readers (board, sitting C-suite), and the *long* version — 700–800 words — is for operator-altitude readers (division heads, functional VPs). Longer than 800 words is a two-page memo, which is a different artifact with a different purpose and belongs to its own template.

### SCQA — what the four moves actually do

The four-sentence opening is a pyramid in miniature. Each sentence does one specific job; the model's drafts will routinely swap or merge the jobs.

- **Situation (one sentence).** The current state the reader *already knows* and will not dispute. Not news; common ground. "ACME operates three parallel AI copilot subscriptions across support, sales, and operations."
- **Complication (one sentence).** The thing in the situation that makes it unstable or sub-optimal — the change, the tension, the constraint that pushes the reader to act. "Procurement renewal falls due for all three in March; consolidated enterprise tiers are now available that were not when the three contracts were let."
- **Question (one sentence).** The decision the memo answers. Phrased as a question the reader would actually ask after hearing the complication. "Which contract shape — three vendors renewed, two retained, or a single consolidated tier — is the right call for Q1?"
- **Answer (one sentence).** The recommendation, in the consultant's voice, with the key trade-off named inside the sentence. "Consolidate to Claude Enterprise before the March 15 renewal window; accept the Zendesk QA capability loss, offset by a built-in enterprise-grade access-control posture that closes the three biggest findings from the Q3 pentest."

Four sentences. Sixty to eighty words. The reader has the whole argument before they read another line.

**The hardest sentence is the Complication.** The Situation is common ground; the Question follows from the Complication mechanically; the Answer is the recommendation. The Complication is the sentence that frames *why this decision, now*. A weak Complication produces a weak Question produces a weak Answer; the model tends to under-specify here because its training data is full of memos whose authors have also under-specified here.

### The three-openings loop

The core AI move for the memo opening is: **generate three distinct SCQAs, pick the honest one, rewrite for voice.**

- **D1: three distinct SCQAs.** Ask the model to produce *three* openings, each with a *different Complication framing* — not three rewrites of one Complication. Candidate framings: by regulatory / contractual trigger, by competitive event, by internal performance signal, by risk / incident, by economic cycle, by capability unlock, by key personnel change. Three different Complications produce three different Questions and three different Answers; you choose which framing the memo actually stands on.
- **J: judge the three.**
  - *Honesty test.* Is the Complication true as stated? Is it the real reason this decision is pending? Reject any SCQA whose Complication is a post-hoc story told to make the Answer feel inevitable. Likierman's judgement discipline is sharpest on this test.
  - *Specificity test.* Does the Complication name the thing, the date, the dollars, the people? "Market conditions are evolving" is not a Complication; "the three contracts renew March 15 and the consolidated enterprise tier became available January 1" is.
  - *Decision-fit test.* Does the Answer answer the Question, not a nearby question? If the Answer is about diligence next quarter when the Question is about Q1 decision, the opening is misaligned.
  - *So-what test, specialised.* For the Answer sentence — out loud — ask "if the reader hears only this sentence, do they know what to do?" The first-draft Answer almost always fails this test.
- **R: rewrite the chosen SCQA for voice and specificity.**
  - Replace model-generic noun phrases with engagement-specific ones.
  - Verify every number and every date in the Complication and Answer against the workpaper.
  - Compress to within the 60–80 word budget; four sentences, not five.
  - Name the trade-off inside the Answer sentence, in plain words, not in a hedge.

If none of the three SCQAs survives the J step, go back to D1 with a sharper brief. Do not try to patch a Complication that fails the honesty test by rewriting; a dishonest Complication is not something the model can fix.

### The body paragraphs

Three paragraphs, each a pyramid-support unit.

- **Paragraph starts with a claim sentence.** Not "On cost, there are several dynamics…" — that is a topic sentence. Instead: "The consolidated tier is $220k cheaper over three years than the current mix." That is a claim; the paragraph exists to defend it.
- **Supports the claim with three to five sentences of evidence and reasoning.** Cite a workpaper reference; cite a named interview source ([`mod-104`](../mod-104-ai-augmented-interviews-and-qualitative-synthesis/)); cite a pentest or compliance finding; cite the vendor documentation ([`mod-103`](../mod-103-ai-augmented-research-and-competitive-intelligence/)).
- **Stops when the claim is defended.** The temptation to add "and also…" is the shape of a deck, not a memo. A memo is three claims defended; a deck is twelve claims displayed.

The model drafts body paragraphs well under three conditions: (a) the opening SCQA is sharp, (b) the sub-claim for each paragraph is given to the model as a *claim sentence* in the prompt, (c) the available evidence is named in the prompt. Vague prompts produce vague paragraphs; specific prompts produce paragraphs that need only a voice rewrite.

### The "voice" rewrite

Voice is the layer the model gets most wrong and that the client most notices. Four concrete moves:

- **Delete consulting cliché.** A rule you can enforce in your editor: strike "unlock", "leverage" (as a verb), "lever", "value driver", "best-of-breed", "meaningful", "impactful", "optimal", "best-in-class", "world-class", and "at scale" from every draft. Replace with specific nouns and verbs. Not "unlock cost savings" — "cut vendor spend by $220k over three years". Not "leverage AI capabilities" — "use Claude's long-context mode to summarise ticket histories". The rewrite forces specificity, which is what voice is made of.
- **Delete hedges.** "May potentially", "could possibly", "appears to", "in general", "typically". A memo's job is to make a recommendation; hedges turn recommendations into speculations. If a sentence needs a hedge to be true, state the specific condition under which the sentence is true instead. Not "consolidation could potentially improve security" — "consolidation closes finding 7 of the Q3 pentest (access-control-review gap)".
- **Use the firm's cadence.** Read the last three memos your partner has signed. Note sentence length. Note whether the firm's voice is Latinate (McKinsey-adjacent, longer sentences) or Anglo-Saxon (BCG-adjacent, shorter punches). Note whether paragraphs open with a verb or a noun. Mirror. The model does not know your firm's cadence; you do.
- **Read aloud.** If a sentence catches in your mouth, the reader will catch on it. The model will not catch it; you will.

The voice rewrite is the slowest step in the memo loop and the one that accrues most of the memo's quality. Budget time for it accordingly — a memo that took ten minutes in the model and twenty-five minutes in the voice rewrite is a typical shape; one that took thirty minutes in the model and three in voice is a model memo and reads like one.

### Honest disclosure on a memo

Chapter 5 of this module details the full provenance discipline. For a one-page memo the atomic form is:

- **Prepared-by line.** Named consultant.
- **Reviewed-by line.** Named reviewer who read the memo and signed off (partner, EM, peer).
- **Verification tie-back.** Workpaper reference for every number in the memo.

A memo's shape forces this discipline to be small. That is part of why one-pagers survive: the provenance tag fits on the artifact.

When the memo was AI-drafted, the honest-disclosure norm from [`mod-101/02`](../mod-101-role-ladder-and-engagement-contract/02-the-operating-contract-classical-canon-plus-ai-augmented-specifics.md) (Layer 4) applies: *disclose AI use where it changes what the client is buying*. The usual form is the firm's standing disclosure at the engagement charter level ("AI research assistants used across the engagement; numbers verified against workpapers; partners sign deliverables"), not a per-memo disclosure. If a specific memo was unusually AI-drafted (e.g., a summary memo built from an AI transcript of an interview), the memo footer names the pattern.

### What the model is good at and what it is not, specialised for memos

- **Good at: generating three distinct candidate Complications.** This is the volume use case. Spend three minutes and keep all three on the page in front of you; the choice is yours.
- **Good at: compressing a long body paragraph to its claim-plus-evidence shape.** Give it the long paragraph and the length budget; take the compression; rewrite for voice.
- **Good at: catching clichés.** After your rewrite, paste the memo back and ask the model to flag every instance of the cliché list. Treat it as a checklist, not a verdict.
- **Bad at: picking which of three SCQAs is the honest one.** The model does not know what is true of your engagement. Asking it to pick is the governing-thought failure mode from Chapter 1 specialised.
- **Bad at: the Complication sentence.** The model's Complications will under-specify by default. The rewrite move is almost always to make them more specific.
- **Bad at: voice.** Especially the second and third times across an engagement — the client notices patterns the model does not have in view.

## Example: three SCQAs, one memo that ships

The deck from Chapter 1 is also pre-wired by a memo to the CFO's chief of staff, due Wednesday 5pm for Thursday's 10 am steering. You have 45 minutes.

**Brief (you, 5 minutes).**

> *Audience: Chief of Staff to CFO (reader of record); CFO (secondary).*
> *Governing thought: consolidate to Claude Enterprise for all three support workflows before the March renewal; accept the one capability loss.*
> *Decision requested: approve the Q1 consolidation plan at Thursday's steering.*
> *Known constraints: $220k three-year savings; one capability loss (Zendesk QA sampling); enterprise security premium absorbs $35k of the $220k; 60-day migration runway fits inside Q1.*
> *Length: tight — 350–400 words.*

**Draft — three SCQAs (Claude, 3 minutes, one prompt).**

Prompt:

> *You are drafting the opening SCQA of a one-page exec memo to the CFO's chief of staff. The governing thought and known constraints are \[paste brief\]. Produce three distinct SCQAs — four sentences each — each with a different Complication framing. Framing 1: by regulatory / contractual trigger. Framing 2: by security / risk event. Framing 3: by capability or vendor landscape change. For each SCQA, write only the four sentences; do not explain.*

Model output (compressed; the model produces about 80 words per SCQA):

- **A (contractual trigger framing):** Situation names the three parallel subscriptions; Complication names the March renewal window and the fact that the enterprise consolidated tiers were not available when the three contracts were let; Question asks which contract shape is right for Q1; Answer recommends consolidation to Claude Enterprise.
- **B (security framing):** Situation same; Complication names the Q3 pentest findings — three of which trace to access-control gaps across the three vendors — and the fact that an enterprise-tier access-control posture closes them; Question asks whether access-control consolidation is the right move; Answer recommends Claude Enterprise, with the Q3 pentest findings closed.
- **C (vendor landscape framing):** Situation same; Complication names the industry shift toward consolidated enterprise AI tiers at competing retailers and the fact that staying on three vendors is now out of step; Question asks whether to follow; Answer recommends consolidation.

**Judge (you, 3 minutes).**

- **A** passes the honesty test (the renewal is the real forcing function). Passes specificity (names March). Passes decision-fit. Likely candidate.
- **B** passes honesty — the Q3 pentest is a real finding, and the access-control posture is a real delta. However: this framing makes the memo *about security*, and your engagement's governing thought is about procurement rationalisation with security as one of three supports. Using B over A promotes the second body paragraph to the opening and puts the decision in the wrong register for the CoS. Hold for a possible *follow-up* memo to the CISO; do not use here.
- **C** fails honesty subtly: "the industry is consolidating" is a reason that might be true, but it is not *your* engagement's reason, and you do not have the benchmarked data to defend it in the body. Kill.

Pick **A**.

**Rewrite — SCQA for voice and specificity (you, 10 minutes).**

Opening draft from the model (Framing A):

> *ACME operates three parallel AI copilot subscriptions across its support, sales, and operations workflows. With procurement renewal falling due on all three in March, and consolidated enterprise tiers now commercially available that were not when the contracts were originally let, the decision for Q1 is which contract shape to carry into FY26. The contract shape we recommend is consolidation to Claude Enterprise, which yields a $220k three-year lower cost than the current mix and closes three of the Q3 pentest findings on access control, at the cost of the Zendesk QA sampling module which can be approximated via the engagement-side scorecard. We recommend approval of the Q1 consolidation plan at the March 20 steering.*

After rewrite:

> *ACME's support, sales, and operations teams run three parallel AI copilot subscriptions, all renewing in March 2026. Consolidated enterprise tiers from Anthropic and Zendesk now cover all three workflows, which they did not when the original contracts were let in 2024. The Q1 decision is which contract shape to carry into FY26: renew all three, retain two, or consolidate. We recommend consolidating to Claude Enterprise before the March 15 window: three-year total cost is $220k lower than the current mix, three Q3 pentest findings on access control close under the enterprise access-control model, and the one capability loss — Zendesk's QA sampling — is approximated by the engagement-side scorecard.*

What changed in the rewrite:

- Dates are specific (March 2026, March 15, 2024).
- "Commercially available" → "cover all three workflows" (plainer, closer to the decision).
- "The contract shape we recommend is" → "We recommend" (stripped a hedge of a sentence).
- The Answer sentence is now a single sentence that holds the recommendation, the dollar delta, the security close, and the trade-off — all four, inside the one sentence. The CoS can read that sentence alone and brief the CFO.

**Body paragraphs (you + Claude, 15 minutes).**

Three paragraphs, each with a claim-sentence opener, drafted with the model and rewritten for voice using the Chapter 1 loop. Each cites the workpaper reference for its load-bearing numbers.

**Decision line (you, 1 minute).**

> *Decision requested: approve consolidation to Claude Enterprise at the March 20 steering, name the executive sponsor, and authorise the 60-day migration window.*

**Provenance line (you, 1 minute).**

> *Prepared by \[Consultant\]. Reviewed by \[EM Name\]. Numbers verified against workpaper 2026-01-12, sheets vendor-total-cost and pentest-findings-map.*

**Review (your EM, Wednesday 2 pm).**

The EM has one edit: the second body paragraph over-promises on access-control close; two of the three findings close under the enterprise model, one requires a configuration change the vendor is still scoping. You accept and tighten to "two of three Q3 pentest findings close immediately under the enterprise access-control model; the third closes after a configuration change Anthropic is scoping for Q1 release." That edit is the entire reason the review step exists.

The memo ships Wednesday 5 pm. The CoS reads it Thursday 7 am. The steering ratifies at 10 am. The deck is pre-wired.

## Summary

- The one-page exec memo is the most load-bearing single artifact in a modern engagement. A sharp memo pre-wires the deck; a weak memo forces the deck to do remedial work.
- The memo has one shape at exec altitude: four-sentence SCQA opening, three claim-led body paragraphs, one decision line, one provenance line.
- SCQA: **Situation** is common ground; **Complication** is the thing that makes the decision *now*; **Question** follows the Complication mechanically; **Answer** is the recommendation with the trade-off named inside the sentence.
- Use AI for the three-openings loop: three *distinct* Complications, pick the honest one, rewrite for voice and specificity.
- Judge SCQAs against four tests: honesty, specificity, decision-fit, specialised so-what. Kill failures — do not patch a dishonest Complication by rewriting.
- The voice rewrite is the slowest and most valuable step. Delete consulting cliché, delete hedges, use the firm's cadence, read aloud.
- Body paragraphs open with a claim sentence, defend it with three to five sentences of evidence, and stop. The model drafts them well only if the sub-claim is given to it as a claim sentence.
- The model is good at volume (three Complications, compression, cliché-spotting) and bad at honesty and voice. Hold the line on both.
- Jagged-frontier posture on memos: budget time for the voice rewrite, not the drafting. The drafting is the cheap step.
