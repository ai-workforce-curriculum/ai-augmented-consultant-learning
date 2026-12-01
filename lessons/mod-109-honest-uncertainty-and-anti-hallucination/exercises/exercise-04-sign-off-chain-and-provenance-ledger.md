# Exercise 04 — Sign-Off Chain and Provenance Ledger

**Estimated effort:** 2 hours.

## Objective

Design the **engagement's sign-off chain** — the sequence of humans who attest to each claim before it crosses the engagement boundary — and author the **provenance ledger** that makes the chain auditable. Walk the ledger against at least ten representative claims drawn from a real or representative deliverable so the ledger shape has been tested against actual content, not theoretical content. The two artifacts together are the operational Chapter 5 output for the engagement; without them, Chapters 1–4 are reading, not practice.

## Prerequisites

- Chapter 5 of this module; Chapters 1–4 for the inputs the ledger composes.
- Exercises 01, 02, and 03 ideally completed — the verification policy, the pre-flight ritual, and the disclosure script are the ledger's upstream and downstream touchpoints.
- A specific engagement context: real, recent, or anchored on one of the project outlines.
- A target deliverable with at least ten load-bearing claims across at least three categories (recent numbers, quotes, regulatory text, private data, future projections, citations, general-knowledge paraphrase).
- Your firm's ledger or quality-trace conventions, if any — the ledger you author should compose with firm-level tooling where it exists.

## Steps

1. **Anchor the engagement and the chain.** In one paragraph, name the engagement, the deliverable in scope, and the humans who will sit in each sign-off chain slot: author (A), reviewer (R), second reviewer (R2), partner (P), and — where relevant — client-side sign-off (C). Name them specifically where possible or by role placeholder where the engagement has not yet staffed. If any slot is genuinely unfilled (no R2 available on a one-consultant-plus-one-analyst engagement), state the compensating control.
2. **Design the ledger row shape.** Start from Chapter 5's row shape; adapt to the engagement. Add or remove columns to fit the engagement's categories and tools. Candidate additions include `client-approval-id` for client-provided claims, `dpa-clause-reference` for data-flow disclosures, `model-version-hash` for engagements where model-version changes are frequent and auditable, or `methodology-link` for engagements with heavy quantitative modelling. Each added column should have a specific reason; columns without reasons degrade the ledger.
3. **State the state-machine rules explicitly.** Chapter 5 names four states (draft → verified → signed-off → shipped) and three re-open triggers (material edit, scope promotion, model-version change). For your engagement, state: (i) what counts as a material edit here (a wording change that shifts quantitative magnitude, a scope-field change, a source change); (ii) what triggers scope promotion (an appendix exhibit moving into the TL;DR; an internal review deck becoming client-facing); (iii) what model-version change triggers a re-open (major vendor release, firm-console default change). The engagement-specific rules are the ones that will actually run.
4. **Name the ledger owner.** By name or role placeholder. Chapter 5 names the engagement consultant as the typical owner; state whether that holds on this engagement or whether a different staffing choice makes sense.
5. **Draft the daily end-of-day check.** A short checklist the owner runs end-of-day: current working deck has a row for every load-bearing claim; top-three-category rows have reached verified by draft-freeze date; no ledger row is in author-is-reviewer short-circuit; no row has an empty delta note on a multi-source claim. Five bullets maximum; it has to run in under ten minutes or it does not run.
6. **Populate ten representative rows.** Pick ten load-bearing claims from the engagement's deliverable (or from a representative deck anchored on a project outline). Populate every column of the row for each — the point is to feel how long the ledger takes to fill, and to find the columns that resist clean population. Where a column is hard to fill, revise the row shape (not the claim).
7. **Walk the state-machine against the ten rows.** For each row, name the current state. For at least two rows, run a simulated re-open — a material edit, a scope promotion, or a model-version change — and trace what happens. The state-machine is the hardest part of the ledger to test; the simulation is where its defects show.
8. **Draft the handover-moment checklist.** Chapter 5 names three checks at engagement close: every claim has a signed-off row; every signed-off row's source is still resolvable; the ledger's story matches the deliverable's story. Author the engagement-specific version — who runs each check, what evidence of the check is logged, what the escalation is if a check fails.
9. **Design the ledger's client-facing redaction.** For the version that ships with the handover disclosure (Exercise 03), state which columns are redacted or masked (firm-internal reviewer identities, model-prompt text, firm craft) and which ship verbatim (claim-text, source, reviewer-of-record, partner-signoff). The rule should be simple enough to execute mechanically.
10. **Reflect briefly.** In 150–250 words: (a) which columns were hardest to populate on the ten-row walk, and what that suggests about where the engagement's discipline is weakest; (b) the one anti-pattern from Chapter 5's list that your engagement is most at risk of, and the specific counter you are installing against it; (c) how the ledger composes with the Exercise 03 disclosure — what the client-side consumer sees of the ledger and how.

## Starter guidance

- **The ledger is a spreadsheet, not a database.** Overdesigning the ledger with database-grade schemas is a classic first-attempt failure. Google Sheets, Excel, or a Notion / Airtable table is the right shape; a bespoke internal tool is the wrong one.
- **Stable `claim-id`s matter.** Decks get re-ordered; slide numbers change. The `claim-id` is the one column that must persist across re-orderings. Use a short, human-readable convention (e.g., `FIN-SIZE-TAM-2023`, `COMP-POS-VERTICAL`, `REG-EUAIACT-A50`).
- **Author-is-reviewer short-circuits are the single most common ledger failure.** Enforce the constraint at the template level; drafters often default to filling both fields themselves because the second human has not yet looked.
- **The daily end-of-day check is what separates a running ledger from a retroactive one.** Even a one-person engagement should run the check. If it feels wasteful, the ledger is probably too rich — simplify the row shape until the check is cheap.
- **The handover check is non-negotiable.** Ship-to-client without the handover check is how broken links and unverified rows reach the in-house AI Enablement Lead. Schedule the half-day explicitly.
- **If the engagement is staffing-constrained**, prioritise Chapter 5's T0 rows over T1 rows for second-reviewer coverage, and use the engagement principal as R2 for recent-numbers and regulatory-text claims where no other R2 is available.
- **The ledger composes with existing engagement documentation** — the research log, the interview synthesis, the quantitative-model notebooks — rather than replacing them. The ledger is the cross-phase index; the phase-specific logs are the depth.

## Acceptance criteria

The exercise is complete when:

- The engagement is anchored with the sign-off chain slots named (A, R, R2, P, C) and any unfilled slot's compensating control stated.
- The ledger row shape is designed, with every added or removed column justified relative to Chapter 5's baseline.
- The four-state state-machine rules are stated engagement-specifically, with the three re-open triggers defined.
- The ledger owner is named by person or role placeholder.
- A daily end-of-day check is drafted as five bullets that run in under ten minutes.
- Ten representative claim rows are populated — every column filled, with any population difficulty leading to a row-shape revision.
- At least two rows have been walked through a simulated re-open, tracing the state-machine's behaviour.
- A handover-moment checklist is drafted with run-owner, evidence log, and escalation path.
- The client-facing redaction rule is stated simply enough to execute mechanically.
- A 150–250 word reflection surfaces one column that was hardest to populate, one anti-pattern the engagement is most at risk of, and how the ledger composes with the Exercise 03 disclosure.

## Stretch goals

- For a multi-engagement or multi-firm setting: draft the ledger's **cross-engagement joinability** — when the same analyst, the same vendor, or the same source appears across engagements, can the ledger rows be joined for firm-level quality review? What is lost or gained by joining?
- Build a **ledger linting script** (a tiny bit of code or a spreadsheet validation) that flags: empty required columns on claim rows with state ≥ verified, author = reviewer, missing partner-signoff on T0 rows, stale rows (last-touched > N days without resolution). The lint is the Chapter 5 anti-pattern counters automated.
- For an engagement anchored on project-103 (transformation roadmap) with a long handover horizon: extend the ledger with a `handover-review-cadence` column — when does the in-house AI Enablement Lead review this row during the first year of their execution? What is the owner's expected action on review? This is the composition with `mod-111`.
- Author the ledger's **retrospective trigger** (same as Exercise 01's stretch): what happens when a claim is flagged post-handover by a client reader? Walk a concrete simulated incident — a client-side reviewer finds that the IBISWorld citation on slide 7 is off by a year, six months after engagement close. Trace the ledger's behaviour: who re-opens, what gets updated, what gets escalated at the firm, what gets changed in the next engagement's policy.
- For an engagement with a cross-engagement second-reader available: design the second-reader's interaction with the ledger — what they see, what they write, how their sign-off is distinguished from the engagement team's. The joint ledger pattern lets the firm's methods-and-tools group sample engagements for quality without re-doing engagements.
