# Chapter 4 — Interview-to-Insight Artifacts: Per-Interview Summary, Cross-Interview Matrix, Stakeholder-Sentiment Map

> *Three artifacts carry every interview from conversation to finding. Each preserves the raw-quote provenance back to a transcript. If a finding on a slide cannot be walked back to a quote in a specific interview in one click, the finding has not earned the slide.*

## Motivation

[Chapter 3](03-ai-assisted-thematic-coding-under-supervision.md) produces verified themes with verbatim-quoted anchors. The themes are not, yet, usable in a client-facing deliverable. They need to be assembled into shapes that a partner can review, a steering committee can read, and a hostile reviewer can audit. This chapter is the three durable artifacts that do that work:

- The **per-interview summary** — one artifact per interview, consumed by the engagement team and (sometimes) shared back with the interviewee for correction.
- The **cross-interview synthesis matrix** — one artifact per engagement, listing every substantive theme as a row, every interview as a column, every cell as a provenance anchor.
- The **stakeholder-sentiment map** — one artifact per engagement, laying stakeholders out along sentiment and influence axes with anchoring quotes.

All three are shaped so that the raw-quote provenance is *preserved in the artifact*, not left behind in the coding working-files. The invariant from [Chapter 3](03-ai-assisted-thematic-coding-under-supervision.md) — every quote traces to a transcript at a specific timestamp — rides through here into the artifacts a partner reviews.

The per-interview summary is where AI leverage pays off most cleanly (fluent structured drafting over a transcript); the matrix and the map are where consulting judgement does the heavier work (which rows are findings, which columns are stakeholders of record, which sentiment is read vs. inferred). The chapter treats each in turn.

## Core concepts

### The per-interview summary — shape, length, and provenance

The per-interview summary is a short document — one to two pages — produced immediately after the call. Its audiences are the engagement team (for synthesis) and, where the engagement permits it, the interviewee (for a correction check). Its shape is deliberately stable across interviews so that the engagement team can read five in a row and spot patterns.

A typical shape:

- **Header.** Interview ID (slug and date); interviewee role (non-attributed per the consent posture); interviewer and scribe; duration; recording / transcript file reference; record-status posture; link to the discussion-guide prep file and the original transcript.
- **Context block (3–5 lines).** Charter one-liner; issue-tree sub-branch(es) this interview pressure-tested; hypothesis under test; anything the engagement team should know before reading further (a specific sensitivity; a scrubbed section; an unusual framing in the interviewee's own words).
- **Themes (3–6).** Each theme is a short named thesis (not a question), 1–3 sentences in prose, with 1–3 verbatim quotes as inline evidence. Every quote has its timestamp. Every theme is marked as *supporting / disconfirming / orthogonal* relative to the hypothesis under test.
- **Signals and disconfirming notes.** Any moment where the interviewee said something that specifically weakens the engagement's current thesis, surfaced as its own short section rather than buried in a theme.
- **Follow-ups and open threads.** Questions left unanswered; names the interviewee suggested we should also interview; documents they offered to send; any correction they asked us to make after the fact.
- **Provenance line.** The one-line *how to walk this back*: *"Verified against transcript {ID}, version {v}, on {date}, by {name}. Model-drafted and consultant-rewritten. Quotes verbatim with timestamps."*

Two length constraints:

- **One to two pages.** The summary is for reading, not for storage. The transcript is the storage. If the summary runs past two pages, the themes are not themes yet; they are a long paraphrase.
- **Every claim traces to a quote.** No sentence of the form *"the interviewee thinks X"* appears without a quote supporting it. Where the interviewee did not say something explicitly but the inference is useful, the summary says *inferred* in those words — *"inferred from X and Y; the interviewee did not say this directly."* This is the discipline from [`mod-109`](../mod-109-honest-uncertainty-and-anti-hallucination/) carried into the summary.

#### Drafting the per-interview summary with AI

The model draft happens via Shape B-interview from [Chapter 3](03-ai-assisted-thematic-coding-under-supervision.md), followed by a short Shape E prompt below to convert the coded output into the summary shape. The verbatim-verification pass runs *before* the summary is treated as drafted; the consultant's rewrite in their own voice runs *after*.

```
Shape E — Per-interview summary prompt (runs after Shape B-interview)

Role: writer producing a per-interview summary for an engagement team.
You are drafting over the verified coded output from a prior step. You
do not invent quotes or themes that are not in the coded output.

Context:
- Engagement charter one-liner, issue-tree sub-branch(es), hypothesis
  under test — all as in Shape B-interview.
- Verified coded output: {Shape B-interview output, with verbatim
  verification applied and purged themes removed}.
- Target length: 1-2 pages.
- Target audience: engagement team (internal) and, with correction
  check, the interviewee.

Task:
Draft the per-interview summary in the shape below:
- Header
- Context block (3-5 lines)
- Themes (3-6), each 1-3 sentences in prose, with 1-3 verbatim quotes
  inline, timestamps carried through, supporting / disconfirming /
  orthogonal marker
- Signals and disconfirming notes
- Follow-ups and open threads
- Provenance line

Negative constraints:
- Do not introduce quotes or themes beyond those in the verified coded
  output.
- Do not add consultant interpretation beyond what the quotes carry;
  leave interpretation for the engagement-team synthesis step.
- Use the interviewee's own words in theme labels where possible.
- Where the consent posture excludes direct quotation, replace the
  quote with a paraphrase explicitly labelled "paraphrase (not for
  verbatim use)".
```

#### Shipping the summary back to the interviewee (optional but usually right)

Where the consent posture allows, share the per-interview summary back with the interviewee within 1–3 days of the call and ask them to correct anything that mis-represents them. This is a short email — *"attaching our summary of our conversation on {date}; please read for anything we have mis-captured and reply with corrections; we'll treat non-reply by {date + 5 business days} as 'no corrections', and we will come back to you specifically before quoting you by name or in an identifying way in the final deliverable"* — and it does three things: (1) it catches misquotation while it is still cheap to fix; (2) it builds trust with the interviewee by showing them the record; (3) it pre-earns the interviewee's goodwill for the Chapter-5 recognition test on the final exhibits. Some engagements (regulator-side interviews; adversarial ones) explicitly do not share back; the consent script names which.

### The cross-interview synthesis matrix — rows, columns, and cells

The matrix is the engagement-level artifact where themes are consolidated. It is a table, maintained as a working file through the interview phase, that reaches the following shape:

- **Rows.** Substantive themes, one per row. Each row carries: theme name (in the interviewees' own language where possible), issue-tree sub-branch the theme informs, convergent / divergent marker, and overall *strength* (e.g. *strong* if cross-interview with ≥ N verified anchors, *moderate* if ≥ 2 anchors with variation, *weak* / *single-anchor* if 1 anchor so far).
- **Columns.** Interviews, one per column, with interviewee role (non-attributed) as the column header and the interview ID in a sub-header.
- **Cells.** A cell at the intersection of a theme and an interview carries one of: *empty* (the interview did not raise this theme), *quote* (verbatim snippet, with timestamp; the cell is the anchor), *paraphrase* (the theme arose but the consent posture excludes direct quotation), *disconfirm* (the interviewee raised this theme and *contradicted* the convergent reading — the quote is the counter-evidence).
- **Right-hand column.** The *finding sentence* that the row will carry into the deliverable, with a sub-cell for the exhibit footnote in the Chapter 5 voice-of-stakeholder exhibit shape.

The matrix is maintained in a workpaper format — a spreadsheet, a Markdown table in a shared repo, a Notion table — and is the consultant's primary tool during the synthesis phase. It is *not* a client-facing artifact; the exhibits in [Chapter 5](05-voice-of-customer-exhibits-and-when-to-delegate-to-the-analyst.md) are derived from the matrix rows that have become findings.

#### A sketch of the matrix structure

The literal shape, with placeholder fillers so the structure reads at a glance:

| Theme | Branch | Convergence | Strength | Interview 01 (CFO) | Interview 02 (Merch Dir) | ... | Interview 10 (IT lead) | Finding sentence (draft) |
|---|---|---|---|---|---|---|---|---|
| Forecast distrusted after missed launches | Data readiness / model trust | Convergent | Strong (anchors in 4 of 10) | empty | *"we got the launch of the plant-based range completely wrong..."* [00:17:48] | ... | empty | Forecasting distrust among merch, supply, and ops leaders follows specific missed launches rather than general track record. |
| Data ownership is unclear for forecasting inputs | Data readiness / governance | Convergent | Moderate | *"we don't have a single person who owns the demand data end-to-end..."* [00:22:03] | *"finance owns the P&L view; merchandising owns the SKU view; nobody owns the forecast view."* [00:35:11] | ... | *paraphrase (not for verbatim use)* | No single owner for forecasting-input data across the leadership team interviewed. |
| Store ops want simple overrides, not better models | Operator interface | Divergent | Moderate | empty | empty | ... | *"the model could be perfect and I still need a one-click override."* [00:51:04] — *disconfirm against* "better model ⇒ better adoption" | Store ops leaders want override-first UX; model fidelity is not their binding constraint. |

Three practical notes on the matrix:

- **Themes that do not fill multiple cells are not findings.** Single-anchor rows are useful leads and sometimes become follow-ups; they do not carry a *finding* on their own without additional evidence.
- **Divergence is preserved as its own cell state.** The matrix does not flatten disagreement into a count of yes-votes; a disconfirm cell is a different kind of row than an empty cell.
- **Every quote in the matrix came from the verbatim-verification pass of [Chapter 3](03-ai-assisted-thematic-coding-under-supervision.md).** No cell contains a quote that has not been verified against its transcript.

#### Shape F — Prompt for drafting matrix updates after a new interview

When the matrix is partway through the engagement and a new interview has been coded, the model is a reliable drafter for *incremental* matrix updates (does this interview add quotes to existing rows; does it propose a new row; does it strengthen or weaken existing rows). The verification still goes to the consultant.

```
Role: synthesis analyst grounded in the current matrix and the newly
coded interview output. You update the matrix only; you do not change
findings sentences without being asked.

Context:
- Current matrix: {paste the current matrix as table}.
- Newly coded interview: {Shape B-interview output for the new
  interview, verbatim-verified}.
- Branches and hypotheses under test: {as in earlier shapes}.

Task:
1. For each existing matrix row, propose whether this new interview
   adds a quote (give verbatim + timestamp), a paraphrase (given consent
   posture), a disconfirm, or should remain empty.
2. Propose any *new* rows that this interview surfaces — themes not yet
   on the matrix with verbatim-quoted evidence from this interview.
   Mark each new row as single-anchor.
3. Propose strength updates on existing rows based on the new anchors
   (moderate -> strong when crossing the Nth anchor threshold; etc.).

Output:
- A patch to the matrix as a list of row-level changes, in the form:
  - Row {name}: add cell {interview ID} with "{verbatim}" [timestamp]
    OR add row {name} with cell {interview ID} with "{verbatim}"
    [timestamp]
    OR update strength on row {name} from {X} to {Y} because {reason}.

Negative constraints:
- Do not merge or split existing rows without being asked.
- Do not change finding sentences; those are the consultant's call.
- Do not invent cells; empty is a valid answer.
```

The consultant applies the patch by hand after spot-checking the proposed quotes against the new transcript. The model's proposed patch and the applied patch are both retained in the engagement log; the patch history is the audit trail for how the matrix grew.

### The stakeholder-sentiment map — axes, anchors, and the "map as exhibit vs. map as working-file" distinction

The stakeholder-sentiment map is a visual artifact — typically a two-axis plot — that shows where each stakeholder sits on sentiment (e.g., *skeptical / neutral / supportive* of the engagement's thesis) and some orthogonal axis the engagement cares about (typically *influence over the decision*; sometimes *proximity to the operating constraint*). Each plotted point is a stakeholder; each carries a one-line role label and at least one anchoring quote from that stakeholder's interview.

The map comes in two forms with very different standards:

- **Map as working-file.** For internal use by the engagement team. Named stakeholders; role-level attribution fine; detailed anchoring quotes beside each point. Used for stakeholder-management planning and for sequencing the remaining interviews. Non-attributed in the client-facing version.
- **Map as exhibit.** For a client-facing deliverable. Non-attributed (roles only — and sometimes role-categories, if the role alone is identifying); anchoring quote carried as a short pull-quote per quadrant; axes explicitly labelled; sample size and inclusion criteria on the exhibit footnote. The recognition-test discipline from [Chapter 5](05-voice-of-customer-exhibits-and-when-to-delegate-to-the-analyst.md) governs whether a given interviewee's position on the map can be shown at all.

Two specific risks to watch:

- **Sentiment-overreach.** The sentiment label has to be carried by the interviewee's own words. If the quote reads *"I'm not opposed, but I need to see the data first"*, the interviewee is *neutral-conditional*, not *skeptical*. The sentiment categories should be few and defined; three (*supportive / neutral / skeptical*) is often enough.
- **Position-from-role.** It is tempting to place a CFO as *skeptical* because CFOs are "usually" skeptical. The map is a map of *what people actually said*, not of role priors. Use the quote, every time.

The AI move on the map: the model is useful for an initial sketch (given the per-interview summaries and the sentiment-labels from Shape B-corpus, propose a plot with each interview placed and anchored). The consultant verifies the placement against the quote and adjusts.

### Keeping the three artifacts in sync — the single-anchor-at-the-bottom discipline

The three artifacts together describe the same evidence from three angles. The discipline that keeps them coherent is simple: **the transcript is the bottom; every claim in every artifact can be walked back to a specific passage in a specific transcript in one click**. In practice:

- The per-interview summary cites timestamps inside the file.
- The matrix cell holds the verbatim quote and the timestamp.
- The stakeholder-sentiment map carries the anchoring quote and the interview ID.

A partner, picking up a finding on a client-facing slide, should be able to walk: *slide → exhibit footnote → matrix row → matrix cell with timestamp → transcript passage*. If the chain breaks anywhere, the discipline has broken; most often the break is in the matrix cell (a model-proposed quote that was not verbatim-verified made it in) or in the summary (a theme was imported from a cross-interview model pass without a specific quote in this interview actually bearing it).

A short, boring audit — pick three random findings on the eventual deck; walk each back to a transcript passage; time yourself — is one of the single highest-value quality checks a Level-30 consultant can run on an interview-heavy engagement. [`mod-109/05`](../mod-109-honest-uncertainty-and-anti-hallucination/) frames the audit at the engagement-team sign-off layer; this chapter's job is to make the audit possible by shape of artifact.

## Example: the matrix growing across three interviews

Return to the retailer. Interviews 01 (CFO) and 02 (merchandising director) have been coded, verbatim-verified, and summarised. The initial matrix has four rows from the first two interviews:

- *Forecast distrusted after missed launches.* Anchored in interview 02.
- *Data ownership is unclear for forecasting inputs.* Anchored in interviews 01 and 02.
- *Analytics teams have limited access to supplier-side data.* Anchored in interview 01.
- *Governance would need a single data-owner role.* Anchored in interview 01.

Interview 03 is a supply-chain director. Shape B-interview is run against the transcript; verbatim verification is done; Shape B-interview output is handed to Shape F. The model proposes the patch:

- Row *forecast distrusted after missed launches*: add cell for interview 03 with *"we started leaning less on the system forecast after the Q3 miss last year — not stopped, just, less than we used to."* [00:31:02]. (This is the exact passage that was softened from the model's first rendering in the Chapter 3 worked example; here the verbatim is preserved.)
- Row *analytics teams have limited access to supplier-side data*: add cell for interview 03 with *"when a supplier changes their ship-cadence we hear about it in a weekly meeting; the data doesn't flow anywhere systematic."* [00:19:44].
- New row *EDI data is available but not integrated with forecasting inputs*: anchored at interview 03 *"we have all the EDI feeds — we just don't put them in front of the forecasting team."* [00:27:08]. Mark as single-anchor.
- Strength update: row *data ownership is unclear for forecasting inputs* moves from *moderate* to *strong* (three anchors across three roles).

The consultant spot-checks the three proposed quotes in the transcript, applies the patch by hand to the matrix, and updates the finding-sentence draft on the *data ownership* row — the sentence now names supply chain as an additional corroborating role.

**Effect on the sentiment map.** The supply-chain director's point on the map is placed at *neutral-conditional* (the "leaning less, not stopped" quote carries the sentiment); the anchoring quote is attached. The CFO's point is placed at *supportive-with-governance-caveats* (based on earlier quotes); the merchandising director's is placed at *supportive-with-forecasting-skepticism*.

**Effect on the per-interview summary.** Each interview's own summary is unchanged; the matrix is what grew. The three summaries, read together with the matrix, make the engagement-team synthesis conversation a conversation about *rows that have crossed the strength threshold* rather than about *who said what*.

**What the consultant does not do.** Let the model's Shape F patch bypass spot-checking. Accept the single-anchor row as a finding before more interviews corroborate. Promote the *forecasting-skepticism* sentiment on the sentiment map based on role rather than quote. Any of those shortcuts weakens the bottom-to-top provenance chain the three artifacts exist to preserve.

## Summary

- Three artifacts carry interviews from conversation to finding: the per-interview summary (one per interview, 1–2 pages, header / context / themes / disconfirming notes / follow-ups / provenance line); the cross-interview synthesis matrix (rows = themes, columns = interviews, cells = quotes / paraphrases / disconfirms / empty); the stakeholder-sentiment map (two-axis plot with anchoring quotes per point).
- Every claim in every artifact is traceable to a specific transcript passage at a specific timestamp. The provenance chain *slide → exhibit footnote → matrix row → matrix cell → transcript* is what a partner should be able to walk in one click.
- The per-interview summary is where AI drafting pays off most cleanly (Shape E over the verified Shape B-interview output). Share back to the interviewee for correction where the consent posture allows.
- The matrix is maintained as a workpaper, grown incrementally with Shape F patches per new interview, spot-checked by the consultant. Single-anchor rows are leads, not findings; divergent cells are preserved rather than averaged.
- The stakeholder-sentiment map comes in a working-file (named stakeholders, detailed anchors) and an exhibit (non-attributed, pull-quote per quadrant, recognition-test discipline) form. The sentiment label is carried by the interviewee's own words, not by their role.
- The audit — pick three random findings on the deck, walk each back to a transcript passage, time yourself — is one of the highest-value quality checks on an interview-heavy engagement.
- [Chapter 5](05-voice-of-customer-exhibits-and-when-to-delegate-to-the-analyst.md) picks up the client-facing voice-of-customer and voice-of-stakeholder exhibits that these three artifacts feed, and names the engagement-team delegation of IC-level mechanics to the analyst role.
