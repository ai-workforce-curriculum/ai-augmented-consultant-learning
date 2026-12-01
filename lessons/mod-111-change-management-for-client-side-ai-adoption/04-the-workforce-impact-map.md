# Chapter 4 — The Workforce-Impact Map as an Engagement Artefact

> *A workforce-impact map is not a headcount forecast. It is a per-role picture of where AI assistance is likely to substitute, augment, or leave the work alone — with confidence bands and named evidence, so the client's executive can make an informed call.*

## Motivation

The workforce-impact map is the first of the six change-management artefacts the engagement produces. It feeds the role-redesign canvas (Chapter 5), the upskilling plan (Chapter 6), and the risk-appetite statement (Chapter 6). A workforce-impact map that is honest about its confidence bands produces a role-redesign canvas and an upskilling plan that are usable; a workforce-impact map that pretends to be a precise headcount forecast produces artefacts that collapse the moment the first quarterly review shows reality diverging from the point estimate.

This chapter defines the artefact — what it is, what it isn't, how it's built, and how it compounds with the empirical base from Chapter 3.

## Core concepts

### What a workforce-impact map is

A workforce-impact map is a one-page-per-function artefact that shows, for each role in the function in scope, three things:

- **The pre-AI work mix.** What tasks the role currently performs, decomposed into a handful of task categories that sum to 100% of a representative workweek.
- **The AI-impact classification per task category.** Each task category is classified along the jagged-frontier spectrum from Chapter 3: *substituted* (AI reliably produces the output and the human verifies), *augmented* (AI accelerates the human producer meaningfully), *outside-the-frontier* (AI assistance is unreliable and the work remains human). The classification carries a confidence band (high / medium / low) and names the evidence that supports the classification.
- **The three-year outlook.** Per task category, a directional note — stable / expanding / contracting — on the likely movement over the next three years. This is a directional claim, not a point estimate.

The map is explicitly *not* a headcount forecast. It is explicitly *not* a layoff plan. It is explicitly *not* a per-person assessment. It is a role-level picture of the work, calibrated against the Chapter 3 evidence base, with ownership for execution handed to the client's AI Enablement Lead (Chapter 9).

### What goes on the map, in order

The map is built by a deliberate sequence of steps. The consultant producing one for the first time should follow the sequence; experienced consultants will collapse steps but should not skip them.

**Step 1 — Define the functional scope.** The map covers one function (Commercial Finance, Supply Chain Planning, Customer Service, etc.), not the firm. A whole-firm workforce-impact map is a different artefact (a workforce strategy, not a change-management artefact) and is out of scope for a level-30 consultant on a role-redesign engagement.

**Step 2 — Enumerate the roles in scope.** Each role in the function is listed. For a mid-market Commercial Finance function this is typically six to ten roles: Head of Commercial Finance, FP&A Director, FP&A Manager, Senior Financial Analyst, Financial Analyst, Business Partner Lead, Financial Systems Specialist, Close & Consolidations Lead, Treasury Analyst, Credit & Collections Analyst. Role granularity matches the client's actual org chart; invented or merged roles produce a map the client cannot act on.

**Step 3 — Decompose each role into task categories.** For each role, name five to eight task categories that together sum to 100% of a representative workweek. The categories are produced by interview (per `mod-104`) and by reviewing calendar and timesheet data where available. For a Senior Financial Analyst role, the categories might be: data extraction and reconciliation (25%), standard-template analysis (20%), ad-hoc analysis (15%), deck production (15%), stakeholder communication (10%), review of junior work (10%), training and other (5%). The percentages are the current pre-AI mix.

**Step 4 — Classify each task category along the jagged frontier.** For each task category, name the frontier position: substituted, augmented, outside-the-frontier. The classification cites Chapter 3's evidence. For data extraction and reconciliation, the classification would be *augmented* with high confidence, citing the Peng *et al.* / Ziegler *et al.* developer-productivity evidence for the structured-query side and the Noy & Zhang writing-task evidence for the write-up side. For ad-hoc analysis that requires novel synthesis, the classification might be *outside-the-frontier* with medium confidence, with a note that the frontier is moving.

**Step 5 — Attach a confidence band per classification.** High / medium / low. The band is not a decoration; it determines how the map propagates into Chapter 5's role-redesign canvas. High-confidence classifications produce canvas commitments; low-confidence classifications produce canvas experiments. Confidence bands are also inherited by the Chapter 6 risk-appetite statement.

**Step 6 — Produce the three-year outlook per task category.** A directional claim (stable / expanding / contracting) with a one-sentence justification. "Expanding" means the AI-impact classification is likely to intensify — a currently-augmented task is likely to become more augmented; an outside-the-frontier task is likely to move inside the frontier — over the three-year horizon. "Contracting" means the opposite (rare but possible for tasks where regulation is likely to constrain AI use). "Stable" is the honest default when neither direction is clearly supported.

**Step 7 — Compose the one-page-per-role view.** Each role gets a one-page visual: a stacked bar of the pre-AI task mix with the frontier classification shaded, the confidence bands annotated, and the three-year outlook as an arrow per category. The visual fits one page; the role's underlying data and sources fit an appendix.

**Step 8 — Compose the function-level view.** On one page: all roles in the function, each as a row; the aggregate AI-impact footprint for the function; the function's overall confidence posture; the three-year outlook summary. This is the executive-facing page.

### What the workforce-impact map does NOT show

Three things the consultant should refuse to put on the map, even when asked.

- **Per-person assessments.** The map is role-level. "John has 40% of his work substituted; Sarah has 60%" is not an artefact the consultant produces. This is Chapter 1's ethical line in artefact form.
- **Headcount deltas.** The map does not translate role-level work-shift into headcount. If the client asks for headcount implications, the consultant produces a *separate* artefact that explicitly flags: "headcount outcomes depend on redeployment vs. reduction decisions, workflow design, scope expansion decisions, and other factors outside the scope of this analysis." The separate artefact is owned by the client's HR function, not by the consultant.
- **A productivity percentage claim at the role level.** "Senior Financial Analyst productivity will rise 32%" is not a claim the Chapter 3 literature supports. The map shows *where* the productivity shift is likely and *how confident* that classification is; it does not multiply to a role-level percentage.

Refusing to put these on the map is the point. A map that includes them is a liability for the client (they will be read as a layoff plan or a productivity-guarantee) and a liability for the consultant (they will be litigated later).

### How the confidence bands are set

The confidence band on each task-category classification is set by three tests. All three apply.

- **The empirical test.** Does the Chapter 3 literature or more recent work directly support the classification at this task type? Direct support is "high"; adjacent support is "medium"; absence or contradicting signals is "low".
- **The engagement-evidence test.** Has the engagement team observed the AI tool performing this task type on representative client data, under representative conditions? Direct observation inside the engagement is "high" (for this client, this stack); absence of in-engagement observation lowers the band by one notch.
- **The frontier-motion test.** Is the frontier likely to move the classification within three years (per Chapter 7's reading of the deployment-framework landscape)? If yes, the confidence in the current classification is lowered one notch but the three-year outlook direction is strengthened.

The three tests compose. A task category can be classified "substituted with high confidence" only if the literature supports it, the engagement team has seen the tool doing it, and the frontier is not likely to retreat from it. Most classifications end up with medium confidence; that is correct for the state of the evidence in early 2026.

### How the workforce-impact map carries into the other artefacts

The map is not a standalone deliverable. It is the input to everything downstream.

- **Into the role-redesign canvas (Chapter 5).** For each role, the canvas picks up the task-category classification and the confidence band and produces the per-role redesign: what work the human still owns, what work the AI stack produces, what verification discipline runs between them. Low-confidence classifications produce canvas experiments (pilots); high-confidence classifications produce canvas commitments (rollouts).
- **Into the upskilling plan (Chapter 6).** The map's augmented and outside-the-frontier classifications identify the skills the workforce needs: AI-tool fluency for augmented tasks, judgement and verification discipline for substituted tasks, deep-domain capability for outside-the-frontier tasks (which remain human). The upskilling plan is organised around these three.
- **Into the measurement cadence (Chapter 6).** The per-role augmented and substituted classifications produce the specific tasks that get measured — cycle time, output quality, verifier-defined quality on substituted tasks. Low-confidence classifications get instrumented first because they are the classifications most likely to be revised.
- **Into the risk-appetite statement (Chapter 6).** The substituted classifications feed the "where is a confabulation most dangerous" conversation; the outside-the-frontier classifications feed the "where will AI assistance degrade output quality" conversation.
- **Into the handoff to the AI Enablement Lead (Chapter 9).** The map is the atlas the Lead inherits. The Lead's first-year workplan is to validate the map's low-confidence classifications, expand the map to the roles out of engagement scope, and run the measurement cadence that updates the map over time.

### Common failure modes

Four failure modes recur in first-time workforce-impact maps. The consultant producing one should check for all four before handing it to the sponsor.

- **Over-granularity.** A map with fifteen task categories per role is unreadable. Five to eight categories per role is the usable range.
- **Under-granularity at the function level.** A function-level map that merges two distinct roles (e.g., Senior Financial Analyst and FP&A Manager) obscures the biggest redesign decisions. Keep roles separate even when they share work.
- **Hidden point estimates.** A map that shows "substituted: 35%" without a confidence band or source is a point estimate in disguise. Bands and sources make the map honest.
- **Vendor-stack-free classification.** A map whose classification does not depend on which specific AI stack the client uses will mislead. If the client's stack is Microsoft Copilot plus Azure OpenAI with no additional retrieval or vendor-specific tooling, the "substituted" and "augmented" categories will look different than for a client stack built around Claude Enterprise plus a bespoke retrieval layer. Name the stack the map assumes.

## Example: one row of the running engagement's workforce-impact map

The running engagement's workforce-impact map (Commercial Finance function) has rows for each role. The Senior Financial Analyst row, in abbreviated form:

| Task category | % of workweek | Frontier classification | Confidence | 3-yr outlook | Evidence |
|---|---|---|---|---|---|
| Data extraction & reconciliation from ERP / BI tools | 25% | Augmented | High | Expanding | Peng et al. 2023 (SQL-adjacent); engagement observation in weeks 3–5. |
| Standard-template monthly analysis | 20% | Augmented, trending substituted | Medium | Expanding | Dell'Acqua et al. 2023 (template tasks inside frontier); in-engagement pilot in weeks 5–7. |
| Ad-hoc novel synthesis for business partner | 15% | Outside-the-frontier (stays human) | Medium | Stable to expanding | Dell'Acqua et al. 2023 (outside-frontier task behaviour); CFO interview in week 2. |
| Deck production for FP&A pack | 15% | Augmented | High | Expanding | Noy & Zhang 2023 (writing tasks); in-engagement observation on two cycles. |
| Stakeholder communication (meetings, emails) | 10% | Augmented in prep; human in meeting | Medium | Stable | Noy & Zhang 2023; engagement observation. |
| Review of junior analyst work | 10% | Augmented | Low | Expanding | Adjacent evidence only; frontier-motion caveat. |
| Training, other | 5% | Human | N/A | Stable | — |

The row reads cleanly: the human work is still the ad-hoc novel synthesis and the stakeholder meetings; the other work is augmented or trending-substituted. The confidence bands flag which classifications are safe to commit to in the Chapter 5 canvas (the high-confidence rows) and which should be piloted first (the medium- and low-confidence rows). The three-year outlook column flags where the frontier is likely to move.

The paired function-level view sums seven rows across the seven Commercial Finance roles into a one-page executive view. The CFO, CAIO, CHRO, Chief Legal, and the three BU CFOs all read the function-level view in the Chapter 2 posture-memo meeting; the role-level views are appendix references.

## Summary

- The workforce-impact map is a role-level picture of pre-AI work mix, jagged-frontier classification per task category, confidence band, and three-year outlook. One page per role; one page per function.
- The map is deliberately *not* a headcount forecast, a per-person assessment, or a role-level productivity percentage. Refusing those is the point.
- The map is built by an eight-step sequence: functional scope → roles → task-category decomposition → frontier classification → confidence bands → three-year outlook → per-role visual → function-level visual.
- Confidence bands are set by three tests: empirical, engagement-evidence, frontier-motion. Most classifications land at medium confidence, which is correct for 2026.
- The map is the input to the role-redesign canvas (Chapter 5), the upskilling plan (Chapter 6), the measurement cadence (Chapter 6), the risk-appetite statement (Chapter 6), and the handoff to the AI Enablement Lead (Chapter 9).
- Failure modes: over-granularity, under-granularity at function level, hidden point estimates, vendor-stack-free classification. Check for all four before shipping.
- The running engagement's Senior Financial Analyst row illustrates the usable granularity: seven task categories per role, frontier classification plus confidence plus outlook plus named evidence.
