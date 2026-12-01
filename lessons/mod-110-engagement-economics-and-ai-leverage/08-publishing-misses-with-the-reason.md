# Chapter 8 — Publishing Misses with the Reason

> *The engagement debrief and the firm's internal review are where the AI-adjusted economics actually learn. The temptation is to publish the wins and quietly file away the misses; the discipline is to publish both, and especially the misses, with the specific reason — what the AI-assumed productivity was, what it actually was, and why the gap opened up.*

## Motivation

The economics in Chapters 1–7 depend on the AI-assumed productivity multipliers being honest. The multipliers are honest only if they are calibrated against actual engagement data — not against the firm's marketing claim, not against the trade press, not against the partner's optimism. Calibration happens in the debrief. A firm whose debriefs publish only wins will develop multipliers biased upward; every engagement will be sold on optimistic assumptions and run on optimistic plans, and every engagement will miss. A firm whose debriefs publish both wins and misses with the specific reason for each builds a honest measurement that compounds over years.

The same logic applies to the individual consultant. A consultant whose engagement history records only successes — because the misses were quietly absorbed or blamed on client factors — is a consultant whose judgement under AI leverage will not improve. A consultant whose history records specific misses with specific AI-assumption diagnoses is a consultant who can carry a defensible claim about "how we use AI on engagements like this" to the next engagement.

This chapter is the discipline of publishing honestly. It covers the engagement debrief structure, the firm's internal review surface, the specific vocabulary for naming an AI-assumption miss, the three failure modes of publishing misses (overgeneralisation, scapegoating the tool, cosmetic diagnoses), and the connection to Likierman's judgement work from `mod-109` Chapter 6.

## Core concepts

### What a debrief publishes

Every engagement produces a debrief. A healthy debrief covers four surfaces:

- **Economic outcome.** Price, hours, contribution margin, realisation rates, variance from plan, and the AI-stack ROI number from Chapter 6. The numbers, not the narrative.
- **Deliverable outcome.** The deliverable's reception by the client, the verification-pass rate, any post-delivery corrections, the hostile-reviewer catch rate.
- **Team outcome.** Working hours, burnout indicators, verification quality, apprenticeship surface (what did the analysts and consultants learn?).
- **AI-assumption outcome.** For each phase of the engagement, the AI-assumed multiplier, the observed multiplier, and the specific reason for any gap. This is the chapter's load-bearing section.

The debrief is read by the engagement team, the practice principal, the firm's methods-and-tools group (where one exists), and sometimes the firm-level economics committee. A debrief that is readable only to the engagement team has leaked value; a debrief that is comprehensible only through the engagement team's institutional memory will not inform the next engagement.

### The AI-assumption outcome section specifically

The AI-assumption outcome is a table or a short structured summary, phase by phase, with four columns:

- **Phase.** Mobilisation / hypothesis / research-desktop / research-interviews / quant / synthesis / deliverable craft / workshops / handover.
- **AI-assumed multiplier.** The number used in the burn plan (Chapter 3). E.g., 0.6 for research-desktop.
- **Observed multiplier.** The number the actuals suggest. E.g., 0.75.
- **Reason for gap.** A one-paragraph diagnosis of why the observed number differs from the assumed.

The reason column is where the discipline lives. Common honest diagnoses:

- "AI-tool capability gap: the deep-research tool produced research-landscape sweeps that required significantly more verification than our prior engagements, because the private-company data sources in this industry are underrepresented in the tool's training."
- "Prompt-library gap: our standard prompts for market-sizing models did not cover this industry's cost-structure shape, and the first two attempts produced sizings that failed primary-source check. We iterated to a working prompt but spent 20 analyst-hours on prompt engineering not in the plan."
- "Data-shape gap: the client's cost data was in a legacy ERP export format the modelling AI stack could not parse reliably; analysts rebuilt in Excel, which eliminated the AI-leverage assumption for the quant phase."
- "Verification-standard tightening: our pre-flight review flagged more issues than prior engagements because the deliverable's board audience raised our internal bar; the verification time grew accordingly."
- "Team-fluency gap: this engagement's analysts were new to the deep-research tool stack; ramp time consumed 15 of the planned hours before they were productive."
- "Scope-creep: the client expanded the quant workstream in Week 4 without a fee adjustment; our capacity plan absorbed the hours and the apparent AI miss is partially the uncounted scope."

Each diagnosis is specific, testable, and connects to a specific action — prompt-library investment, intake-checklist addition, team-training investment, policy update. A diagnosis that does not connect to an action is not actually diagnostic.

### The three failure modes of publishing misses

Publishing misses badly is sometimes worse than not publishing at all. Three failure modes recur.

- **Overgeneralisation.** The engagement team concludes "AI-assisted market sizing is unreliable" from one bad engagement, and the firm restricts AI involvement in sizing across the board. The specific issue was the client's ERP export shape; the generalisation is wrong and expensive. The discipline is to attribute the miss to the specific narrow cause before generalising; the next engagement with better-shaped data will land normally.
- **Scapegoating the tool.** "The model is just worse than we expected." This is a cover for failures that were actually diagnostic of a prompt problem, a verification-policy problem, or a team-ramp problem. The honest diagnosis separates tool failure (which is sometimes real) from prompt / policy / ramp failure (which is usually what is happening). Firms whose debriefs always blame the tool are firms that never invest in the fixes that would prevent the next miss.
- **Cosmetic diagnoses.** The debrief names the gap but the reason is vague — "the AI was less helpful than expected on this engagement" — with no specific mechanism, no specific action, and no specific target for the next engagement. Cosmetic diagnoses allow the debrief to exist without the engagement actually learning; they are the firm-level equivalent of "we'll be more careful next time."

The counter to each: specific-mechanism language ("the tool produced verification-failing outputs on private-company claims because the training distribution underrepresents private company data"), specific-action language ("we are adding an intake checklist that flags engagements with legacy-ERP export data for Excel-build budget"), and specific-target language ("on the next engagement with this shape we budget the quant phase at 0.95 multiplier, not 0.65").

### The firm-internal review surface

A firm running the discipline at scale has a cadence of firm-internal reviews that consume debrief output.

- **Practice-level AI-economics review** (quarterly). The practice principal reviews the AI-assumption variances across all engagements in the practice. Patterns surface: which phases are consistently missing, which AI tools are consistently underperforming, which engagement shapes are consistently absorbing their AI assumption. The output feeds practice-level investment decisions (prompt libraries, intake checklists, team training).
- **Firm methods-and-tools review** (quarterly or bi-annual). Cross-practice review of tool-level, prompt-level, and policy-level patterns. The firm's chief methods officer or equivalent runs this; the output is the next cycle of tool procurement, prompt-library release, verification-policy update.
- **Firm economics committee review** (annual). The managing partner's forum for firm-wide margin analysis under AI adoption. The debrief data rolls up to margin, realisation, and AI-stack ROI at firm scale. The output shapes the next year's rate-card decisions, strategic-bet positioning (Chapter 6), and firm-level AI-investment envelope.

Each cadence consumes honest debriefs as input. A firm whose practice-level review in Q3 only sees engagements that landed near-plan will miss the pattern that is forming across its underperforming engagements; the pattern surfaces first in the debriefs and from there into the cadence.

### Publishing the miss to the client

Some misses require client-visible publication, not just firm-internal. Three scenarios:

- **A verification failure reached the client.** A deliverable claim turned out to be wrong after client exposure. The debrief includes a client-facing correction (per `mod-109` Chapter 5's post-incident process) and the engagement principal names the specific AI-assumption gap to the client in the correction. "The sizing on slide 12 was derived from an AI-drafted calculation that we verified against one primary source but not against the second source we usually use; the second source has since confirmed a different number. The corrected figure is $X. We have updated our internal policy to require both primary-source checks on this class of claim." Clients are surprised by this level of transparency; they also forgive it more readily than vague mea culpas.
- **A miss affected the deliverable but was caught internally.** The debrief is firm-internal; the client sees the final deliverable without the dropped scope element and the principal (if asked) acknowledges the internal pivot. The client does not need a detailed AI-assumption post-mortem; they need the quality delivered.
- **A pattern of misses is emerging in the firm's engagements with similar shape.** If the firm has learned that AI-adjusted sizing on legacy ERP data is unreliable, that pattern can and should be named in the firm's thought leadership — a published essay, a conference talk, a shared working paper. "When AI leverage does not land" is a legitimate publication topic and is more useful than one more case study on AI success.

The client-visible publication is calibrated to severity; the firm-internal publication is uncalibrated and comprehensive.

### The connection to Likierman and the six elements of judgement

`mod-109` Chapter 6 reads Andrew Likierman's "The Elements of Good Judgment" (HBR 2020) and the six elements — learning, trust, experience, detachment, options, delivery. Publishing misses with the reason is the learning element, operationalised.

Specifically:

- **Learning.** Likierman names learning as the ability to listen and read for what is actually said. The debrief that publishes the AI-assumption miss is the engagement actually listening to what happened, not what the team hoped happened.
- **Detachment.** Likierman names detachment as the ability to separate oneself from one's position. The debrief that avoids scapegoating the tool or the client is the engagement practising detachment — the miss was something the team did, not something that happened to the team.
- **Delivery.** Likierman names delivery as follow-through. The debrief that connects diagnosis to specific action for the next engagement is the engagement practising delivery.

A firm with a mature debrief discipline is a firm that systematically develops the six Likierman elements across its consulting workforce. A firm without the discipline develops the elements by accident in the consultants who happen to have the self-practice; it loses the ones who do not.

### The self-practice version

The firm-level cadence is the formal structure. The individual consultant has a self-practice version that is equally load-bearing.

A monthly 30-minute self-debrief over the consultant's own engagement portfolio:

1. **What did I assume about AI on each engagement I ran this month?** The specific multipliers, the specific phases.
2. **What actually happened?** Variance per phase, named with the specific reason.
3. **What am I going to change in my next engagement's assumptions?** The lesson converted to a plan.
4. **What am I publishing to the firm / to clients / to my network?** The surface the consultant is willing to be accountable to publicly.

The practice compounds. A consultant two years into it has a specific, defensible view of where AI leverages which work, calibrated against their own engagements rather than the firm's or the trade press's. This is the view that makes partner-track credible — and the view that lets the consultant step out independently with honest P&L assumptions.

### The honest "we missed" announcement

Three sample openings for the honest firm-wide "we missed" communication, calibrated to severity.

- **Minor miss, internal.** "On the Industrial Distributor diagnostic, Q3, our quant-phase AI multiplier was assumed at 0.6 and observed at 0.95. The specific cause was legacy ERP export shape incompatible with our modelling AI stack; we have added an intake checklist item on ERP export format and we will budget 0.9 multiplier on future engagements with this data shape until we invest in the parser utility."
- **Significant miss, practice-internal.** "Three of the eight diagnostics we ran in the industrial vertical this half missed their AI-adjusted plan by more than 15% on the research-desktop phase. The shared cause is the deep-research tool's sparse coverage of private-company industrial data; our verification burden on these engagements is substantially higher than our generic multiplier assumed. For the industrial vertical specifically we are adjusting the research-phase multiplier from 0.6 to 0.8 and investing in a supplementary industrial-specific research-data subscription."
- **Major miss, firm-wide.** "Our Q1 2026 margin on AI-adjusted engagements came in at 29% vs. our plan of 34%. The gap is distributed across practices but concentrated in the engagements where we conceded price on the pricing-defence conversation (Chapter 4 patterns) without the hours gain we projected. We are tightening the engagement-level replan trigger, investing in prompt-library maturity, and raising the price-defence floor across engagements in Q2."

Each announcement is specific, diagnostic, and action-connected. The partners who read them do not love them; they trust the firm more because of them.

## Example: the running engagement's debrief AI-assumption table

The eight-week diagnostic from the module's running example. The debrief's AI-assumption outcome section:

| Phase | Assumed multiplier | Observed multiplier | Reason for gap |
|---|---|---|---|
| Mobilisation | 1.0 | 1.0 | No gap. |
| Hypothesis + issue tree | 0.9 | 0.95 | Slight gap. Consultant chose to iterate hypothesis structure more than usual given new-to-client partner; attributed to engagement-start variance, not AI-assumption failure. |
| Research — desktop | 0.6 | 0.75 | Moderate gap. Deep-research tool produced strong candidate landscape but verification burden on three private-company sources was heavier than generic model assumed. Specific cause: industrial B2B private-company data sparsity in training distribution. |
| Research — interviews | 0.85 | 0.85 | No gap. Interview synthesis via Claude performed to prior-engagement baseline. |
| Quant — modelling | 0.6 | 0.95 | Large gap (described in Chapter 5's Week-5 replan). Legacy ERP export format incompatible with modelling AI stack; analysts rebuilt in Excel. Specific cause: data-shape gap; adding intake-checklist item. |
| Synthesis | 1.0 | 1.0 | No gap. |
| Deliverable craft | 0.75 | 0.8 | Modest gap. Pre-flight hostile-reviewer pass flagged more exhibits than prior engagements; verification time grew. Specific cause: board-audience raised internal bar; standard outcome, carry forward. |
| Workshops | 0.8 | 0.85 | Modest gap. Pre-read AI drafting landed; live-facilitation prep unchanged. |
| Handover | 1.0 | 1.0 | No gap. |

Overall engagement multiplier: assumed 0.82 (planned 1,792 hours against pre-AI equivalent of ~2,180 hours); observed 0.90 (actuals of ~1,970 hours against the same ~2,180 baseline). Variance of ~180 hours (~10% of plan) concentrated in quant and research-desktop phases.

Actions taken:

- Intake checklist updated to flag legacy ERP export format with budget adjustment.
- Industrial-vertical research-phase multiplier raised from 0.6 to 0.75 for subsequent engagements.
- Modelling-AI prompt library extended for industrial cost-structure patterns (16 hours of consultant time invested in the library).
- Firm's methods-and-tools group flagged on the ERP-parsing utility as a wider firm investment.

The debrief is 2 pages; the AI-assumption table is the single most load-bearing exhibit on it. Three months later the next industrial-vertical engagement lands within 3% of its plan because the lessons were carried forward.

## Summary

- The engagement debrief covers four surfaces: economic, deliverable, team, and AI-assumption outcomes. The AI-assumption outcome section is this chapter's load-bearing surface.
- The AI-assumption section is a per-phase table of assumed vs. observed multipliers with a specific reason for each gap. Reasons connect to specific actions.
- Three failure modes to avoid: overgeneralisation ("AI sizing is bad" from one case), scapegoating the tool, cosmetic diagnoses that name the gap without a mechanism or action.
- Firm-internal review cadence consumes debriefs: practice-level (quarterly), methods-and-tools (quarterly / bi-annual), economics committee (annual). The cadences produce firm-wide investment decisions.
- Some misses require client-visible publication, especially when a verification failure reached the client; the specificity of the acknowledgement is what earns client trust.
- The practice connects to Likierman's six elements of judgement (`mod-109` Chapter 6) — learning, detachment, delivery each operationalise in the honest debrief.
- The self-practice version is a monthly 30-minute personal debrief over the consultant's portfolio; compounding over years, it builds the defensible AI-productivity view that makes partner-track or independent-practice credible.
- The running example's debrief lands at a 0.82-assumed, 0.90-observed engagement multiplier; the 10% miss is concentrated in two specific phases with specific diagnoses and specific actions carried forward.
