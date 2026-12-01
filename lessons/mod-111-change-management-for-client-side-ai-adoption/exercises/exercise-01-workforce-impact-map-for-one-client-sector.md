# Exercise 01 — Workforce-Impact Map for One Client Sector

**Estimated effort:** 3 hours.

## Objective

Author the engagement-scope workforce-impact map for one function (sector of the client's workforce) using the Chapter 4 artefact definition. The deliverable is one page per role plus a function-level one-pager; together they are the atlas the Chapter 5 canvasses, the Chapter 6 upskilling plan, and the Chapter 9 handoff will be built on.

The point of the exercise is to force the specific honesty disciplines from Chapter 4: role-level granularity, named frontier classification, explicit confidence bands, cited evidence, and the refusal to produce per-person assessments, headcount deltas, or role-level productivity percentages.

## Prerequisites

- Chapters 1, 3, and 4 of this module. Chapter 1 for the ethical line; Chapter 3 for the evidence base you will cite; Chapter 4 for the artefact structure.
- `mod-104` on qualitative interviewing — the task-category decomposition in Step 3 depends on role-holder interviews.
- `mod-108` Chapter 7 on the engagement-scope AI inventory — your classification is stack-specific and references the client's AI inventory.
- A specific engagement context: (a) a real engagement you are on or have recently finished, or (b) one of the three project outlines in [`projects/`](../../../projects/) — `project-101` (strategy diagnostic), `project-102` (governance advisory sprint), or `project-103` (transformation roadmap).
- A specific function in scope: Commercial Finance, Supply Chain Planning, Customer Service, Marketing, HR Shared Services, or equivalent. Choose a function with 6–10 distinguishable roles and a workforce you have access to interview or shadow (or a realistic published proxy if the engagement is hypothetical).

## Steps

1. **Define the functional scope in one paragraph.** Name the function, the roles in scope, the pre-AI representative workweek per role (approximate hours), and the AI stack the engagement assumes. If the stack is still being decided, name the two or three candidate stacks and pick one to anchor; note that the map will be re-run against alternate stacks if the decision changes.
2. **Enumerate the roles in scope.** Six to ten roles, matching the client's actual org chart (or the published proxy's). Avoid inventing or merging roles; a role that does not exist as a distinct headcount does not belong on the map.
3. **For each role, decompose the pre-AI workweek into five to eight task categories summing to 100%.** Produce the decomposition by: three role-holder interviews (per `mod-104`); review of the role's representative calendar / timesheet / deliverables where available; calibration against two to three published job descriptions for the same role in peer firms. Note: for a hypothetical engagement, cite the published job descriptions you used as proxy.
4. **Classify each task category along the jagged frontier.** Per Chapter 4: *substituted*, *augmented*, *outside-the-frontier*. Each classification cites named evidence (Chapter 3's papers or more recent work) and, if possible, engagement-observation evidence. Include a one-sentence rationale per classification.
5. **Attach a confidence band to each classification.** High / medium / low, per the three-test rubric in Chapter 4 (empirical, engagement-evidence, frontier-motion). Most classifications will land at medium; low-confidence classifications are flagged for Chapter 5 canvas pilots.
6. **Produce the three-year outlook per task category.** Directional only (stable / expanding / contracting), with a one-sentence rationale. Rationale should cite Chapter 7's reading of frontier-lab frameworks where relevant.
7. **Compose the per-role one-pager.** Header with role name and pre-AI workweek summary; a stacked-bar or table showing the task-category decomposition shaded by frontier classification; confidence bands and three-year arrows annotated; evidence citations in a sidebar. One page per role; data and sources in an appendix.
8. **Compose the function-level one-pager.** All roles as rows; aggregate AI-impact footprint for the function; function-level confidence posture (what the function as a whole is sure vs. unsure of); three-year summary direction. This is the page the sponsoring executive will read first.
9. **Compose the 'what this map does not show' note.** One paragraph explicitly stating: this map does not include per-person assessments, headcount deltas, or role-level productivity percentages; these are deferred to the Chapter 5 canvas, the client's HR process, and the Chapter 6 measurement cadence respectively.
10. **Pressure-test with a peer.** Walk the function-level one-pager past a peer (another consultant, a mentor, a role-holder). Capture the one classification they pushed back on and either revise or document the counter-argument.

## Starter guidance

- The "substituted" classification should be *rare* in a 2026 map — most "substituted" claims deserve a medium-confidence pilot in the Chapter 5 canvas before they become commitments. A map with four or five "substituted-high-confidence" classifications across 50 task categories is credible; a map with twenty of them is almost certainly over-claiming.
- "Augmented" is the most common classification for 2026. Do not be shy about it; a map that classifies everything as "outside-the-frontier" to avoid risk is as miscalibrated as a map that classifies everything as "substituted".
- The task-category decomposition is what the role holders recognise. If you decompose a Senior Financial Analyst's week into categories that the three actual Senior Financial Analysts you interviewed do not recognise as their week, the map will not be taken seriously.
- Confidence bands are load-bearing. They are what separates a map from a prediction. Every classification needs a band; a map without bands will be read as a point-estimate prediction.
- Cite the evidence specifically. "Dell'Acqua et al. 2023" is better than "the empirical literature"; "Dell'Acqua et al. 2023 field experiment, Section 5, task type B" is better still.
- If the engagement is hypothetical and you do not have role-holder interview access, use published job descriptions (LinkedIn, Glassdoor, Indeed, firm career sites) for the specific role at peer firms, and flag the map as "proxy-grounded; to be re-calibrated with role-holder interviews before signing".

## Acceptance criteria

The deliverable is complete when:

- The functional scope is defined in one paragraph with the AI stack named.
- Six to ten roles are enumerated, matching a real or published-proxy org chart.
- Each role has five to eight task categories summing to 100% of the workweek.
- Each task category has: a frontier classification, a cited evidence source, a confidence band, a three-year outlook direction, and a one-sentence rationale.
- Per-role one-pagers exist for every role in scope; the function-level one-pager exists.
- The 'what this map does not show' note is present and explicit.
- No per-person names, no headcount deltas, no role-level productivity percentages appear anywhere in the artefact.
- A peer-review pass has produced one captured objection and a revision or counter-argument.

## Stretch goals

- Author the parallel map for a *second* function at the same client (or a proxy second function), and compose a one-page cross-function pattern read: which classifications repeat across functions, which are function-specific, where the confidence bands diverge.
- Produce the map against *two* different candidate AI stacks (e.g., Claude Enterprise + custom retrieval, vs. Microsoft Copilot for Microsoft 365 + Azure OpenAI). Compare how the frontier classification shifts between stacks; this is the material for the CAIO's Chapter 8 vendor conversation.
- Walk the function-level one-pager past a real role-holder in the function. Capture what they recognise, what they do not, and what they would add. Revise the map and document the revisions.
- Pair the map with a `mod-109` Chapter 1 confidence-qualifier dictionary: for each confidence band (high / medium / low), name the specific qualifier language the deliverable will use with the client. Consistency in the language is what makes the map readable across the engagement team.
- Author a parallel view for the three-year horizon: a second one-pager showing the map *as it might look in three years* under the base-case scenario from Chapter 7. Explicitly flag this as scenario planning, not prediction.
