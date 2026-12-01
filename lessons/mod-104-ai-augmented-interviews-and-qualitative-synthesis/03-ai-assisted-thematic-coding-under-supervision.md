# Chapter 3 — AI-Assisted Thematic Coding Under Supervision

> *A theme is not a finding until a raw quote proves it existed in a real conversation. The model proposes; the consultant verifies every theme traces back to the transcript; confabulated themes are purged before they reach a page anyone reads.*

## Motivation

Thematic coding is the move that turns a pile of interview transcripts into the patterns that make a finding possible. In the classical qualitative-research canon — Braun & Clarke's reflexive thematic analysis; Saldaña's coding manual; Miles, Huberman & Saldaña's qualitative data-analysis handbook — the move is a disciplined human read: open-code the transcripts, cluster codes into candidate themes, test each theme by returning to the data, write up the themes with illustrative quotes and their provenance. Done well, it is defensible and slow. Done badly, it is a vibes-based "what I remember hearing" exercise with quotes retro-fitted around the memory.

The AI-augmented form of the move is tempting because the mechanical layer — reading many transcripts, surfacing candidate codes, clustering into candidate themes — is precisely the shape of work the current frontier models do quickly. It is dangerous because the specific failure mode of these models is also close to the specific failure mode of bad thematic coding: producing a plausible, well-phrased theme that no actual interviewee ever quite said, with a confabulated or lightly-paraphrased quote attached as "evidence" that stands up to a casual read and fails under a close read.

The operating rule for this chapter follows:

> **No AI-proposed theme enters a finding, a per-interview summary, or an exhibit until every quote supporting it has been verified verbatim against the transcript, every quote is attributed to a specific timestamp or passage, and every theme can be traced back to a raw passage in at least one interview.**

That is the direct interview-corpus instantiation of the verification invariant from [`mod-103/02`](../mod-103-ai-augmented-research-and-competitive-intelligence/02-source-triangulation-and-the-verification-loop.md), specialised for qualitative data. This chapter is the discipline that operates it.

## Core concepts

### The five-step coding loop under AI supervision

The loop has five steps. It runs per interview (for per-interview summaries) and also across the corpus (for cross-interview themes). The shape is the same at both scopes.

1. **Prepare the transcript corpus.** Clean (speaker attribution, obvious artifacts); confirm the scrubbed sections from [Chapter 2](02-consent-data-handling-and-the-ethics-of-ai-assisted-interviews.md) are out; produce the version-stamped file that will go into the AI tool.
2. **Commission the model** with the hypothesis-aware Shape B corpus-grounded prompt (below). The output is a candidate code list and candidate theme clusters, each with verbatim-quoted anchoring passages and their timestamps / page locators.
3. **Verify the quotes verbatim, one at a time.** Open the transcript; find the quote; confirm word-for-word match; confirm the surrounding context does not change the meaning. Any quote that does not match exactly is flagged and either fixed (where the model dropped or changed a word) or dropped (where the model confabulated it).
4. **Verify the theme traces back.** For each candidate theme, confirm at least one verbatim-verified quote supports it and that the quote's surrounding context actually bears the theme's meaning (not a near-meaning the model slid into). A candidate theme with no verified-verbatim support is a *confabulated theme* and is purged. A theme that stands on exactly one quote from exactly one interview is kept but marked as *single-anchor*; cross-interview themes need multiple anchors.
5. **Write up the kept themes** with their quotes, speaker-role attribution, timestamps, and the explicit sub-branch of the issue tree they inform. Draft in the model's voice if useful; rewrite in the consultant's voice; file.

The loop is deliberately conservative on one axis — every quote verified verbatim, every theme traced to data — and deliberately fast on the orthogonal axis — the model is the drafting instrument throughout, which is cheap. The "under supervision" phrase in the chapter title is literal: the model does the drafting; the consultant supervises the ground-truth check.

### Shape B specialised for interview corpora

The Shape B corpus-grounded prompt from [`mod-103/01`](../mod-103-ai-augmented-research-and-competitive-intelligence/01-commissioning-the-ai-research-assistant-stack.md) carries almost verbatim; the specialisation is that the corpus is one or many interview transcripts and the output is coded themes with quote-level anchors.

#### Shape B-interview — single-interview coding

Used to produce the candidate code set and candidate themes for one interview. The target output is a structured artifact: a code list, a theme list, and a direct-quote list with timestamps.

```
Role: qualitative-coding analyst grounded strictly in the uploaded
transcript. You do not draw on any general knowledge beyond this
transcript.

Context:
- Engagement charter one-liner: {one line}
- Issue-tree branch(es) this interview was designed to pressure-test:
  {branch + sub-branch(es) verbatim}
- Hypothesis under test: "{if the answer is X, what we expect to see /
  not see}"
- Interviewee role: {role, non-attributed}
- Record-status posture: {non-attributed-with-role / non-attributed-
  non-quoted / etc., from the Chapter 2 script}

Task:
1. Produce an initial code list: short, specific labels (3-7 words each)
   for distinct things the interviewee said. Avoid interpretive labels
   that go beyond the text.
2. Cluster the codes into candidate themes (3-8 themes typical).
3. For each candidate theme: name the theme; name the codes that cluster
   into it; give 2-4 verbatim anchoring quotes from the transcript, each
   with an exact timestamp (e.g., [00:14:32]) or page/line locator.
4. Flag themes with a "disconfirming-signal" marker when the interviewee
   said something that directly weakens the hypothesis under test.

Output:
# Codes
- {code} — [timestamp]
- ...

# Candidate themes
## Theme A: {name}
- Codes: {list}
- Quotes:
  - "{verbatim passage}" — [timestamp], speaker role
  - "{verbatim passage}" — [timestamp], speaker role
- Relation to hypothesis: supporting / disconfirming / orthogonal
- Single-anchor warning: yes / no

## Theme B: ...

# Passages scrubbed under Chapter 2
- {timestamp range}: {reason, e.g. off-the-record}

Negative constraints:
- Do not paraphrase inside a quote. If the exact wording is awkward,
  include the awkwardness; the verbatim text is the artifact.
- Do not cite a timestamp you cannot anchor to a specific passage.
- Do not generate a theme that is not supported by at least one
  verbatim-quoted passage in this transcript.
- Do not introduce a code or theme name that imports external framework
  vocabulary the interviewee did not use ("digital transformation",
  "AI-first culture"), unless the interviewee used it; keep the
  interviewee's own words where possible.
- Do not conclude anything about the engagement's overall thesis; your
  job is coding and theming of this transcript, not synthesis.
```

#### Shape B-corpus — cross-interview coding

Run once a bundle of per-interview coded outputs exists (typically 5–15 interviews). The target is themes that *recur* across interviews, with the per-interview provenance preserved.

```
Role: qualitative-coding analyst grounded strictly in the uploaded
per-interview coded summaries. You do not draw on general knowledge
beyond these artifacts.

Context:
- Engagement charter one-liner: {one line}
- Issue-tree branches these interviews pressure-test: {list}
- Hypothesis set under test: {list}
- Interview set: {list of interview IDs + roles + non-attributed
  identifiers}

Task:
1. Identify cross-interview themes: themes that recur in two or more
   interviews with verbatim-verified quotes in each.
2. For each cross-interview theme: name it; list the interviews it
   recurs in, with one verbatim anchoring quote per interview; mark it
   as "convergent" (all speakers broadly agreeing) or "divergent"
   (speakers disagreeing — in which case give both sides).
3. Identify single-interview themes that are substantive but have not
   recurred (yet). Label them "single-anchor" and name why they may be
   outliers vs. yet-to-be-corroborated.
4. Produce the stakeholder-sentiment read: per theme, group speakers
   by sentiment (supportive / neutral / skeptical) with one anchoring
   quote per group.

Output:
# Cross-interview themes
## {theme name} — convergent / divergent
- Interviews: {ID1, ID2, ...}
- Quotes:
  - [{ID1}] "{verbatim passage}" — role, [timestamp]
  - [{ID2}] "{verbatim passage}" — role, [timestamp]
- Relation to hypothesis: supporting / disconfirming / orthogonal

# Single-anchor themes
## {theme name}
- Interview: {ID}
- Quote: "{verbatim}" — role, [timestamp]
- Note on why this is single-anchor so far

# Stakeholder sentiment
## {theme name}
- Supportive: {roles}; anchor quote: "{verbatim}"
- Neutral: {roles}; anchor quote: "{verbatim}"
- Skeptical: {roles}; anchor quote: "{verbatim}"

Negative constraints:
- Do not merge quotes across interviews into a composite.
- Do not infer sentiment from role alone; the quote has to carry it.
- Do not drop a divergent interview because it is a minority voice; the
  divergence is the finding.
- Do not generalise beyond the interview set; sampling strength and
  limits are called out in the per-interview summary, Chapter 4.
```

### The specific failure modes AI-assisted coding produces

These are the ones the five-step loop exists to prevent. Each is specific enough that you can scan for it.

- **The confabulated quote.** The model produces a plausible-sounding verbatim passage attributed to a timestamp that does not contain it (or contains something materially different). Catch: Step 3 of the loop — open the transcript, find the timestamp, read verbatim.
- **The slightly-paraphrased quote.** The quote is close to a real passage but a word is swapped, a hedge is dropped, or a double-negative is collapsed. Reads fine; fails the "would the interviewee recognise themselves" test ([Chapter 5](05-voice-of-customer-exhibits-and-when-to-delegate-to-the-analyst.md)). Catch: same as above — verbatim match is the bar, not "roughly the same thing".
- **The composited quote.** Two passages from different moments of the interview (or different interviews) are stitched into a single quote that reads as if the interviewee said it in one breath. Catch: Step 3 context check — the surrounding context in the transcript does not wrap the quote as given.
- **The confabulated theme.** The theme is well-phrased, plausible, and not grounded in the transcript — it imports an industry trope the model drew from training data, not something the interviewee actually said. Catch: Step 4 — the theme has no verbatim-verified quote supporting it, or the "supporting" quote does not actually bear the theme's meaning when read in context.
- **The framework-smuggled theme.** The theme imports vocabulary the interviewee never used ("AI-first culture", "data maturity stage 3", "digital transformation"). Sometimes these labels are useful consulting shorthand; often they are the model papering a specific, low-level quote with a consultancy cliché. Catch: cross-check the theme label against the interviewee's own words; if the interviewee did not use the vocabulary, strongly prefer rewriting the label in their language.
- **The sentiment-overreach.** The model infers a sentiment from role or tone beyond what the quoted words bear. Catch: the quote has to carry the sentiment; if the words are neutral and the sentiment label says "skeptical", the sentiment is interpolation, not data.
- **The single-anchor inflation.** One quote from one interview is promoted to a cross-interview theme because it would be a "good finding" if it were cross-interview. Catch: single-anchor themes are explicitly flagged in Shape B-interview output; promotion requires another verified anchor in another interview.

Keep a short running "purge log" per engagement, noting which themes were purged under which category. Patterns of purge (one tool over-produces composited quotes; another over-produces framework-smuggled themes) are diagnostic for how a particular tool is behaving this quarter and feed the AI-confabulation risk register for the engagement ([`mod-103/03`](../mod-103-ai-augmented-research-and-competitive-intelligence/03-the-ai-confabulation-risk-register.md)).

### The "verify every quote verbatim" discipline — operationally

The verbatim verification step is cheap per quote and non-trivial in aggregate (a theme with 4 anchors across 8 interviews is 32 verifications). A few patterns keep it tractable:

- **Side-by-side layout.** Transcript in one pane, model-proposed quote in another. Copy the verbatim passage from the transcript into the quote field; do not retype or trust the model's rendering. Where the two differ, the transcript wins.
- **Timestamp as the primary key.** The model is prompted to return a timestamp (or passage locator) per quote. Verification starts by jumping to the timestamp; if the model cannot give a specific anchor, treat the quote as a confabulation candidate.
- **Keep the elision marks honest.** When a long passage is quoted with ellipses, the elided section has to be benign — not a hedge or qualifying clause. An ellipsis that drops "but only in certain categories" from a quote that otherwise reads as universal is an edited-for-meaning cut, not a tidy-up.
- **Preserve awkwardness.** Real speech has filler and self-correction. Where the quote matters, the awkwardness is part of the authenticity. Where the exhibit can afford only a lightly cleaned version, do the cleaning explicitly and in a documented way (e.g., mark cleaned quotes with a footnote convention — see [Chapter 5](05-voice-of-customer-exhibits-and-when-to-delegate-to-the-analyst.md)).

### The role-ladder cut — what the consultant does vs. what the analyst does

The IC-level mechanics — running Shape B-interview over each transcript, doing the verbatim verification pass, cleaning the code list, drafting the per-interview summary — are the **analyst**'s work when the team includes a level-20 analyst (see [`mod-101/01`](../mod-101-role-ladder-and-engagement-contract/01-level-30-scope-and-the-ladder-around-you.md)). The consultant's work is to commission the coding (writing the context block; naming the hypotheses under test), to spot-check the verification (sampling quotes to confirm the verbatim check is real, not nominal), to **run Shape B-corpus across the bundle**, to decide which themes are load-bearing and which are noise, and to carry the themes into the per-engagement findings.

When the team does not include an analyst, the consultant does both roles. The clock gets tighter; the loop does not change. Where the clock makes the full verbatim-verification pass impossible for every quote, the discipline is to *reduce the number of quotes claimed*, not to reduce the verification depth per quote. A theme with two verbatim-verified quotes is stronger than a theme with six unverified ones, in a deliverable and under a client challenge.

### Divergent findings — the minority view is the data

A common failure mode in consulting synthesis is to average out dissent. "Most leaders say X" turns into "leaders say X" turns into a slide with a confident bullet that misses the one leader who said the opposite — who is often the one with the information that mattered. The Shape B-corpus prompt explicitly tags *divergent* themes; the consultant's job is to preserve the divergence rather than smooth it. This is the voice-of-stakeholder discipline anchored in [Chapter 5](05-voice-of-customer-exhibits-and-when-to-delegate-to-the-analyst.md) and in the honest-uncertainty discipline operated across [`mod-109`](../mod-109-honest-uncertainty-and-anti-hallucination/).

Operationally: if the matrix row ([Chapter 4](04-interview-to-insight-artifacts-summary-matrix-and-sentiment-map.md)) shows nine interviews aligning on a view and one interview disagreeing, the deliverable sentence should name both — "nine of ten interviewees described X; one, the {role}, described Y, citing {paraphrase}." The minority view's quote appears in the exhibit alongside the majority's. Sometimes the minority is wrong; sometimes they are the only person with a clear view of a specific constraint.

### Triangulation inside the corpus — two independent coding passes

A direct analogue to the two-independent-tools triangulation from [`mod-103/01`](../mod-103-ai-augmented-research-and-competitive-intelligence/01-commissioning-the-ai-research-assistant-stack.md) shows up inside qualitative coding. For load-bearing corpora, run Shape B-interview through *two independent tools* (a Claude run and a Gemini / NotebookLM run, for instance) and compare the proposed themes on the quote side. Where both tools surface the same theme with *different* verbatim anchors drawn from the same interview, triangulation is strong. Where both surface the theme with the *same* anchor only, the theme is anchor-dependent and needs a human read of the surrounding context. Where one tool surfaces a theme the other does not, the theme is a lead, not a cross-tool-corroborated finding.

The triangulation does not substitute for the verbatim-verification pass; it is a *filter* on which themes to spend the verbatim-verification budget on. The budget itself is the per-category depth setting from the confabulation risk register ([`mod-103/03`](../mod-103-ai-augmented-research-and-competitive-intelligence/03-the-ai-confabulation-risk-register.md)) specialised for interview content (where themes about *what someone said* are high-risk — the quote is the deliverable — and themes about *how many people said it* are even higher-risk because inter-interview counts are the easiest category for the model to drift on).

## Example: one theme through the loop

Return to the retailer example. Ten interviews have been conducted across merchandising, supply chain, finance, store operations, and IT. All ten transcripts are loaded into NotebookLM under the client-approved environment. Shape B-interview has been run per transcript; Shape B-corpus has been run across the bundle. One candidate cross-interview theme the model proposes:

> ***Theme: forecasting is distrusted because recent category launches were missed.*** Convergent across 6 of 10 interviews.

The model proposes four anchor quotes, one each from four of the six named interviews.

**Step 3 — verify each quote verbatim.**

- *Quote 1 (merchandising director, interview 02, [00:17:48]):* model gives *"we got the launch of the plant-based line completely wrong — the forecast was off by 40% on the first drop."* Transcript at that timestamp: *"we got the launch of the plant-based range completely wrong — the forecast was off by about forty percent on the first drop, and then we over-corrected."* Difference: *line → range*, *40% → about forty percent*, and the model dropped *"and then we over-corrected"*. Fix the wording to verbatim; note the dropped tail; decide whether the tail changes the theme — it does *not* on this one (over-correction is part of the same distrust pattern).

- *Quote 2 (supply-chain lead, interview 04, [00:31:02]):* model gives *"we stopped relying on the forecast after Q3 last year."* Transcript at that timestamp: *"we started leaning less on the system forecast after the Q3 miss last year — not stopped, just, less than we used to."* Difference: *stopped relying → leaned less*, and the model dropped the hedge *"not stopped, just, less than we used to"*. The dropped hedge changes the meaning materially; the model's rendering overstates the distrust. Fix to verbatim; mark the theme as still supported but *more softly* than the model proposed.

- *Quote 3 (finance director, interview 07, [00:08:14]):* model gives *"I don't look at the forecast anymore."* Transcript at that timestamp: finance director is talking about a different system entirely (the budget-vs-actual report), not the demand forecast. The model has misattributed the topic. The quote is real; it is on the wrong theme. Drop from this theme; flag for possible use on a different one.

- *Quote 4 (store-ops regional manager, interview 09, [00:44:21]):* no such passage exists at that timestamp (the timestamp sits in a passage about staff scheduling, not forecasting). Nearby timestamps do not contain the quoted sentence either. Likely a confabulated quote. Drop; add to the purge log under "confabulated quote".

**Step 4 — verify the theme traces back.** After Step 3, the theme is supported by quotes from two of the original four proposed interviews (02 and 04), with one quote materially softened. The model had claimed *6 of 10 interviews*; the verified count is *2 of 10 so far from the proposed anchors*. The consultant goes back to the other four interviews the model claimed as supporting (05, 06, 08, 10) and runs a transcript search for the theme's actual meaning (*"distrust of forecast after a missed launch"*). Two of the four have on-point passages the model had not quoted; two do not — the model had inferred support from an adjacent frustration (one about markdown rates, one about inventory shrink) that is a *different* theme.

**After the corrected pass.** The theme stands with verified anchors in 4 of 10 interviews — convergent among merchandising, supply chain, and operations; silent in finance and IT. The finding sentence becomes: *"Forecasting is distrusted among the merchandising, supply-chain, and store-operations leaders we interviewed; the distrust follows specific missed launches rather than the system's general track record. Finance and IT leaders did not raise this theme."*

**What the consultant does not do.** Keep the 6-of-10 claim because the model said it. Keep the composited "I don't look at the forecast anymore" quote on this theme because it is punchy. Drop the softened "leaned less, not stopped" hedge from the merchandising-adjacent quote. Any of those shortcuts is how a confabulated theme-with-count ends up on a slide the partner then has to defend to a client who will know their own data better than the consultant does.

**Logged.** Four purge-log entries from this single theme (one over-stated count, one over-stated quote, one misattributed topic, one confabulated quote). The purge log is retained in the research-log artifact ([`mod-103/05`](../mod-103-ai-augmented-research-and-competitive-intelligence/05-the-research-charter-and-the-research-log.md)) so the partner, and any later reviewer, can see exactly what the model proposed and what survived.

## Summary

- Thematic coding under AI supervision has one operating rule: no AI-proposed theme enters a finding, a summary, or an exhibit until every quote supporting it is verbatim-verified against the transcript, every quote is timestamp-anchored, and every theme can be traced back to a raw passage in at least one interview.
- The loop has five steps: prepare the transcript; commission the model with Shape B-interview (per transcript) or Shape B-corpus (across transcripts); verify every quote verbatim; verify every theme traces back to the data; write up the kept themes in the consultant's voice.
- The specific AI-failure modes to scan for: confabulated quote, slightly-paraphrased quote, composited quote, confabulated theme, framework-smuggled theme, sentiment-overreach, single-anchor inflation. Keep a purge log; patterns of purge are diagnostic.
- The verbatim-verification discipline is cheap per quote and non-trivial in aggregate. Tactics: side-by-side layout, timestamp as primary key, honest elision marks, preserve awkwardness.
- The role-ladder cut: IC-level coding mechanics are the analyst's work when the team includes one; the consultant commissions the coding, spot-checks the verification, runs the corpus-level pass, and carries themes into findings. When no analyst is present, reduce the number of claimed quotes rather than the verification depth per quote.
- The minority view is data: Shape B-corpus marks *divergent* themes explicitly. Preserve the divergence in findings; do not average dissent away.
- For load-bearing corpora, run coding through two independent tools and compare on the quote side. Triangulation inside the corpus is a filter on where to spend the verbatim-verification budget.
- [Chapter 4](04-interview-to-insight-artifacts-summary-matrix-and-sentiment-map.md) picks up the three interview-to-insight artifacts — per-interview summary, cross-interview matrix, stakeholder-sentiment map — that consume the verified themes this chapter has produced.
