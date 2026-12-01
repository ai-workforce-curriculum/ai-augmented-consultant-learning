# Chapter 3 — Demo Discipline: The Hostile-Reviewer Pre-Flight Pass

> *Before any partner or client exposure, the deliverable goes through a review pass conducted by a hostile reviewer — a reviewer who distrusts AI output specifically, and reads every slide looking for the three tells of AI-slop, over-confidence, and non-existent citations.*

## Motivation

The baseline norm (Chapter 1) and the per-category protocol (Chapter 2) raise the floor on honesty — they make it unlikely that an unverified AI-produced claim enters the deliverable. They do not, by themselves, catch the three failure modes that a hostile reviewer catches:

- **AI-slop paragraphs.** Fluent, well-formatted, content-light text that fills space without advancing the storyline. The paragraph says nothing wrong; it also says nothing. The slide reads shorter if the paragraph is removed. The engagement-partner's practised eye catches this instantly, and the client's does on the second read-through.
- **Over-confident ranges and ranges-without-ranges.** Point estimates where the underlying source is a range; ranges where the source is a single confidence-weighted guess; confidence words ("significantly," "substantially," "clearly") where the evidence does not support them.
- **Citations that do not exist, or exist but do not say what they are claimed to say.** The specific category Chapter 2 names; the pre-flight catches the surviving instances that leaked through.

The pre-flight is the review pass that specifically hunts these three failure modes, run **before** partner review. It is run by a named engagement-team member (often the consultant, sometimes an analyst pair, sometimes a cross-engagement second-reader from the firm) acting deliberately as a hostile reviewer — i.e., a reviewer whose prior is "this deck contains AI-output failures; find them." The point is not to be hostile in tone; it is to be hostile in epistemic stance.

Demo discipline, as a term, is borrowed from the engineering side: before a demo goes in front of a customer, the engineering lead rehearses it with the explicit goal of breaking it. The consulting analogue is the same. Before the deck goes in front of the client, the engagement team rehearses with the explicit goal of breaking it. The deck that survives its own hostile reviewer survives the client's.

## Core concepts

### The hostile reviewer's prior

The hostile reviewer reads from the following position, and the engagement team adopts the position deliberately for the duration of the pre-flight:

- *Every number on this deck is wrong until proved right.*
- *Every quote is a paraphrase in disguise until the recording is pulled up.*
- *Every citation is a confabulation until the link is clicked and the content is matched.*
- *Every "research shows" is a hedged guess until the research is named.*
- *Every paragraph is filler until a line can be cut from it without losing meaning.*
- *Every range is a point estimate wearing a range costume until the source is seen.*

The point of listing the prior is that the normal reviewer prior — "this was written by my colleague Priya and she's a careful analyst, so default to trusting it" — is the one that lets AI-slop through. The hostile prior temporarily suspends the collegial trust default. The collegial trust gets restored the moment the pre-flight completes; the pre-flight is a bounded ritual, not an engagement-culture stance.

### The three-pass structure

The pre-flight runs in three sequential passes over the same artifact. Each pass has a single focus. Separating them prevents the common failure mode where the reviewer notices one problem, fixes it, and misses two others on the same slide because their attention has moved.

**Pass 1 — the fluency pass: hunt AI-slop paragraphs.**

- Read each slide out loud, at reading speed.
- For every paragraph, ask: *what is the one claim this paragraph makes?*
- If the answer is "it introduces the next paragraph" or "it sets context" or "it's a bridge" — the paragraph is AI-slop. Cut or rewrite.
- If the answer is a real claim, ask: *could this paragraph be three sentences shorter?* If yes, cut.
- If the answer is "two or three claims smushed together," split into bullets so each claim is visible.
- Chart annotations and slide footers get the same treatment — they tend to be where AI-slop concentrates because the consultant's attention is on the chart.

The tells of AI-slop, in order of frequency:

- Sentences that start with a context-free "importantly," "crucially," "notably," or "it is worth noting that." Cut the opener; if the sentence still stands, keep it; if not, cut the sentence.
- Three-part parallel constructions that are decorative, not load-bearing: "across people, process, and technology" where only one of the three is actually in scope.
- "Significantly," "substantially," "meaningfully," "materially" used without a magnitude. If the magnitude is in the next line, move the word there or cut it.
- Sentences whose core verb is "represents," "reflects," "underscores," "highlights" without a concrete action — model-fluency filler.
- Lists that could be one sentence; sentences that should be a list; both appear.

**Pass 2 — the honesty pass: hunt over-confidence.**

- Read each slide looking at every quantitative claim, every forecast, every superlative, and every confidence word.
- For every number, ask: *does it have a year, a scope, and a source on the slide (or in the footer)? Is the year the right year for the client's decision horizon?*
- For every range, ask: *is this the source's range, or did we narrow it? If we narrowed, is the narrowing named and defended?*
- For every forecast, ask: *is the methodology named — bottom-up, top-down, expert-panel, extrapolation? Is the central scenario distinguished from the point estimate?*
- For every "research shows," ask: *whose research, in what year, with what sample, published where? If none of those are on the slide, add them or remove the claim.*
- For every superlative ("the largest," "the fastest," "the first," "the only"), ask: *in what category and scope? Is the counter-example on my mind? If I am unsure, drop to a hedged claim.*
- For every causal word ("drives," "causes," "leads to," "unlocks"), ask: *is the evidence causal, or correlational? If correlational, change the verb.*

The honesty pass is the one that most often sends the engagement back to re-open the primary source. That is the point. It is also the pass most often shortened under time pressure, which is why Chapter 5's sign-off chain requires a named reviewer-of-record for it.

**Pass 3 — the citation pass: hunt confabulated references.**

- Walk every citation on every slide, in the footer, in the appendix.
- For each: *does the link open? Does the page it opens to contain the referenced content? Is the content what we say it is?*
- For quotes: *is there a timestamp, a page, or a paragraph index? Is the quoted text verbatim?*
- For case citations and enforcement actions: *does the docket exist? Does the decision say what we say it says?*
- For regulatory text: *is the article number right? Is it the current (non-superseded) version?*
- For academic references: *is the DOI / arXiv ID valid? Is the quoted conclusion what the paper concludes?*

The citation pass is the one most often done in a hurry. The rule for the pre-flight: **if the link does not open or the content does not match, the citation is cut on the spot and the claim is either re-sourced or dropped.** Not noted for later — fixed immediately. Later-fix lists are where surviving confabulations live.

### The hostile-reviewer prompt

Paired with the three-pass structure is a model-side scaffold: a prompt the consultant or analyst runs to generate the hostile reviewer's first-pass findings. The model is not the hostile reviewer — a human is — but the model is a useful bulk-scan assistant that produces candidate findings, which the human then confirms or dismisses.

A working prompt skeleton:

> *You are a senior review partner at a top-tier consulting firm. You are reading a deck from a team you have not worked with before. You are specifically sceptical of AI-assisted drafting. Read the attached slide (or slide text) and return findings in three sections.*
>
> *Section 1 — AI-slop candidates. List every paragraph, sentence, or chart annotation that reads as fluent but content-light. For each, explain in one line why it looks like slop and suggest a one-line replacement or a cut.*
>
> *Section 2 — Over-confidence candidates. List every number, range, forecast, superlative, and causal claim that may be stated more confidently than the evidence supports. For each, name the specific phrase and the specific concern.*
>
> *Section 3 — Citation candidates. For every citation, note whether the link works, whether the content matches the claim, and whether the article / section / page is specific enough to be verified. Flag any citation that cannot be verified from the material visible.*
>
> *Be adversarial in your reading. Assume I want to find problems. Do not reassure me the deck is fine.*

Two usage rules:

- **The model-generated findings are a draft** under the Chapter 1 norm. The human reviewer confirms or dismisses each finding; nothing in Section 3 is "fixed by the model" (that is, nothing is edited into the deliverable based on the model's finding) without the human doing the edit and re-verifying.
- **The model's dismissal is not reassurance.** A model that returns "no AI-slop found" is not evidence of no AI-slop. The human still runs Pass 1. Models under-report findings when the surface they are reading is itself model-generated — the instruction-tuning that makes them helpful has a slight bias toward endorsing text that looks well-formed.

### What the pre-flight is not

Three scopings matter. The pre-flight is not:

- **A substitute for the per-category verification in Chapter 2.** The verification is upstream and claim-level; the pre-flight is downstream and slide-level. The pre-flight exists to catch the surviving confabulations that leaked past verification, plus the AI-slop and over-confidence that verification does not look for.
- **A substitute for partner review.** The pre-flight precedes partner review; partner review remains a load-bearing step in which the partner reads the deliverable with engagement-domain judgement that nobody else on the team has. The point of the pre-flight is that the partner reads a deck that has already been purged of AI-slop and confabulation, so partner attention is spent on the real strategic review, not on obvious hygiene.
- **A culture of adversarial collaboration.** The hostile stance is bounded to the ritual. Between pre-flights, the engagement team collaborates normally. A team that runs hostile-reviewer tone across all interaction burns out; a team that runs a hostile pre-flight once per deliverable protects the deliverable.

### Who runs the pre-flight

Three operating patterns, chosen by engagement size and criticality.

- **Solo pre-flight.** Consultant reads the deck, playing the hostile reviewer themselves. Appropriate for internal-draft reviews and low-stakes read-outs. Weak against the consultant's own blind spots — the consultant will not catch AI-slop they wrote.
- **Pair pre-flight.** Consultant and analyst swap decks and each runs the three passes on the other's slides. Appropriate for most engagements. Catches blind spots; adds ~2 hours.
- **Cross-engagement pre-flight.** A second consultant from an adjacent engagement runs the three passes as a fresh reader. Appropriate for high-stakes read-outs (board, regulator, client CEO) and the final steering-committee deck. Catches the deepest blind spots because the reviewer does not share any model-produced priors with the authoring team; adds 3–4 hours.

The engagement's demo-discipline policy (encoded in the artifact from Exercise 02) names the pattern for each deliverable type.

### The three categories of finding

Pre-flight output lands in one of three categories, and the team handles each differently:

- **Cut.** The claim is wrong, the paragraph is slop, or the citation does not resolve. The content is removed; the storyline is checked for re-ordering. No negotiation.
- **Rewrite.** The claim is defensible but the current wording over-reaches or is slop. The content is rewritten; the rewrite is logged in the ledger (because the rewrite itself is an AI-adjacent act and Chapter 5 tracks it).
- **Re-source.** The claim is important and probably true, but the source does not stand up. The analyst re-opens the primary-source search; the partner review date may need to shift. This is the most expensive outcome; it is the one the pre-flight is designed to surface *before* partner review, when shifting the date still costs hours, not an incident report.

The rule for borderline findings: when in doubt, cut. The cut is reversible; shipping is not. A slide with two defensible claims lands better than a slide with four claims where one is borderline.

### Running the pre-flight on a tight timeline

The typical pre-flight on a 20-slide steering-committee deck takes 2–4 hours for the pair-pattern. That assumes the per-category verification (Chapter 2) was done upstream and the pre-flight is finding the residual issues. If the per-category verification was skipped or rushed, the pre-flight becomes a verification pass and takes 1–2 days, which is the cost of skipping upstream.

Three shortcuts to resist, because each one preserves the ritual's name but loses its function:

- **"Just skim the deck."** The three passes are three separate attention modes. Skimming collapses them into one and misses the honesty pass's over-confidence catch.
- **"Trust the model's hostile review."** The model is a bulk-scan, not a reviewer. The human runs the passes; the model's output is one input.
- **"Skip Pass 3 because we already verified."** Confabulated citations slip through verification when the analyst copies the citation from the research log into the deck and the deck's footer loses the year. The citation pass catches that.

The one shortcut worth taking on a true emergency timeline: narrow the pre-flight to the exhibits that carry the governing thought and the top three executive-summary numbers. The rest of the deck gets a Pass-3-only citation sweep. The ledger (Chapter 5) notes the narrowing so the next partner cycle re-does the full pass.

## Example: the pre-flight on a six-slide read-out

The read-out is the Thursday-morning progress update to the client's steering committee. Six slides: cover, TL;DR, workstream status, exhibit 1 (market sizing), exhibit 2 (competitive positioning), next steps.

| Pass | Finding | Category | Outcome |
|---|---|---|---|
| 1 | TL;DR slide: paragraph "the market is experiencing significant and sustained change driven by multiple structural factors" | AI-slop | Cut; TL;DR re-written to three bullets each with a number |
| 1 | Workstream-status footer: "comprehensive analysis is underway across all identified priority dimensions" | AI-slop | Cut; footer rewritten as concrete workstream list |
| 2 | Exhibit 1: TAM figure "approximately \$88B" | Over-confidence — missing year and source on slide | Rewrite: add "2023 (IBISWorld)" to the figure caption |
| 2 | Exhibit 1: SAM claim "~30% of TAM, serviceable" | Over-confidence — no defense for the 30% | Rewrite: 25–35% range with the two bracketing methodologies named in a footnote |
| 2 | Exhibit 2: "the only vertically integrated competitor" | Over-confidence — superlative without category scope | Rewrite: "the only top-five player operating full vertical integration across procurement and fulfilment" |
| 3 | Exhibit 1 citation: "IBISWorld 2023" | Under-specified citation | Fix: add report ID + direct link |
| 3 | Exhibit 2 citation: "industry analyst consensus" | Non-existent citation | Cut: replace with the two named analyst-house reports or drop the "analyst consensus" framing |

Seven findings on six slides. Two cuts, five rewrites, one re-source (the Exhibit 2 analyst-consensus citation is replaced with two actual citations). Pre-flight runtime: 90 minutes, pair-pattern. Partner review next morning spends its hour on whether the storyline supports the engagement's hypothesis, not on whether the deck has slop in the footers.

## Summary

- The hostile-reviewer pre-flight is the review pass specifically targeting the three AI-adjacent failure modes: AI-slop paragraphs, over-confident claims, and confabulated citations.
- The reviewer adopts a bounded hostile prior for the duration: default-distrust until proved otherwise. The culture outside the ritual is normal.
- The pass runs in three sequential moves: fluency (AI-slop), honesty (over-confidence), citations (resolve-and-match). Separating them prevents attention loss.
- A paired model prompt is a useful bulk-scan assistant; the human still runs the passes and still decides.
- The pre-flight is not a substitute for Chapter 2 verification or partner review; it sits between them.
- Three operating patterns — solo, pair, cross-engagement — chosen by the stakes of the deliverable. The engagement's policy names the pattern per deliverable type.
- Findings resolve to one of three outcomes — cut, rewrite, re-source — and the rule for the borderline is cut.
- On a tight timeline, narrow the pre-flight to the exhibits that carry the governing thought and the top executive-summary numbers; the ledger notes the narrowing.
