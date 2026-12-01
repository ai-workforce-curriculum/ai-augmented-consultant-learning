# Chapter 5 — Deliverable Provenance and the Reviewer of Record

> *Every slide, every exhibit, every paragraph has a human who verified it. If no one has, it does not ship. That rule is not negotiable.*

## Motivation

The whole operating stance of this track is "AI proposes; the consultant commissions and verifies; a reviewer signs off." Chapter 1 of this module turned that stance into the drafting loop; Chapter 2 specialised it for exhibits; Chapter 3 for memos; Chapter 4 added the hostile-reviewer pre-flight. Those four chapters reduce the probability that AI-drafted material contains cherry-picks, unverified numbers, dishonest exhibits, or voice drift.

None of that is sufficient alone. The remaining failure mode — the one that undoes an engagement weeks after the deliverable has shipped — is **unverified content surviving the drafting loop**. The pre-flight catches most issues; some slip through. Numbers that were right when the analyst verified them in week three have drifted by the final deck in week eight because the analyst revised the workpaper and the deck references the old figure. A paragraph that was carefully drafted and reviewed in draft 2 was lightly rewritten by the model in draft 5 and never re-reviewed. An exhibit the EM reviewed on Tuesday had a chart-junk fix applied Thursday night by the consultant alone, in a rush, with no second eye.

The fix is not more careful drafting. The fix is **provenance**: a durable record, attached to the deliverable itself, of *who verified every slide, exhibit, number, quote, and paragraph, when, against what source*. And a non-negotiable rule: **an AI-drafted item that nobody has verified does not ship.** The rule applies at the slide level, the paragraph level, the exhibit level, and the number level — not just at the deliverable level.

This chapter is the operating discipline for provenance. It is specific, mechanical, and boring — which is the point. The engagements that ship bulletproof deliverables run the discipline mechanically; the engagements that burn in review are the ones where someone, under time pressure, decided provenance could slip "this once".

## Core concepts

### The provenance object: what a verified-deliverable looks like

Each deliverable — deck, memo, dashboard, model, exhibit pack — has a **provenance log** attached. For a one-page memo the log is a single footer line. For a 20-slide deck the log is a multi-row table, usually at the end of the deck or in a parallel workpaper.

The provenance log has one row per **verifiable unit**. A verifiable unit is the smallest thing a reviewer can attest to. In practice:

- A slide, when the slide is unitary (one headline, one claim, one exhibit, a few bullets).
- A paragraph of a memo.
- An exhibit, separately from the slide it sits on (because the exhibit's numbers trace to a workpaper, not to the slide's copy).
- A load-bearing number or a direct quote, when the number or quote is independently cited.
- A footnote or source citation, when the deliverable is heavy on sources (diligence, regulator submissions).

For each verifiable unit, the row carries:

| Field | What it records |
|---|---|
| `id` | A stable identifier for the unit — `S07` for slide 7, `E04` for exhibit 4, `P02` for memo paragraph 2, `N13` for number 13 in a list of load-bearing figures. |
| `label` | A human-readable name — "Slide 7 — consolidation cost waterfall", "Exhibit 4 — three-year TCO bar", "Number — $220k three-year savings". |
| `drafted_by` | **Who or what produced the first draft.** `consultant-initials`, `model:claude-opus-4-7 + consultant-initials`, `analyst-initials`, `model:gpt-5 + consultant-initials`. If the model is involved, name it specifically. |
| `drafted_on` | Date. |
| `source` | Where the content ties back to. A workpaper cell reference, an interview tag ([`mod-104`](../mod-104-ai-augmented-interviews-and-qualitative-synthesis/)), a research-log row ([`mod-103/05`](../mod-103-ai-augmented-research-and-competitive-intelligence/05-the-research-charter-and-the-research-log.md)), a DPA clause, a vendor filing. |
| `verified_by` | **The reviewer of record.** Named initials or full name. Must be a human. May be the drafting consultant *only* if that consultant has not just rewritten the unit — i.e., the drafting-plus-self-verification is a formal pause-and-re-read, not the same pass as the drafting. |
| `verified_on` | Date of the verification. |
| `verification_notes` | Any caveat, limitation, or outstanding issue. "Vintage: 2024-Q3; next refresh due May 2026." "Based on secondary; primary unavailable." "Awaiting vendor confirmation on configuration change." Also: *"AI-drafted; rewritten by consultant; verified against workpaper."* |

The field set is the shape; the format (spreadsheet, markdown table, dedicated appendix slide, attached workpaper tab) is a firm convention. What matters is that *every verifiable unit has all seven fields filled in* before the deliverable ships.

### The shipping rule

The shipping rule is one line:

> **An item with an empty `verified_by` field does not ship.**

That means: if the near-final deliverable has a slide whose verified_by row is empty, that slide is pulled. The deliverable ships without it. The deck is re-sequenced to work without the pulled slide. The consultant does not ship the slide "because it is probably fine"; probably-fine is the shape of the failure mode.

The rule has one explicit exception: a unit can ship with `verified_by: deferred — flagged in cover note` if and only if (a) the cover note *to the client* explicitly flags the unverified item and (b) the item is not load-bearing for the headline recommendation. A dashboard mock with one preliminary ratio, flagged as "pending finalisation" in the cover note, is acceptable. A memo whose core recommendation rests on an unverified number is not.

The rule is absolute because the failure mode it prevents is specific and costly. A single unverified slide in a 20-slide deck will be the slide the hostile reviewer in the room picks. Pulling it beforehand costs nothing; defending it in the room — when you did not know it was unverified until the hostile reviewer caught it — costs the engagement.

### Who can be the verifier

A verifier is a human who has read the specific unit and attested to the specific claims. The verifier's role is distinct from drafting; the same person *can* be both the drafter and the verifier only under the pause-and-re-read discipline (see below).

Four common verifier roles:

- **The engagement analyst.** Verifies every number on the deliverable against the workpaper from [`mod-105/02`](../mod-105-ai-augmented-quantitative-analysis-and-modelling/02-the-number-verification-discipline.md). Verifies quantitative exhibits against the workpaper. Does not usually verify narrative paragraphs — that is not the analyst's craft.
- **The engagement manager.** Verifies narrative paragraphs, slide headlines, memo openings for structure and voice. Verifies the pre-flight was run and the triage was honest. Usually signs the EM-reviewed-by line.
- **A peer consultant from a different workstream.** A peer brings cross-workstream verification — they will catch a claim on slide 3 that contradicts the deck's own slide 11. Especially valuable on diligence decks and transformation roadmaps.
- **The partner or principal.** The final sign-off. Partners' time is scarce; they are the verifier for the headline slides, the SCQA opening, the decision line, and any exhibit they are personally staking credibility on. The provenance log explicitly names which units the partner verified vs which the EM verified.

The verifier *cannot* be the AI co-pilot. The model does not verify. The model's output can appear in `source` (e.g., "research-log row 47, model: Perplexity Deep Research 2026-01-10") but never in `verified_by`. The honest-disclosure norm from [`mod-101/02`](../mod-101-role-ladder-and-engagement-contract/02-the-operating-contract-classical-canon-plus-ai-augmented-specifics.md) (Layer 4) requires this.

### The self-verify discipline

A consultant *can* verify their own draft under a specific discipline:

- **Pause.** Finish the draft. Close the editor. Walk away for at least thirty minutes, preferably overnight.
- **Re-read cold.** Open the draft fresh. Read as if you were seeing it for the first time.
- **Verify each unit against source.** Click through to the workpaper cell for each number. Click through to the interview tag for each quote. Click through to the research-log row for each cited claim.
- **Stamp the row.** Write your initials in `verified_by` with the self-verify annotation: `verified_by: AF (self-verify)`.

Self-verify is weaker than peer verify. It catches the honest mistakes but it rarely catches the cherry-picks and the voice drifts the drafter has blind spots for. On high-stakes deliverables (partner review, board, regulator) self-verify is insufficient — the deliverable needs a peer or EM `verified_by`. On routine internal pre-reads it is acceptable with discipline.

### Provenance on AI-drafted content, specifically

Three specifics apply when the unit was AI-drafted:

- **Name the model and the date in `drafted_by`.** `drafted_by: AF + model:claude-opus-4-7 2026-01-14`. Vendors change models and behaviour; the record of *which model drafted this* matters if a question comes back three months later.
- **State the extent of rewrite in `verification_notes`.** "Heavy rewrite; opening SCQA kept, body paragraphs almost fully rewritten." "Light rewrite; voice edits only." The transparency serves both internal retro and client-facing disclosure.
- **Separate verification of the rewrite from verification against source.** The voice rewrite (Chapter 1 step 4) is a drafting act; the verification step (this chapter) is a separate pass. The same consultant can do both — with the pause-and-re-read discipline between them. Do not sign `verified_by` immediately after you have just rewritten the paragraph. That is the failure mode self-verify specifically guards against.

### Honest disclosure to the client

The engagement charter should include a standing honest-disclosure clause — the Layer-4 norm from `mod-101/02` — that names:

- The AI research-assistant stack the engagement uses.
- The fact that every load-bearing number traces to a workpaper and is verified before shipping.
- The partner / EM sign-off chain.
- The firm's policy on AI-drafted content in deliverables.

With that standing clause, individual deliverables do not need per-deliverable disclosure of AI use — the pattern is understood. Where a specific deliverable is unusually AI-drafted (e.g., a memo built from an AI transcript of an interview, a research summary that is largely a NotebookLM synthesis), the deliverable's footer names the specific pattern: *"Drafted with AI research assistants (Claude Opus 4.7, NotebookLM); numbers verified against workpaper 2026-01-12; authored by \[Consultant\], reviewed by \[EM\]."*

[`mod-108`](../mod-108-client-side-ai-policy-and-vendor-selection/) reads the disclosure norm against EU AI Act Article 50 (transparency) and the enterprise DPAs. For this chapter the shape is: standing clause at charter; per-deliverable footer when the pattern is unusual; the provenance log attached regardless.

### Provenance under time pressure

The provenance discipline is often trivial on the first deliverable of an engagement, and tempting-to-skip by the fifth. Three operational practices that keep the discipline alive:

- **Build the provenance log as you draft, not after.** Each time you add a slide, add a row. Each time the analyst delivers an exhibit, they fill in the `drafted_by` and `source` fields. The log is born alongside the deliverable; the verification pass fills in the remaining columns.
- **Treat an empty row as a `kill switch` on the slide.** Any slide, exhibit, or paragraph with no provenance row is a draft and cannot be picked up for inclusion. The log and the deck are the same artifact in two views.
- **Have the EM read the log, not just the deck.** The EM's review pass includes *"is every row filled?"* as a one-minute check. If the EM finds empty rows, the drafting consultant is sent back; the deck does not advance.

The pattern that kills the discipline is treating the provenance log as a documentation task done after the deliverable is "done". Documentation-after-the-fact is the shape of unverified content shipping.

### The retro: the log is also the internal record

A provenance log is also the retro artifact for the engagement. Weeks after the deliverable shipped, if a client comes back with a question — "where did you get the 20% vendor consolidation figure?" — the log answers immediately: workpaper reference, source, verifier, date. The answer takes thirty seconds instead of thirty minutes.

Over an engagement's lifetime, the provenance log also feeds [`mod-109`](../mod-109-honest-uncertainty-and-anti-hallucination/) — the honest-uncertainty retro — and [`mod-110`](../mod-110-engagement-economics-and-ai-leverage/) — the engagement-economics view on where human verification time was spent vs where AI drafting time was spent. The log is a durable artifact of the engagement, not a deliverable-specific chore.

### When the provenance rule meets a slide that is "obviously fine"

Consultants push back against the rule most often on slides that are "obviously fine" — a title slide, an agenda, a divider. The rule still applies, for two reasons:

- **Boundaries hold at the margin, not at the easy case.** If the rule applies only to load-bearing slides, who decides which slides are load-bearing? The hostile reviewer in the room.
- **Title slides and dividers carry voice and framing.** A divider slide whose text is model-generic ("Our Approach") is an easy place to catch voice drift. A title slide whose subtitle overstates the deliverable's scope is an easy place to catch an overstated commitment to the client.

The exception for low-content slides is light-touch: a title-slide row with `drafted_by: EM, verified_by: EM (self-verify), verification_notes: title slide, no claims` is an acceptable row. An empty row is not.

### When the rule meets a deliverable that has shipped and needs an edit

A common late-engagement pattern: the deliverable has shipped, a client raises a small correction (a date, a name, a number that was later revised), and the consultant needs to push an updated version. Provenance discipline extends:

- The changed unit gets a new row (or its row is updated with a new `verified_on` date and a new `verification_notes` entry naming the change).
- The cover note on the re-send names the specific change.
- The client has a durable record of what changed and when.

The shape of the failure mode when this is skipped: the client ends up with two versions of the deliverable that differ in a specific number, with no clear record of which is the current one. That is the engagement's own confusion compounded; the provenance log is the fix.

## Example: the provenance log on the consolidation deck

The Chapter 1 deck (five slides plus one appendix) ships Thursday morning. The provenance log is embedded as the final slide (the hidden appendix) and mirrored in the engagement folder as a spreadsheet.

| id | label | drafted_by | drafted_on | source | verified_by | verified_on | verification_notes |
|---|---|---|---|---|---|---|---|
| S01 | Title slide | AF | 2026-01-14 | — | AF (self-verify) | 2026-01-14 | Title slide, no claims |
| S02 | Cost exhibit + action title | AF + model:claude-opus-4-7 2026-01-14 | 2026-01-14 | workpaper 2026-01-12, sheet vendor-total-cost | KJ (analyst) 2026-01-15 against workpaper; LM (EM) 2026-01-15 for action title and voice | 2026-01-15 | Chart rewritten from model draft; direct-labelled; annotation specifies gross-vs-net framing |
| S03 | Security posture slide | AF + model:claude-opus-4-7 2026-01-14 | 2026-01-14 | pentest-findings-map 2025-10-18; vendor access-control doc Anthropic 2026-01 | AF (self-verify after overnight pause); LM (EM) 2026-01-15 against pentest findings | 2026-01-15 | Model-draft heavily rewritten; confirms two-of-three immediate close, third after configuration change |
| S04 | Capability-loss slide | AF + model:claude-opus-4-7 2026-01-14 | 2026-01-14 | QA-interview 2026-01-10, interview tag INT-07 | KJ (analyst) 2026-01-15 for scorecard coverage number; LM (EM) 2026-01-15 for narrative | 2026-01-15 | QA interview quote pulled directly; compensating workflow cross-checked with scorecard workpaper |
| S05 | Decision slide | AF | 2026-01-14 | memo 2026-01-15 decision line | LM (EM) 2026-01-15; partner (JP) 2026-01-16 | 2026-01-16 | Partner approved decision language; no edits |
| A01 | Appendix — capability delta matrix | KJ (analyst) + model:claude-opus-4-7 2026-01-14 | 2026-01-14 | workpaper capability-matrix; vendor documentation | KJ (analyst) 2026-01-15; peer consultant (RS) cross-check 2026-01-16 | 2026-01-16 | Matrix rows verified one-to-one against vendor docs; one row flagged "vendor-side configuration change pending" with footnote |
| E02 | Exhibit on S02 (bar chart) | Drafted in model:claude-opus-4-7; rewritten by AF; final chart in Keynote by AF | 2026-01-14 | workpaper cells vendor-total-cost!B5-B7 | KJ (analyst) walk-back test passed 2026-01-15 | 2026-01-15 | Y-axis zero-baselined; no legend (direct labels); annotation names gross and net savings |
| N01 | "$220k three-year savings" | — | — | workpaper vendor-total-cost!B10 | KJ (analyst) 2026-01-15; LM (EM) 2026-01-15 | 2026-01-15 | Gross of migration; migration range $40–80k separately cited on S02 and in memo body |
| N02 | "two of three Q3 pentest findings close immediately; third after configuration change" | — | — | pentest-findings-map 2025-10-18, rows 7, 12, 18; Anthropic access-control doc 2026-01 | AF (self-verify); LM (EM) 2026-01-15 | 2026-01-15 | Third-finding configuration change flagged with Anthropic in Q1 2026 release plan |

That is the shape. Every row has a verifier; no row is empty. The deck is ready to ship.

At 11 am Friday, a client question comes back: *"what's the source of the $220k figure again?"* The consultant pulls the log, cites row N01 (workpaper vendor-total-cost cell B10), and ties back the raw inputs in two minutes. The question closes clean.

Three months later, during a retro, a partner asks why the migration cost range widened from $40–80k at memo-date to $50–100k at the mid-engagement milestone. The provenance log + the workpaper history + the updated row from the re-send answer the question in ten minutes. No one has to reconstruct anything.

## Summary

- Every deliverable has a provenance log attached: one row per verifiable unit (slide, paragraph, exhibit, load-bearing number) with seven fields — id, label, drafted_by, drafted_on, source, verified_by, verified_on, verification_notes.
- The shipping rule is absolute: **an item with an empty `verified_by` does not ship**. Exceptions require explicit client-facing disclosure and are only for non-load-bearing items.
- The verifier is a human: engagement analyst for numbers, EM for narrative and structure, peer consultant for cross-workstream consistency, partner for headline and decision language. The AI co-pilot is *never* the verifier.
- Self-verify is weaker than peer verify. It is acceptable on routine internal pre-reads under a pause-and-re-read discipline; insufficient on partner / board / regulator deliverables.
- AI-drafted content carries three specifics in the log: named model and date in `drafted_by`, extent-of-rewrite in `verification_notes`, verification pass separated from the rewrite pass.
- Honest disclosure to the client lives at the engagement-charter level (standing clause); individual deliverables add a footer only when the AI pattern is unusual.
- Build the log *alongside* the deliverable, not after. An empty row is a kill switch on the slide; the EM reads the log, not just the deck.
- The log is also a retro artifact — it answers client questions in thirty seconds instead of thirty minutes, and feeds the engagement-team sign-off chain in [`mod-109`](../mod-109-honest-uncertainty-and-anti-hallucination/) and the economics view in [`mod-110`](../mod-110-engagement-economics-and-ai-leverage/).
- The provenance discipline is specific, mechanical, and boring. That is the point. Engagements that ship bulletproof deliverables run it mechanically; engagements that burn in review are the ones where someone decided it could slip "this once".
