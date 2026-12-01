# Chapter 5 — The Sign-Off Chain and Provenance Ledger

> *Discipline that is not written down degrades under pressure. The sign-off chain names which human verified which claim; the ledger makes the chain auditable at handover. No claim ships without a row.*

## Motivation

Chapters 1–4 install the discipline; this chapter makes it survive the engagement. Three failure modes motivate a written chain-plus-ledger over individual discipline:

- **Context switches.** The analyst who verified a number in week two is on a different engagement by week six. The person who revisits the number needs a record that says "verified against IBISWorld 2023 report 42321; Priya; 11 Oct," not a verbal "I think Priya looked at that."
- **Late-cycle rewrites.** The deck is re-ordered the night before the steering committee. A number moves from an exhibit into the TL;DR, where its claim becomes load-bearing. Without a ledger, nobody notices the sign-off bar has risen with the move; with a ledger, the change triggers a re-sign-off at the higher bar.
- **Handover.** The client's in-house AI Enablement Lead inherits the engagement's artifacts and has to live with them for years. The ledger is their running record of what was verified when, which they can test, update, and build on. Without the ledger, the handover artifact (`mod-111`) carries claims whose provenance died with the engagement.

The ledger is cheap. A spreadsheet row per claim, filled in as the claim passes through verification and sign-off, costs under a minute per claim. The cost of not keeping the ledger is one incident per career, which is the career of the engagement partner who decides to stop keeping the ledger.

## Core concepts

### What the sign-off chain names

The chain is the sequence of humans who have attested to a claim before it crosses the engagement boundary. Each link has a specific role.

- **Author (A).** The engagement-team member who produced the claim — whether by writing it, pulling it from a model draft, or pulling it from a source. Named by person, not role. The author is responsible for *initial* traceability (the claim has a source, the source is linked).
- **Reviewer (R).** A different engagement-team member who verified the claim against its primary source under the Chapter 2 protocol. Not the author. Named by person.
- **Second reviewer (R2).** For top-three-category claims (recent numbers, direct quotes, regulatory and legal text), a third human. Typically the engagement consultant, the engagement principal, or a cross-engagement second-reader from the firm.
- **Partner sign-off (P).** The engagement principal or partner. Required for anything in the top three categories that drives a client recommendation, and for the deliverable as a whole before external exposure.
- **Client-side sign-off (C).** Rarer and specific. When the claim is a client-provided datum or a quote from a client-side interviewee, the client contact who provided it signs off that the deliverable's use matches their intent. The sign-off can be as informal as an email reply confirming the wording.

Not every claim gets every link; the Chapter 2 matrix says which links are required per category. Every claim gets *at least* author + reviewer; top-three-category claims get author + reviewer + second reviewer + partner; client-provided claims get an added client sign-off.

### The ledger row shape

The ledger is a working spreadsheet or table that the engagement maintains from day one. One row per claim-in-a-deliverable. The columns (adapt the field names to the firm's ledger conventions; the fields themselves are load-bearing):

| Column | What it stores | Example |
|---|---|---|
| `claim-id` | Stable identifier that persists through slide re-ordering and re-numbering | `FIN-SIZE-TAM-2023` |
| `deliverable` | Which deliverable the claim lives in | `Steering Committee Deck v3` |
| `location` | Slide / section / paragraph | `Slide 7, exhibit footer` |
| `claim-text` | The claim as it appears in the deliverable, verbatim | `"US industrial-MRO distribution TAM was \$88B in 2023 (IBISWorld)."` |
| `category` | One of the Chapter 2 categories | `Recent number` |
| `tier` | T0 / T1 / T2 / T3 per Chapter 2 | `T0` |
| `model-involvement` | Whether and how AI produced the first draft | `Claude first-pass sizing, 03 Oct` |
| `source` | Named primary source with resolvable link | `IBISWorld report 42321, pulled 05 Oct` |
| `second-source` | Independent sanity-check source (for recent-numbers / future-projections tiers that require it) | `US Census ASM NAICS 4238, 2022, cross-checked` |
| `author` | Person who produced the claim in the deliverable | `Priya A.` |
| `reviewer` | Person who verified against primary source | `You` |
| `second-reviewer` | Required for top-three claims | `Partner initials` |
| `partner-signoff` | Date + initials | `08 Oct — EG` |
| `client-signoff` | Date + name, when required | n/a |
| `last-touched` | When the row was last modified | `10 Oct 16:42` |
| `notes` | Any delta note, methodology note, scope note | `Census ASM is -5% vs. IBISWorld; delta explained by scope (ASM excludes tire-chain subsegment).` |

A minimum viable ledger drops `second-source`, `second-reviewer`, and `client-signoff` for claims where the category does not require them. The minimum is author + reviewer + source + claim-text + partner-signoff for every T0 and T1 claim. Lose any of those five and the ledger stops working.

### The sign-off state machine

A row moves through four states. The engagement enforces that no claim moves to a later state without its earlier states filled.

- **Draft.** Author has produced the claim; source may or may not be linked yet. No reviewer. The claim exists in the working deck but cannot appear in a partner or client review.
- **Verified.** Reviewer has verified against primary source; second reviewer completed if required by category. Source and, where required, second-source filled. The claim is partner-ready.
- **Signed-off.** Partner has initialled; for client-provided claims, client sign-off is recorded. The claim is client-ready.
- **Shipped.** The claim has crossed the engagement boundary in a client-facing deliverable. Last-touched is frozen unless a later version re-opens the claim.

Three transition rules matter:

1. **Re-open on material edit.** If the claim-text is edited after the state reaches "verified" or later — a number is refreshed, a quote is re-contextualised, a regulatory article is updated — the row transitions back to "draft" and re-passes the gates. A one-character edit is not a material edit; a change that shifts meaning is.
2. **Re-open on scope promotion.** A claim moving from an appendix exhibit into the TL;DR, or from an internal review deck into the client steering-committee deck, has its tier re-evaluated. If the new context promotes a T1 claim to T0, the row re-passes the T0 gates.
3. **Re-open on model-version change.** If the model that produced the claim's first draft has materially changed (Anthropic releases a new Claude, OpenAI releases a new GPT, the firm's console changes defaults), T0 rows have their source re-verified. T1 rows do not re-open unless a reviewer catches a drift during Chapter 3's pre-flight.

### Who owns the ledger

The ledger has an owner, named at engagement kickoff and recorded in the AI inventory (`mod-108` Chapter 7). The owner's responsibilities:

- Opens the ledger on day one with the engagement's disclosure as row 1.
- Keeps the ledger reachable — same shared drive as the deck, same client-portal if the client has access to a client-facing version.
- Runs a daily end-of-day check that every claim in the current working deck has a row and that top-three-category rows have reached "verified" by the deliverable's draft-freeze date.
- Owns the ledger's shape — adds a column when a new category appears; retires a column that has become unused.
- At the pre-flight (Chapter 3), the pre-flight reviewer reads the ledger alongside the deck. Mismatches (a slide with a claim whose row is still "draft") are findings.

The owner is typically the engagement consultant, not an analyst — because the consultant is the one who has visibility across the engagement's phases and who has the authority to refuse a slide a partner wants shipped without a signed-off row.

### The ledger-to-disclosure loop

Chapter 4's handover disclosure includes the ledger. The engagement ships the ledger (or a client-facing redacted version) as part of the final artifact bundle. Three reasons:

- **The client's in-house AI Enablement Lead inherits a working record**, not a story about what was done.
- **The engagement is now auditable** — if the client's internal audit function (or a regulator) later asks who verified a claim, the answer exists.
- **The firm's own quality review** can trace sampling into the ledger and sample the engagement's discipline rather than taking the partner's word for it.

The redaction logic for the client-facing ledger: firm-side initials remain; the firm's own internal second-reviewer identity may be masked by role; model-prompt text is not shipped (it is firm craft). The claim-text, source, reviewer-of-record, and partner-signoff fields all ship.

### Operational anti-patterns

Six patterns appear repeatedly in post-mortems of engagements that had a ledger on paper but not in practice. Each has a specific counter.

- **The retroactive fill.** The ledger is populated the night before the steering committee by a consultant reverse-engineering the sign-off chain. The ledger is now a story, not a record. Counter: run the end-of-day check daily from week one, not from draft-freeze.
- **The author-is-also-reviewer short-circuit.** The person who pasted the model output into the deck also fills the "reviewer" field. The row is a single-human claim, not a verified claim. Counter: software-side constraint — the ledger template refuses the same name in `author` and `reviewer` fields.
- **The "verified by the team" row.** "Reviewer: engagement team." The row has no specific accountability. Counter: require a named person; "the team" is not a reviewer.
- **The empty notes field on delta.** Two sources disagree; the ledger carries only the primary; the delta is unexamined. Counter: delta notes are mandatory on multi-source rows.
- **The silently-dropped row.** A claim is cut from the deck in a rewrite; the ledger row is deleted. The engagement has lost the record that it considered and declined the claim — important if the claim resurfaces. Counter: rows get a `status: dropped` state, not deletion.
- **The partner-signoff auto-fill.** The consultant initials on the partner's behalf because "the partner will be fine with it." The authority to sign off is not fungible. Counter: the partner's initials go in only when the partner has read and agreed; "about to be approved" has its own interim state.

### Ledger composition with the Chapter 2 and Chapter 3 outputs

The ledger is where Chapter 2 and Chapter 3 land. Per-category verification (Chapter 2) populates the `category`, `tier`, `source`, `second-source`, `reviewer`, and `second-reviewer` fields. Pre-flight findings (Chapter 3) either close out rows (verified-and-signed) or re-open them (cut, rewrite, re-source). The AI inventory (`mod-108` Chapter 7) is the parent document; the ledger is the per-claim detail of the inventory's workflow.

The three documents together form the engagement's **honesty surface**:

- **AI inventory** — what tools, what data, what workflows.
- **Disclosure** (Chapter 4) — what the client is told about the inventory.
- **Ledger** — the running record that the inventory's workflow actually ran, claim by claim.

An engagement with an inventory but no ledger has a plan it did not run. An engagement with a ledger but no disclosure ran a plan the client cannot see. An engagement with a disclosure but no inventory has a story without a subject. All three ship, together.

### The handover moment

At engagement close, the ledger is read against the deliverable one more time. Three checks:

- **Every claim in the shipped deliverable has a signed-off row.** Any row in "verified" state at handover is either re-signed or the claim is cut.
- **Every signed-off row's source is still resolvable.** Links that have broken (publisher moved the report, URL changed) are refreshed; where refresh is impossible, a PDF is archived into the handover bundle.
- **The ledger's story matches the deliverable's story.** Reading the ledger end-to-end should produce the same narrative the deliverable makes — every load-bearing claim present, no load-bearing claim in the deck missing from the ledger.

The checks take a half-day on a six-week engagement. They are the last moment the engagement team catches an error before the client inherits it.

## Example: three ledger rows across one steering-committee deck

Three representative rows from an engagement's ledger at the moment the steering-committee deck freezes.

**Row 1 — a recent-number T0 claim.**

- `claim-id`: FIN-SIZE-TAM-2023
- `deliverable`: SC Deck v3
- `location`: Slide 7, exhibit footer
- `claim-text`: "US industrial-MRO distribution TAM was \$88B in 2023 (IBISWorld)."
- `category`: Recent number
- `tier`: T0
- `model-involvement`: Claude first-pass sizing, 03 Oct — number re-checked against primary before entering the deck
- `source`: IBISWorld report 42321, pulled 05 Oct; link stored in firm drive
- `second-source`: US Census ASM NAICS 4238, 2022
- `author`: Priya A.
- `reviewer`: You (consultant)
- `second-reviewer`: Partner (EG)
- `partner-signoff`: 08 Oct — EG
- `client-signoff`: n/a
- `last-touched`: 08 Oct 16:21
- `notes`: Census ASM -5% vs. IBISWorld; delta explained by scope (ASM excludes tire-chain subsegment; IBISWorld includes). Delta noted in slide footer.

**Row 2 — a direct-quote T0 claim.**

- `claim-id`: INT-QUOTE-SPONSOR-PENETRATION
- `deliverable`: SC Deck v3
- `location`: Slide 11, pull-quote
- `claim-text`: "e-commerce penetration has plateaued at roughly 30%" — CEO, Top-5 Distributor, 2024 Q2 analyst call
- `category`: Direct quote
- `tier`: T0
- `model-involvement`: NotebookLM assisted in surfacing the quote from the transcript library; quote verbatim from transcript
- `source`: Factset transcript, 2024-05-14, 24:12
- `second-source`: n/a
- `author`: Priya A.
- `reviewer`: You (consultant)
- `second-reviewer`: Partner (EG)
- `partner-signoff`: 08 Oct — EG
- `client-signoff`: n/a
- `last-touched`: 08 Oct 16:34
- `notes`: Context note — CEO also mentioned expected 2025 inflection; not quoted here, flagged in appendix.

**Row 3 — a rewritten claim that re-passed the gates.**

- `claim-id`: COMP-POS-VERTICAL
- `deliverable`: SC Deck v3
- `location`: Slide 12, lede
- `claim-text`: "the only top-five player operating full vertical integration across procurement and fulfilment"
- `category`: Private-data claim + superlative
- `tier`: T1 (public filings)
- `model-involvement`: Claude surfaced candidate competitors; consultant pruned
- `source`: Top-five 10-Ks filed 2023; firm-drive folder COMP-FY23
- `second-source`: Trade press cross-check (Industrial Distribution magazine, Feb 2024)
- `author`: You (consultant)
- `reviewer`: Priya A.
- `second-reviewer`: n/a (T1)
- `partner-signoff`: 08 Oct — EG
- `client-signoff`: n/a
- `last-touched`: 07 Oct 22:10
- `notes`: Rewrite from "the only vertically integrated competitor" after Chapter 3 pre-flight Pass 2 flagged the superlative scope. Re-passed verification 07 Oct.

Three rows out of the deck's forty-two. The pattern generalises: every load-bearing claim has a row; every row carries a named reviewer; every top-three-category claim carries a second reviewer and partner sign-off. The ledger ships at handover as the appendix to the deliverable.

## Summary

- The sign-off chain names the humans — author, reviewer, second reviewer (for top-three categories), partner, and sometimes client — who have attested to a claim before external exposure.
- The provenance ledger is the operational artifact: one row per claim, with claim-id, deliverable, location, claim-text, category, tier, model-involvement, source(s), reviewers, signoffs, and notes.
- Rows flow through four states — draft, verified, signed-off, shipped — with explicit re-open triggers on material edit, scope promotion, and model-version change.
- The ledger has a named owner, usually the engagement consultant, who runs a daily end-of-day check.
- The ledger composes with the AI inventory (`mod-108`) and the disclosure (Chapter 4) to form the engagement's honesty surface; all three ship together at handover.
- Six anti-patterns — retroactive fill, author-is-reviewer, "verified by the team," empty delta notes, silently-dropped rows, partner-signoff auto-fill — each have a specific counter.
- At handover, the engagement runs a final ledger-to-deliverable match. Any unresolved row is cut or re-signed; broken links are archived; the ledger ships to the client's in-house AI Enablement Lead as the running record.
