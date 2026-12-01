# Exercise 02 — WBS and Burn Plan with AI-Assumed Leverage

**Estimated effort:** 3 hours.

## Objective

Build a **work-breakdown structure (WBS) and burn plan** for the same engagement as Exercise 01, with explicit AI-assumed multipliers per phase, verification time as line items, and the weekly burn-plan matrix that the engagement manager would run against. The deliverable is a two-page WBS plus a one-page burn-plan matrix; together they are the engagement's operational plan.

The point of the exercise is to force verification time into the plan and to turn Chapter 3's abstract multipliers into specific numbers for your engagement. A plan without visible verification time is a plan that will blow up in Chapter 5's recovery loop; the exercise is practice at making verification visible.

## Prerequisites

- Chapters 3 and 5 of this module.
- Exercise 01's engagement anchor and staffing table.
- `mod-103`, `mod-104`, `mod-105`, `mod-106`, `mod-107` for the per-phase AI-involvement surfaces; `mod-109` Chapters 2 and 5 for the verification policy the WBS references.
- A spreadsheet (Google Sheets, Excel, Numbers) or a WBS tool. Markdown tables are acceptable for the deliverable but a live calc helps during authoring.

## Steps

1. **List the engagement's phases.** Four to six phases is the normal range; Chapter 3 names the canonical seven for a strategy diagnostic (mobilisation, hypothesis, research, synthesis, deliverable craft, workshops, handover). Adapt to your engagement's shape.
2. **Decompose each phase into workstreams × tasks.** Each task is a noun — a specific deliverable component or activity — not a verb. Tasks should be small enough that the per-task hour estimate is credible (typically 4–40 hours per task) and large enough that the WBS stays readable (typically 20–50 tasks total for an eight-week engagement).
3. **Attach a pre-AI hour estimate per task.** The hour estimate the firm would have used before AI leverage, split by level (partner / manager / consultant / analyst). This is the baseline against which the AI multiplier applies.
4. **Attach the AI-assumed multiplier per task.** Draw from Chapter 3's starting ranges or your firm's measured numbers. Not every task carries an AI multiplier — purely judgement-heavy tasks keep their pre-AI estimate. Document the AI tool(s) the multiplier assumes.
5. **Add verification time as explicit task nodes.** For every task with a non-trivial AI-assumed multiplier, add a verification-and-sign-off sub-task per the pattern in Chapter 3's "Verification time as an explicit line" section. The verification time typically consumes 20–50% of the hour saving from the AI multiplier; the net saving is the drafting saving minus the verification cost.
6. **Add the mandatory meta-tasks.** Chapter 3's three mandatory WBS nodes: AI inventory and policy setup (mobilisation phase), per-deliverable verification + sign-off (across every research / modelling / deliverable task), weekly replan-trigger review (standing meeting through the engagement).
7. **Produce the WBS artefact.** A two-page table showing phase → workstream → task → pre-AI hours → AI multiplier → verification hours → AI-tool involvement → owner level. Group by phase and workstream for readability.
8. **Build the burn-plan matrix.** Rows are the WBS tasks (or aggregated workstream × phase pairs); columns are the weeks of the engagement; cells are planned hours per level per week per task. Produce the summary row of planned total hours per week per level. Include a planned contingency of 10–20% in the engagement-level totals (higher if the firm is new to this AI-tool pattern).
9. **Walk the plan against the engagement's duration.** Does the week-by-week hour-burn stay inside each level's capacity (partner ~15–20 hours/week at 30–50% utilisation; manager ~32 hours/week at 80% utilisation; consultant ~36 hours/week; analyst ~36 hours/week)? If a week exceeds capacity, the plan is wrong — either the task is bigger than estimated, the week is denser than the engagement can sustain, or the staffing is insufficient. Revise.
10. **Attach the replan-trigger specification.** The threshold at which the plan triggers a replan: per Chapter 5, typically >15% over on a single phase, >10% over on the engagement, or a verification failure on a client-visible claim. Specify what gets escalated to whom.

## Starter guidance

- Resist the urge to put a 0.5 multiplier on every task. The frontier is jagged (`mod-109` Chapter 7); your plan should have some tasks at 0.6 (AI materially helps), some at 0.85 (modest help), and some at 1.0 (no AI help). A plan with uniform multipliers is a plan that has not actually thought about the frontier.
- The verification hour estimate is where plans most commonly under-budget. A rule of thumb: if the drafting saved 10 hours of analyst time, verification will take back 3–6 hours. Err on the high side.
- The weekly replan-trigger review ritual (Chapter 5) is in the WBS as a 30-minute standing meeting across the engagement. In the burn-plan matrix, allocate ~1 hour/week per attendee for prep + attendance.
- If you are using a spreadsheet, build the AI multiplier as a per-row input and the hours as calculated columns. When you later run the Chapter 5 burn-and-recovery loop against actuals, you want to be able to update multipliers and recalculate the plan quickly.
- Name the AI tools specifically. "Deep research" is too vague; "Perplexity Deep Research for landscape sweep; Claude Research for primary-source cross-check" is specific enough to be actionable.
- Build the plan such that the total engagement hours land within 5–10% of the staff plan from Exercise 01. If the plan from Exercise 01 said 1,792 hours but the WBS totals 2,400 hours, one of the two is wrong — reconcile before proceeding.

## Acceptance criteria

The deliverable is complete when:

- The engagement is decomposed into four to six phases × workstreams × 20–50 tasks total.
- Every task has pre-AI hours split by level, AI-assumed multiplier (or 1.0 if no AI involvement), and named AI tool(s) where applicable.
- Verification time is a visible task under every AI-involved task — not a pooled overhead.
- The three mandatory meta-tasks (AI inventory setup, per-deliverable verification + sign-off, weekly replan-trigger review) are present.
- The WBS artefact fits on two pages and is readable without prior context.
- The burn-plan matrix covers every week of the engagement with per-level hour targets and the engagement contingency is 10–20%.
- No week exceeds each level's capacity per utilisation targets.
- The replan-trigger specification names threshold, escalation target, and process.
- The total engagement hours in the WBS reconcile with the staffing plan from Exercise 01 within 5–10%.

## Stretch goals

- Author a second burn plan under two different AI-assumption scenarios: optimistic (multipliers 10% lower than base), pessimistic (multipliers 10% higher). Show how the engagement's contingency usage and client-facing timeline move between the three scenarios. This is the sensitivity analysis the engagement principal should carry into the pricing conversation.
- Build a one-page client-facing version of the burn plan (not the WBS) that the SOW can carry. The client-facing version names AI involvement per phase at a higher level than the WBS; shows the verification commitment explicitly; names the replan trigger protocol as a contractual clause.
- Walk the WBS past an engagement manager at your firm or a friendly firm. Capture the specific tasks they would add or revise; most managers have a mental model of "the task you always forget to include" and will surface it.
- For a project-103 (transformation roadmap) anchor, extend the burn plan to carry the multi-month cadence with change-management artefacts (`mod-111`) as workstreams; the transformation shape has more workstreams and a longer calendar than the diagnostic shape.
- Propose a specific AI-assumed-multiplier measurement instrument: how the engagement team will record actual vs. assumed multipliers per phase, where the data lands in the ledger (`mod-109` Chapter 5), and how the practice-level review (Chapter 6, Chapter 8) consumes it. This is the data loop that makes the next engagement's plan better than this one's.
