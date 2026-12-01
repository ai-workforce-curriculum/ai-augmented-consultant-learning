# Exercise 03 — Confabulation Risk Register per Category

**Estimated effort:** 2 hours.

## Objective

Build a one-page **confabulation risk register** for a specific engagement, following Chapter 3 — categories in play, mechanism per category, verification depth, minimum source tier, and engagement-specific notes — and defend the depth allocations against the verification-budget realities you measured in Exercise 02. The register is the artifact the engagement partner signs off on at phase kickoff. It is also a *budget*: it allocates verification effort across the claim categories likely to appear in the desk-research phase, so that the dangerous categories get the full loop and the stable categories get a lighter check.

The exercise is deliberately not about generating the longest register possible. A tight, defensible one-pager beats a sprawling table every time.

## Prerequisites

- [Chapter 3](../03-the-ai-confabulation-risk-register.md) of this module.
- A target engagement to specialise the register for. Pick from (in order of preference):
  - *(a)* an engagement whose research you have already run in Exercises 01 and 02;
  - *(b)* a `projects/` outline in this track;
  - *(c)* a realistic engagement shape you build from scratch — sector, client size, geography, deliverable shape — rooted in one of the archetypes in [`mod-101/01`](../../mod-101-role-ladder-and-engagement-contract/01-level-30-scope-and-the-ladder-around-you.md).
- The research charter template section from [Chapter 5](../05-the-research-charter-and-the-research-log.md) as a reference — your register will be a page within a charter-shaped workpaper eventually.
- Whatever time-cost data you captured in Exercise 02 Step 10 (per-loop-step minutes). If you have not done Exercise 02, this exercise is still runnable, but the depth allocations will be educated guesses rather than measured.

## Steps

1. **List the claim categories that will appear in this engagement's deliverable.** Walk the issue tree (from mod-102 Exercise 01 if you have one, or from your mental model of the engagement). For each branch, ask: *what kinds of factual statements will the deck need to support this branch?* Common categories: peer-company disclosed figures; peer-company private results; vendor claims; peer-reviewed research findings; regulator statistics; standard-clause paraphrases (NIST / EU AI Act / ISO); projections; historical events; definition and taxonomy paraphrases; client-provided private data from the data room. Aim for 6-10 rows. If you reach 15+, you are probably double-counting — merge rows with the same mechanism.
2. **For each category, state the mechanism in one line.** Why does this category confabulate — training staleness, fluency bias, private-data invention, sycophancy-to-user-framing, methodology collapse, stable-source stability. The one-line mechanism is what turns the register into a *reasoned* allocation rather than an arbitrary one.
3. **Assign a verification depth per row.** One of: *full loop* (Chapter 2 five steps); *source-match* (steps 1-3 only — resolve the URL, read the primary, transcribe); *spot-check* (confirm against one authoritative reference); *no-AI source permitted* (claims in this category do not come from AI research assistants — they come from interviews, the client data room, or a direct ask).
4. **Assign the minimum source tier per row.** One of tier 1-5 from [Chapter 2](../02-source-triangulation-and-the-verification-loop.md). Tier 5 is never acceptable in a deliverable; use it only to explicitly rule a category out of AI-only sourcing.
5. **Add engagement-specific notes per row.** Client / sector / geography specifics that tighten or specialise the row. Examples: *"peer-retailer Q4 2024 figures update monthly in press — refresh weekly during desk-research"*; *"EU-AI-Act clauses: quote the OJ text, do not paraphrase into exhibits"*; *"client is a regulated financial institution: regulator statistics come directly from the supervising agency, not aggregators"*. If a row has no engagement-specific note, consider whether it belongs on this engagement's register at all or is boilerplate.
6. **Cross-check against the deliverable shape.** For each category, name the deliverable location where it will appear (exec memo body, steering-committee deck exhibit, appendix, workshop pre-read). High-visibility deliverables tighten rows automatically.
7. **Build the budget.** Estimate the number of claims in each category you expect across the phase. Multiply by the per-claim verification minutes from your Exercise 02 measurement (or an honest estimate if no measurement). Sum. Compare against the research-phase hours you have budgeted. If the sum exceeds the budget, either (a) tighten which categories go to the deliverable (fewer claims), (b) route more claims off-AI (interviews, data-room), or (c) negotiate the budget with the partner. Do not silently loosen the depth to fit the hours.
8. **Name the three categories most likely to bite this engagement.** From the register, highlight the three rows where the confabulation risk is highest *and* the deliverable's exposure is largest. These are the categories the partner should scrutinise on pre-read; naming them explicitly is itself a signal of engagement rigour.
9. **Write the half-page partner briefing note.** Under the register, write a short note that: (a) names the engagement and the deliverable; (b) summarises the register in two sentences — *"we have X categories in play, with full-loop verification on Y and no-AI-source on Z; the three categories most likely to bite are A, B, C"*; (c) states the verification budget in hours and whether it fits the phase hours; (d) names the sign-off chain for each depth tier.
10. **Draft the update triggers.** State explicitly what will cause a row to tighten mid-phase: a hostile-reviewer pass surfacing an under-weighted risk; a verification run turning up a fabricated citation; a deliverable rising in stakes. Note what would cause a row to loosen (a category empirically holds across many cycles) — this is rare and deliberate.

## Starter guidance

- The common failure is building a register that is too generic — rows that would apply to any engagement. A generic row does not help the partner pre-read; specific engagement-specific notes are what make the register load-bearing.
- Resist the temptation to put everything at *full loop*. The point of per-category depth is budget allocation. If every row is full-loop, you have not built a register, you have built a wishful thinking exercise; the actual behaviour mid-phase will be to skip the loop on the low-stakes rows anyway, undocumented.
- The *no-AI-source permitted* depth is the honest answer for private-data categories. Writing it down is harder than it sounds — the discipline is to *route* the claim category off-AI, not to pretend AI can source it with enough verification.
- If your engagement is governance-advisory ([`project-102`](../../../projects/)), the EU AI Act / NIST / ISO rows deserve explicit clause-citation notes — the paraphrase-to-exhibit rewording risk is the dominant confabulation here, not fabricated URLs.
- If your engagement is quantitative / modelling-heavy ([`project-101`](../../../projects/)), the *peer-company disclosed figures* and *projections* rows carry the weight; the register's budget should concentrate hours there and the sign-off chain should name an EM who is comfortable with earnings-call transcripts.
- Keep the register as *one page*. If it does not fit, you are either double-counting rows or writing too much per row.

## Acceptance criteria

The deliverables are complete when:

- The one-page register exists with 6-10 category rows and five columns (Category, Why high-or-low risk, Verification depth, Required source tier, Engagement-specific notes).
- Every row has a one-line mechanism; no row is unexplained.
- Every row has a verification depth (full loop / source-match / spot-check / no-AI source permitted).
- Every row has a minimum source tier; tier 5 (AI paraphrase) appears only to explicitly forbid it.
- Every row has at least one *engagement-specific* note; boilerplate-only rows are reworked or removed.
- A claim-count-and-budget calculation exists, with an honest answer about whether the register fits the phase hours; if not, the resolution is named (tighten claim count, route off-AI, or renegotiate hours).
- The three categories most likely to bite are named and highlighted.
- The half-page partner briefing note sits under the register with the four required elements (engagement + deliverable; register summary; budget fit; sign-off chain).
- The update-triggers list is explicit on what causes tightening and what would cause loosening.
- The register references the Chapter 2 verification loop and the Chapter 5 sign-off chain by name; it is not a stand-alone artifact divorced from the rest of the research discipline.

## Stretch goals

- **Pressure-test the register with a hostile-reviewer prompt.** Paste the register and the engagement's deliverable shape into a fresh model session with a sceptic framing: *"What claim categories are missing from this register that a partner pre-read would flag? What rows are set at a depth that the stakes would not defend?"*. Capture the output; adjust the register where the sceptic raises a real objection.
- **Specialise for governance-advisory vs. quantitative-heavy engagements.** Produce two versions of the register — one for a `project-101` shape (strategy diagnostic, numbers-heavy) and one for a `project-102` shape (governance advisory, standard-clause-heavy). Note which rows differ and why; the differences are an input to the engagement-economics discussion in [`mod-110`](../../mod-110-engagement-economics-and-ai-leverage/).
- **Reconcile against the client's DPA posture.** For client-confidential corpora, the register's AI-tooling implications intersect with the DPA depth read in [`mod-108`](../../mod-108-client-side-ai-policy-and-vendor-selection/). Note which rows the DPA constraints affect (e.g., *"client-provided corpus: NotebookLM free tier is not permitted under DPA; bespoke RAG on firm-side infra required"*) and route the implication back into the research charter.
- **Save the register to the engagement workpaper.** The register, along with the charter (Exercise-adjacent) and the log entries seeded in Exercise 01 and extended in Exercise 02, is the full Chapter 5 artifact set. Keep it versioned; it is consumed by every downstream deliverable in the module and the track.
