# Exercise 02 — Engagement-Time Tool Selection Matrix

**Estimated effort:** 3 hours.

## Objective

Produce the two-page tool-selection artifact for a specific engagement: a **data-class × tool-tier-stack matrix** with rationale cells, and a **composition map** that names which tool runs on which stack and who owns the account. The output is the artifact the engagement team posts in week one and refers back to in every subsequent tool question through engagement closeout.

The exercise forces three decisions that engagements routinely leave implicit: which data classes are actually in play, which tier of each candidate vendor is required by the highest-risk cell for that tool, and where the consultant's own AI stack composes with — or cleanly separates from — the client's.

## Prerequisites

- Chapter 2 of this module (the four variables in selection, the tier taxonomy, the four composition patterns, the "when in doubt, up a tier" rule).
- Chapter 1 for the DPA / clause vocabulary that fills the rationale cells.
- A specific engagement context — the same one you used in Exercise 01 is fine, or a different one from [`projects/`](../../../projects/). Be specific about client sector, data-handling posture, and regulatory regimes.
- A list of five to seven AI tools you plausibly expect to use on the engagement. Include both consultant-side firm-approved tools and client-side tools you expect the client to already have.
- Ninety minutes of focused drafting time; sixty minutes for the composition map and rationale; thirty minutes for self-review and compression.

## Steps

1. **Fix the engagement context in one paragraph.** Client sector, charter, duration, team composition (firm-side + client-side), regulatory regimes the client is read against (GDPR, UK DPA, HIPAA, FFIEC, FedRAMP, PDPA, LGPD, DPDP, state privacy law, sector-specific — name them), and the data-handling posture the client already runs (approved-vendor list, DLP, data-classification scheme, incident reporting).
2. **Enumerate the data classes in play.** From the taxonomy in Chapter 2 — public, firm-internal, client-general-under-NDA, client-confidential, personal data of employees, personal data of customers, special-category, regulated (ePHI / CJIS / ITAR / classified). Be explicit about which are in scope on this engagement and which are not. State the classification for three or four representative deliverable artifacts (e.g., "the board deck draft is client-confidential; the interview transcripts are special-category given the consent posture; the competitive scan is public").
3. **Enumerate the candidate tools.** For each: vendor product, specific tier, intended stack (consultant / client / hyperscaler-on-client-tenant / split), account owner, and SSO tenant. Use the vendor-and-tier-and-stack triple format from Chapter 2.
4. **Build the matrix.** Rows are data classes; columns are tools. For each cell: *allowed* / *allowed-with-anonymisation* / *allowed-only-with-\[BAA / FedRAMP / ZDR / region-pinning / DLP label]* / *not-allowed*. Every *allowed* cell gets a one-line rationale referencing the DPA clause, the attestation, or the client policy that makes it allowed. Every *not-allowed* cell gets a one-line reason. Do not leave cells blank — a blank cell is a decision you did not make.
5. **Call the composition pattern.** Pick one of the four patterns from Chapter 2 (client-only / consultant-only-anonymised / split / API-orchestrated) as the engagement's posture. If the honest answer is split, name explicitly which tools run on which stack and why.
6. **Draw the composition map.** One diagram or compact table: tool → stack → account owner → SSO tenant → data-classes it touches → logging destination. If diagramming is heavy, a six-column table is fine. The point is that a reader can trace any tool back to who runs it and where its logs go.
7. **Write the five-sentence policy summary.** Open with: engagement name, composition pattern, number of tools approved, highest data class in play, and the single most-contested choice ("Perplexity Pro consultant-side is permitted only on public data; Perplexity Enterprise is the required tier if any client data enters the picture"). This summary goes at the top of the artifact.
8. **Self-review against three failure modes.** (a) Any "varies" cells — rewrite them. (b) Any tool used by the team but not on the matrix — add it or justify its omission. (c) Any cell marked *allowed* with no rationale — add the clause citation. These three are the week-four surprises if left in.

## Starter guidance

- Begin by filling the *not-allowed* cells first. It is faster to say "tool X on special-category data: not allowed because the tier does not offer BAA" than to argue for every *allowed* cell up front.
- For the *allowed-with-anonymisation* cells, be concrete about what "anonymisation" means on the engagement — whose data is removed, by whom, with what checks. Vague anonymisation is a leak waiting to happen.
- Treat the client's existing approved-vendor list as a strong prior. A tool that is not on the client's approved list typically goes through a formal exception process; if you plan to go through that process, note the timeline in the artifact.
- Resist capability-first reasoning. "Claude is better at long context than ChatGPT for this task" is true and irrelevant if the allowed-tier posture differs. Capability preferences come inside the set of tools that clear the policy bar.
- If the engagement touches any special-category or regulated data, the matrix almost always ends with a reduced tool set. That is correct; narrowness is the point.
- Keep the artifact to two pages. One page for matrix + policy summary; one page for composition map + rationale notes. If it grows beyond two pages you are drifting into the policy exhibit (Exercise 03) or the AI inventory (Exercise 04); keep each artifact scoped.

## Acceptance criteria

The artifact is complete when:

- The engagement context paragraph names sector, charter, duration, regulatory regimes, and the client's existing data-handling posture.
- All data classes used on the engagement are enumerated against the Chapter 2 taxonomy, with at least three representative deliverable artifacts classified.
- Candidate tools are named as vendor-and-tier-and-stack triples (not just vendor names).
- The matrix is complete — no blank cells; every *allowed* cell has a rationale citation; every *not-allowed* cell has a reason.
- The composition pattern is named and the composition map or compact table is legible.
- Account owner, SSO tenant, and logging destination are named for every tool.
- The five-sentence policy summary can be read in 60 seconds and still conveys the posture and the one contested choice.
- The artifact fits on two pages and is legible to an outside reviewer who has never seen the engagement.
- No tool actually used (or expected to be used) by the engagement team is missing from the matrix.

## Stretch goals

- **Build the shadow-IT scan.** List every AI tool a member of the engagement team personally subscribes to (consumer or Pro tier) but which is **not** on the engagement's approved matrix. For each, state the control that prevents its use on engagement data. This is the single most common policy-leak surface.
- **Do a 30-minute cost projection.** For the tools on the matrix, order-of-magnitude the per-engagement cost. This is a `mod-110` depth read; a first pass here anchors the next conversation.
- **Red-team the matrix.** Ask: if an analyst on the engagement is in a hurry, which cell would they most plausibly violate? What control catches them? If the honest answer is "there is no control," that is a finding — either tighten the matrix, add a control, or accept and document.
- **Compare against the client's existing approved-AI inventory.** If the client has one, do a diff. New tools you are adding, tools from the client's inventory you are not using, tools where you are using a different tier than the client's catalog allows. The diff is the conversation for week one with the client's privacy or AI Council contact.
- **Draft the one-paragraph engagement-team norm** to accompany the matrix: "No engagement data ever enters a tool outside the matrix; no tool enters the matrix without going through the approval path in exhibit \[Y]." This belongs in the engagement charter annex and is how the matrix is enforced beyond week one.
