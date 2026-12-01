# Chapter 1 — The Minto-Standard AI-Augmented Drafting Loop

> *AI drafts the outline, the body text, the exhibit caption. You carry the pyramid, the governing thought, the so-what, the voice. Those are not the same job.*

## Motivation

Every engagement eventually produces an artifact that lands in front of a client — a steering-committee deck, a board-ready slide, a one-page memo, a dashboard mock, a scorecard, a decision tree, a roadmap gantt. An AI co-pilot will happily produce a plausible draft of any of them in under five minutes. The resulting artifact is almost never shippable.

What is wrong with a plausible AI draft? Three things in combination:

1. **It drifts off the governing thought.** The model wants to tell the client everything it knows about the topic. The consultant's job is to tell the client the *one* thing that changes a decision.
2. **Its structure is hedging-shaped.** The model's defaults are three-item bullet lists that mix cause, effect, and example at the same level. Minto's pyramid wants cause under one branch, effect under another, example *under* the point it supports — not beside it.
3. **Its voice is the model's, not the firm's.** You can tell. The client can tell. Over the course of an engagement, if every deliverable sounds the same way, the client stops trusting the judgement behind it.

This chapter is the operating loop that makes the AI draft useful rather than harmful. The loop is not "write it yourself to be safe" and it is not "ship the draft because it looks fine." It is a specific four-step move: **frame**, **draft**, **judge**, **rewrite**, with a review step that closes it. The classical vocabulary — pyramid, SCQA, MECE, governing thought — is the [`PREREQUISITES.md`](../../PREREQUISITES.md) baseline; this chapter adds the AI-augmented operating layer on top.

## Core concepts

### The four-step drafting loop

The whole chapter reduces to four moves, in order. Every subsequent chapter in this module specialises the loop for a format or a risk; the loop itself is invariant.

**1. Frame — the consultant writes the one-paragraph *brief* for the deliverable.**

Before the model is touched, the consultant writes one paragraph — three to five sentences — that fixes:

- **Audience of record.** Who sits at the meeting. Not "the client", but *"the CFO, the CDO, their chief-of-staff; the COO joins for slides 4–7"*.
- **The single governing thought.** One sentence, in the consultant's own words, that the entire artifact exists to argue. Not a topic. Not a theme. A *claim*. "We recommend X, because Y, despite Z."
- **The decision the client needs to leave with.** "Approve the Q1 pilot budget." "Pick vendor A over vendor B." "Fund the governance council for FY26." If no decision is pending, the artifact probably should not exist in this form.
- **The three to five sub-claims that support the governing thought.** Written as sentences, not topics. Not "cost", but "the consolidated vendor saves $420k over three years".
- **The length budget and the format constraint.** Twelve slides, board template, 48pt headlines. Or: one page, memo template, named reviewer. The constraint shapes the pyramid — and the model needs it or it will produce 20 slides and 400 bullets.

The brief is the input to every AI prompt in steps 2 and 3. It is also the only thing the consultant personally hand-writes before the AI loop begins; if the model drafts the brief, the pyramid is the model's, not yours.

**2. Draft — the model produces candidate outlines and body text under the brief.**

Three draft moves, each a separate prompt:

- **D1: candidate outlines.** Ask the model for three distinct *pyramid outlines* — each with a different top-level grouping for the three-to-five sub-claims (by actor, by phase, by driver, by option). Not three variations on the same outline. Three structures.
- **D2: slide / paragraph bodies under the chosen outline.** Pass the chosen outline back to the model. Ask for the body text for each slide or section, with the action-title discipline — the headline is the *claim*, the body supports it, the exhibit evidences it.
- **D3: exhibit captions.** For every exhibit in the artifact, ask the model for a one-sentence caption that states what the exhibit *shows the audience* about the governing thought. Not what the chart is of. What the chart tells them.

Three distinct prompts, three distinct raw outputs. Keep all three; they are what the consultant judges in step 3.

**3. Judge — the consultant picks, kills, keeps.**

This is the step the model cannot do and the step that distinguishes a drafted artifact from a shipped artifact. For each AI output:

- **Does it pass the single-governing-thought test?** Read the outline. Does every branch support the one claim in the brief? If a branch supports a *different* claim — even a true, interesting one — kill it. The deck has one job.
- **Does it pass the pyramid-shape test?** At each level, are the items mutually exclusive? Collectively exhaustive to the question the parent poses? If the three supports are "cost", "security", and "cost of security", the pyramid is broken; cost-of-security belongs under either cost or security, not alongside both.
- **Does it pass the action-title test?** Can a reader get the deck's argument from reading only the slide headlines, in order, with no body? If the headlines read like topics ("Market dynamics", "Competitive landscape") instead of claims ("The market is consolidating around three vendors", "Vendor A's security posture is weaker than vendor B's"), the deck is not yet exec-ready.
- **Does it pass the so-what test?** For each slide, ask yourself, out loud, "so what?" If the answer is not immediately in the body — if you have to add a sentence to explain why the client should care — the slide is not done. The model's drafts almost always fail this test on slides 3, 7, and 10 of a 12-slide deck.
- **Does it pass the voice test?** Does it sound like the firm, the partner, and you? Does it sound like the client's prior deliverables from this engagement?

Explicitly **kill** material that fails. Do not try to salvage. A plausible AI-drafted slide that is off the governing thought is worse than no slide; it burns the pyramid for whatever comes next.

**4. Rewrite — the consultant edits for voice, specificity, and verified claim.**

What survives the judge step is still a draft. The consultant now edits:

- **Replace model-generic noun phrases with specific ones.** "The organization" → "the retailer's merchandising team". "AI tooling" → "Claude Enterprise and NotebookLM". The specificity is where the firm's voice shows up.
- **Pin every load-bearing number and quote.** Every quantity on a slide has a source footnote. Every direct quote in a paragraph has a tagged interview source (see [`mod-104`](../mod-104-ai-augmented-interviews-and-qualitative-synthesis/)). Every exhibit has its workpaper reference (see [`mod-105/02`](../mod-105-ai-augmented-quantitative-analysis-and-modelling/02-the-number-verification-discipline.md)).
- **Tighten the action titles.** The model's headlines will land at 90% of the needed specificity. Rewrite each to carry the exact claim in the client's own vocabulary.
- **Cut.** The model always over-writes. Aim for one body line per headline-supported claim and one exhibit per slide. A board slide with twelve bullets is a board slide with no bullets.

At the end of step 4, every item in the artifact is: (a) on the governing thought, (b) in pyramid shape, (c) action-titled, (d) specific, (e) sourced, (f) in the firm's voice.

**R: Review — a second human reads.**

Between step 4 and the client, a human who is not you reads the artifact. The reviewer's name goes in the provenance log (Chapter 5 details the shape). An AI draft that *nobody* has verified does not ship; that rule is absolute, and it is the discipline Chapter 5 is built on.

### Two-column ownership for every move

The loop has a shape worth internalising: **the human carries structure; the model carries volume.** Every step pair is read in that frame.

| Step | What the model carries | What the consultant carries |
|---|---|---|
| Frame | Nothing. The brief is the human input. | The audience, the governing thought, the decision, the sub-claims, the length budget. |
| Draft — outlines | Three candidate structures, each honest to the brief. | The choice of which structure the engagement actually stands on. |
| Draft — bodies | Candidate slide bodies, paragraph bodies, caption text. | The judgement of what survives the pyramid, so-what, and voice tests. |
| Draft — captions | Candidate exhibit captions in one sentence each. | The decision of which caption makes the chart *mean something* for the governing thought. |
| Judge | Nothing. The model cannot judge its own drift. | Every kill / keep call. |
| Rewrite | Light surface edits on demand ("tighten this to one sentence", "remove the hedge"). | The voice, the specificity, the sourced claim. |
| Review | Nothing. | The named reviewer — a human — signs off. |

The failure mode is role-swap: letting the model carry judgement ("is this slide on-point?") or the structure ("give me the right outline"). Role-swap always produces a plausible artifact; it almost never produces a shippable one.

### The governing thought discipline, specifically

A deck with a governing thought answers one of a small number of exec-grade questions:

- *"What should we do?"* → recommendation deck. The thought is the recommendation.
- *"Is this working?"* → progress / scorecard deck. The thought is the verdict on working-vs-not.
- *"What is going on?"* → diagnostic deck. The thought is the diagnosis, not the symptom.
- *"What should we decide next quarter?"* → roadmap / planning deck. The thought is the sequencing claim.

AI drafts drift toward the shape of "here is everything we know about the topic." That is not a governing-thought shape. It is a seminar shape. A seminar is a fine deliverable for an analyst day and a terrible deliverable for a steering committee.

Three governing-thought tests the consultant runs on every artifact:

- **The one-sentence test.** Can you state the governing thought in one sentence, out loud, without reading anything? If not, the thought is not sharp enough.
- **The headline-only test.** Can the audience get the thought by reading only the slide titles (or memo paragraph headings) in order? If the titles are topics, the answer is no.
- **The what-we-are-not-saying test.** Can you name the three closest alternative claims the deck *could* make and explicitly rule them out? The alternatives you rule out are what gives the one you keep its weight.

AI can help with all three. Ask the model: *"state the governing thought of this draft in one sentence; list the three nearest alternative thoughts the deck could be making; show which slide in the current draft contradicts each alternative."* That prompt is cheap, fast, and is the model operating as a reader rather than a writer — the one place AI judgement *does* help.

### Why "three candidate outlines" matters more than "one great outline"

When you ask a model for *the* outline, you get the median of what the model has seen for your topic. The median is a cliché: for a recommendation deck it will almost always propose some flavour of "current state → desired state → how to get there", which is a legitimate shape but not the only shape, and not usually the strongest shape for a client who already knows the current state.

When you ask for *three distinct outlines each using a different top-level grouping* (by actor, by phase, by driver, by option, by trade-off, by decision-point), you see the pyramid candidates the engagement's governing thought could actually stand on. Now you choose.

The choice is the consultant's work. A model that tells you which of its three outlines is best is a model doing your job — and getting it wrong when the governing thought is not mainstream. Ask for candidates; keep the choice.

### What the model is good at and what it is not

The jagged-frontier evidence from Dell'Acqua *et al.* ([HBS WP 24-013](https://www.hbs.edu/faculty/Pages/item.aspx?num=64700)) is directly load-bearing here. Four empirical lessons:

- **Inside the frontier: drafting at volume.** Candidate outlines, candidate body text, candidate captions — the model produces these faster than any consultant and at better median quality than a rushed first draft. Use the volume.
- **Inside the frontier: rewriting for brevity.** Ask the model to compress an already-written paragraph to 30 words, or an eight-bullet slide to three bullets. This move is almost always a win.
- **Outside the frontier: carrying a single governing thought across a long artifact.** The model's attention budget is not the artifact's attention budget. Over 12 slides, the model will subtly drift; the consultant will not if the brief is sharp.
- **Outside the frontier: judging whether a claim is true.** The model treats fluency as truth. The consultant knows the engagement; the model knows text. Do not let the model tell you a slide is right.

The jagged-frontier posture is: **lean on the model where it is strong (volume, surface rewriting, mechanical compression). Hold the line where it is weak (governing thought, truth, voice, judgement).** Chapters 4 and 5 put teeth on this; this chapter is the loop that makes the posture executable at pace.

## Example: the four-step loop on a five-slide recommendation deck

A mid-market B2B SaaS client's VP of Operations asks for a five-slide recommendation on whether to consolidate their three customer-support AI assistants into a single enterprise tier. Their steering committee meets Thursday at 10 am. You are drafting Tuesday evening.

**Step 1 — Frame (you, 15 minutes, no AI).**

You write the brief:

> *Audience: VP Ops, VP CX, Head of Procurement, CFO's chief of staff (observer).*
> *Governing thought: consolidate to a single Claude Enterprise tier for all three support workflows in Q1, because the procurement, security, and change-management loads of three vendors are not justified by the capability delta, despite the one feature advantage Zendesk AI holds on QA sampling.*
> *Decision: approve Q1 consolidation, name executive sponsor, authorise 60-day migration.*
> *Sub-claims: (1) the three tools now cover overlapping workflows; (2) the cost delta is $220k/year against consolidated; (3) the security posture gap between the current mix and a single enterprise tier is material; (4) the one capability we lose (Zendesk QA sampling) is replaceable; (5) a 60-day migration is operationally safe at our volume.*
> *Format: 5 slides, consulting-firm house template, action titles, one exhibit per slide, one appendix slide allowed for the capability-delta matrix.*

**Step 2 — Draft (Claude, 20 minutes, three prompts).**

- **D1 prompt:** *"I am preparing a 5-slide recommendation for the following client decision \[paste brief\]. Give me three distinct pyramid outlines — one grouped by actor (VP Ops / VP CX / Procurement / CFO), one grouped by driver (cost / security / change-management / capability), one grouped by decision-point (consolidate yes / vendor choice / timing / sponsor). Each outline names the five slide headlines as action-title claims and names the exhibit on each. Do not evaluate — give three candidates."*
- **D2 prompt:** *"Using outline 2 \[driver grouping\], draft the body text for each of the five slides. One claim per slide, action-title discipline, two-to-four supporting bullets, exhibit caption."*
- **D3 prompt:** *"For each exhibit named in the draft, write a one-sentence caption that states what the exhibit tells the VP Ops and CFO about the consolidation recommendation. Do not describe the chart; state the takeaway."*

**Step 3 — Judge (you, 20 minutes).**

You read all three outlines.

- Outline 1 (by actor) is the model's safest default; you read it and realise it buries the governing thought — procurement and CX each get a slide, but the slides are not making the *same* argument.
- Outline 2 (by driver) is the candidate you chose. You read the bodies. Four of the five slides are on-point. Slide 3 ("security") drifts into a general discussion of AI-vendor security including issues not relevant to this engagement — you kill the paragraph on vendor supply-chain risk and keep only the enterprise-tier access-control delta.
- Outline 3 (by decision-point) is interesting — it would make a stronger second-order deck for the follow-up steering. You note this for later, do not use now.
- Captions: three of five are usable as written; one ("the exhibit shows the three vendors' pricing") fails the so-what test — you rewrite it to "the exhibit shows that even at best-case per-seat negotiation, three vendors cost $220k more than a consolidated enterprise tier".

**Step 4 — Rewrite (you, 25 minutes).**

- Replace "the organization" with "the support operations team" everywhere.
- Pin every number to the workpaper from the Chapter-2 verification ([`mod-105/02`](../mod-105-ai-augmented-quantitative-analysis-and-modelling/02-the-number-verification-discipline.md)) that the engagement's analyst produced — footnote references per [exhibit convention].
- Tighten the headlines. Model's "Consolidation drives security improvements" becomes "Access control under a single enterprise tier closes the three biggest findings from the Q3 pentest." Specificity, specificity, specificity.
- Cut: the model gave you four bullets per slide. You take two.

**R — Review (engagement manager, Wednesday morning).**

You hand the deck to your engagement manager Wednesday 8 am. She reads it before the Wednesday team standup. She has two edits: slide 4 overstates the Zendesk feature replacement; slide 5 understates the migration risk. You take both edits. The provenance log (Chapter 5) records her name as the reviewer.

At Thursday 10 am, the deck lands. The VP Ops approves. The deck ran through the loop in about ninety minutes of consultant time plus twenty minutes of AI drafting. Without the loop, the model's first-pass output — slide 3 security drift, slide 5 generic action-title, no verified numbers, no reviewer — would have taken the same ninety minutes to *clean up on a plane the morning of the meeting*, under pressure, which is where artifacts go wrong.

## Summary

- Every client-facing artifact is produced by a four-step loop plus a review step: **frame, draft, judge, rewrite, review**.
- The consultant hand-writes the brief before the model is touched. The brief fixes the audience, the single governing thought, the decision, the sub-claims, and the format constraint.
- The model drafts three candidate outlines at the top level, body text under the chosen outline, and one-sentence exhibit captions. Three candidates, not one — the choice is yours.
- The consultant judges every piece of model output against five tests: single governing thought, pyramid shape, action titles, so-what, and voice. Material that fails is killed, not salvaged.
- The rewrite step replaces model-generic language with engagement-specific language, pins every load-bearing claim to a source, tightens the headlines, and cuts.
- A human who is not the drafting consultant reads the artifact before it ships. That named reviewer is the entry point for Chapter 5's provenance discipline.
- The governing-thought discipline is the single hardest thing to automate and the single thing the consultant most carries. Hold it against the one-sentence test, the headline-only test, and the what-we-are-not-saying test on every draft.
- Jagged-frontier posture: lean on the model for volume and surface rewriting; hold the line on governing thought, truth, voice, and judgement.
