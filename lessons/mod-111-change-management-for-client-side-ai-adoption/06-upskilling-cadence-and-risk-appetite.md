# Chapter 6 — The Upskilling Plan, Measurement Cadence, and Risk-Appetite Statement

> *Three artefacts that compound: the upskilling plan says how the workforce gets to the redesigned role; the measurement cadence says how the firm knows it's working; the risk-appetite statement says how far the firm will push before it pulls back.*

## Motivation

The workforce-impact map (Chapter 4) and the role-redesign canvas (Chapter 5) describe a target shape of the function's work. The three artefacts in this chapter are how the client gets to the target and knows they are on track. They compound on each other: the upskilling plan references the canvas's verification discipline, the measurement cadence references the upskilling plan's progression criteria, and the risk-appetite statement references the cadence's trigger thresholds for pulling back.

Together, the three are the operational spine of the handoff to the AI Enablement Lead (Chapter 9). They are also the most commonly missing pieces of change-management decks that look polished but do not survive contact with the first quarter.

## Core concepts

### The upskilling plan — structure

The upskilling plan is a function-wide artefact built out of three tracks that run in parallel for 12–24 months.

**Track 1 — Baseline fluency.** Every worker in the function in scope receives a structured baseline fluency course on the firm's AI stack. Content:

- *Prompt craft fundamentals.* How to specify, decompose, and iterate on prompts for the firm's chosen tool. Grounded in the firm's published prompt library per-function.
- *Verification discipline per role.* The specific verification steps from the Chapter 5 canvas, practised on real role-representative tasks.
- *Policy fluency.* The AI-use policy exhibit from `mod-108` — what is in scope, what is out of scope, what to escalate.
- *Honest uncertainty communication.* The `mod-109` discipline, adapted for the worker's role. Internal workers do not usually need the full consultant-grade uncertainty framework, but they do need the vocabulary and the escalation pattern.

Baseline fluency is 16–40 hours over 60–90 days, depending on role seniority and complexity. The literature from Chapter 3 is cited as the course's empirical anchor so workers understand *why* the verification discipline matters.

**Track 2 — Role-specific application.** Each role in the function receives a role-specific curriculum built from its Chapter 5 canvas. Content:

- *The canvas, walked.* Each quadrant, with the specific AI tools, retrieval connectors, and prompt libraries, practised on representative work.
- *The pilot work.* The pilot quadrant's hypotheses, with structured feedback loops to the function's AI champion.
- *The escalation path.* How the role holder files an issue when AI-produced output fails verification repeatedly.

Role-specific application is ongoing — not a course but a community-of-practice. Monthly case clinics, a Slack or Teams channel, peer pairing on hard pilots.

**Track 3 — Manager and reviewer upskilling.** Managers who review AI-produced work need a different curriculum than the role holders producing it. Content:

- *How to review AI-produced work.* The failure modes managers should look for: confabulated numbers, plausible-but-wrong prose, invisible reasoning paths, over-polished drafts that obscure error.
- *How to coach the role holders.* The verification discipline is a coaching surface; the manager has to build judgment in their reports, not just correct outputs.
- *How to measure progress.* The measurement cadence below; what the manager sees in their monthly review.

Manager upskilling is 12–24 hours over 90 days, on the front end of the program. The investment returns most quickly on managers because they multiply.

### The upskilling plan — grounding in the empirical evidence

Chapter 3's tier-differentiated finding (Brynjolfsson *et al.*) has a direct implication for the upskilling plan: the productivity gains are concentrated in less-experienced workers. This means:

- **The investment-per-head is higher at the senior end.** Senior workers need a smaller productivity-gain-from-AI to justify the training time, so the curriculum has to be shorter and more respectful of their existing capability.
- **The expected productivity-return-per-training-hour is higher at the junior end.** Junior workers will see larger gains from similar training, so the firm should expect — and plan for — larger behavioural shifts in the first-year cohort.
- **The retention and progression implications differ by tier.** The firm's L&D function and HR have to think about whether the fast-gaining juniors will retain into the firm's career ladder. `mod-112` is the consultant's own career-ladder read; the client's ladder read is the client HR's work.

### The upskilling plan — budget and honesty

Honest budget framing for the upskilling plan avoids the two common misses.

- **The L&D budget line for AI upskilling is comparable to prior major technology rollouts.** Firms that treat it as "a webinar" produce workers who cannot execute the Chapter 5 canvas. Firms that treat it as "replace the professional qualification" over-invest.
- **The AI-stack licence is the direct cost; training is a comparable line item.** The licence cost is visible on the CIO's budget; training is on the CHRO's. The two have to be budgeted jointly, which is a Chapter 8 counterpart-map conversation.
- **Underperformance in the first-year of the training should be treated as a training issue, not a performance issue.** This is a commitment the firm makes — or declines to make — explicitly. Firms that allow early AI-skill performance issues to show up in ratings will see workers either over-use (to hit metrics) or under-use (to hide incompetence) the tools.

### The measurement cadence — structure

The measurement cadence is a running rhythm, not a single artefact. It has three layers.

**Weekly layer — function-internal.** The function head and the function's AI champion review:

- Hours spent in each Chapter 5 canvas quadrant, sampled across role holders.
- Verifier-defined quality on substituted-classification tasks (any flagged failures in the week).
- Pilot-quadrant status (what moved, what stayed, what retired).
- Barrier status (any new barriers from the Chapter 2 Step 5 inventory).

Fifteen minutes. Not a meeting; a shared review doc.

**Monthly layer — function-level with CAIO-CHRO shadow.** The function's AI champion walks the month's observed outcomes with the CAIO's representative and the CHRO's representative. Forty-five to sixty minutes. Review:

- Cycle-time for the function's key deliverables (close cycle, FP&A deck, re-forecast, etc.).
- Verifier-defined quality on the AI-produced quadrants.
- Upskilling progression per track; trainings completed, trainings missed, trainings flagged as repeat-needed.
- Pilot quadrant: any pilots graduated, any pilots retired, any new pilots proposed.
- Incidents: any AI-produced output that failed verification *after* leaving the function (reached a stakeholder or external party). This is the most important number in the review; one instance is a serious signal.

**Quarterly layer — Operating-Committee-level.** The CAIO, CHRO, and function head present to the Operating Committee. Ninety minutes. Review:

- Function-level workforce-impact map (Chapter 4) revisions: what moved in classification, what moved in confidence.
- Canvas revisions across the function.
- Risk-appetite statement review (below): any trigger breaches, any proposed revisions to appetite bands.
- Budget reconciliation: AI-stack spend, upskilling spend, pilot-quadrant spend.
- The next quarter's workplan.

The quarterly review is also the natural moment to update the posture memo (Chapter 2). The memo is versioned; the quarterly review produces the next version.

### The measurement cadence — what to measure vs. what to avoid measuring

Three categories of metrics are usable; three are not.

Usable:

- **Cycle-time on specific deliverables.** Objective, observable, hard to game. Close cycle, FP&A-deck turnaround, re-forecast cycle, customer-response time. Comparable to pre-AI baseline.
- **Verifier-defined quality.** Metrics defined by the role's verifiers (per the Chapter 5 canvas verification discipline). For reconciliations: zero-tolerance for out-of-balance output; number of lines flagged for re-work. For FP&A decks: number of citation errors, number of forecast-logic errors.
- **Incident counts.** AI-produced output that reached a stakeholder with an error. This is a *signal*, not a KPI — one incident is worth investigating; zero incidents over long periods may indicate under-reporting, not actual zero.

Not usable:

- **Prompt volume / tool-usage counts.** Measures activity, not productivity. Workers can trivially goose this; it tells leadership nothing. Avoid as a review metric.
- **Self-reported productivity.** Over-estimated in both directions — power users understate their gains; sceptics overstate their time savings; neither is reliable. Use only as a soft signal, never as the primary measure.
- **Headcount vs. output ratios computed retrospectively.** The Chapter 1 ethical line applies. A function-head who has the ratio on their dashboard will optimise against it; that optimisation turns the program into a RIF program, which is a different program the client did not commission.

### The risk-appetite statement — structure

The risk-appetite statement is a one-page artefact that declares, for each category of AI-specific risk, what the firm will accept and what it will not. It is co-authored by the CAIO, the CHRO, Chief Legal, and the function head, signed by the sponsoring executive.

Six categories recur in 2026-era statements.

- **Confabulation into external-facing output.** How tolerant is the firm of an AI-produced number or claim reaching a customer, a regulator, an auditor, or a public document? Usually: *very intolerant*. Verification discipline per Chapter 5 is the primary control.
- **Confabulation into internal decisions.** How tolerant is the firm of an AI-produced analysis materially influencing a decision that was later found to rest on a fabricated number or logic? Usually: *intolerant but accepting of some rate below a threshold*, with a named threshold and a named review path.
- **Vendor-side data exposure.** How much client data, employee data, or proprietary data is the firm comfortable sending to vendor-side model infrastructure? The `mod-108` DPA reading is the empirical anchor. Usually: *moderate to intolerant* depending on data category.
- **Over-reliance on a single vendor or model family.** How exposed is the firm to a single vendor's pricing, policy, or capability changes? Chapter 7's reading of the frontier-lab deployment frameworks informs this. Usually: *intolerant of hard single-vendor lock-in*; the firm maintains the ability to switch vendors on a documented timeline.
- **Skill atrophy in the workforce.** How tolerant is the firm of workers' underlying skills eroding as AI assists more of their work? Usually: *intolerant of total atrophy, accepting of partial shift*. The upskilling plan's human-owned-quadrant emphasis (Chapter 5) is the mitigation.
- **Downstream societal and reputational risk.** How tolerant is the firm of AI adoption producing externalities — customers mistreated by automated interactions, workers mistreated by automated management, etc.? Usually: *intolerant*, with named oversight.

For each category, the statement names:

- The appetite band (intolerant / low tolerance / moderate / high tolerance).
- The primary control that holds the band.
- The trigger that would cause the firm to pull back (lower the appetite) or push forward (raise the appetite).
- The named owner.

### The risk-appetite statement — frontier-lab framings

Chapter 7 is the deep read on this; Chapter 6's risk-appetite statement composes with it. The Anthropic Responsible Scaling Policy, the OpenAI Preparedness Framework, and the Google DeepMind Frontier Safety Framework all publish explicit vendor-side appetite statements for frontier-model risk. The firm's own risk-appetite statement is the mirror artefact: what is the firm willing to accept from the vendor's declared appetite?

A sophisticated statement names, per category:

- The vendor's published posture on that risk category, if available.
- The firm's posture *relative* to the vendor's posture — more conservative, aligned, or less conservative.
- The specific vendor commitments or missing commitments that influenced the firm's choice.

### How the three artefacts compound

- **The upskilling plan is sized by the Chapter 5 canvas.** More pilot-quadrant work implies more community-of-practice time; more substituted-quadrant work implies more verification-discipline training.
- **The measurement cadence is sized by the risk-appetite statement.** Low tolerance for confabulation-into-external-output implies tighter weekly review of verifier-defined quality on externally-facing deliverables.
- **The risk-appetite statement is informed by the measurement cadence.** Observed incident rates revise the appetite over time; the quarterly review is where the revision happens.

The three are a closed loop. Breaking any one of them breaks the others.

## Example: risk-appetite statement row for the running engagement

One row of the Commercial Finance function's risk-appetite statement, for the category *confabulation into external-facing output*:

- **Category:** Confabulation into external-facing output (investor materials, audit-deliverable, regulatory-filing-feed).
- **Appetite band:** Intolerant. No AI-produced content enters an external-facing deliverable without two-source verification per the Chapter 5 canvas.
- **Primary control:** Two-source verification discipline on all reconciliations, FP&A deck line items, and re-forecast numbers; spec-based verification on template analyses that feed external output; mandatory escalation for any pattern of verifier-flagged failure.
- **Trigger:** Any single incident of an AI-produced number reaching an external-facing deliverable in error → immediate pause of AI-produced work on external-facing output; incident review within five business days; AI Enablement Lead and Chief Legal involved.
- **Named owner:** CFO (overall); Head of Commercial Finance (operational); Chief Legal (incident path); CAIO (tooling).

Five additional rows cover the other categories. The statement is signed by the sponsoring CFO, the CAIO, the CHRO, and Chief Legal. The AI Enablement Lead inherits it as the operational posture the three-year plan is executed against (Chapter 9).

## Summary

- The upskilling plan has three tracks: baseline fluency, role-specific application, manager-and-reviewer. The investment is highest at the junior end (per Chapter 3's tier-differentiated finding) but the senior-end curriculum is non-trivial.
- Underperformance in the first-year training is treated as a training issue, not a performance issue; the firm commits to this explicitly or declines.
- The measurement cadence runs weekly (function-internal), monthly (function + CAIO + CHRO shadow), and quarterly (Operating Committee). The cadence revises the Chapter 4 map and the Chapter 5 canvasses over time.
- Usable metrics: cycle-time, verifier-defined quality, incident counts. Not usable: prompt volume, self-reported productivity, retrospective headcount-vs-output ratios.
- The risk-appetite statement declares the firm's appetite across six categories: confabulation-into-external, confabulation-into-internal, vendor-side data exposure, single-vendor over-reliance, skill atrophy, downstream externalities. Each category names appetite band, control, trigger, and owner.
- The risk-appetite statement composes with Chapter 7's reading of frontier-lab deployment frameworks; the firm's appetite mirrors (or deliberately diverges from) the vendor's published appetite.
- The three artefacts compound: the canvas sizes the upskilling plan; the risk-appetite statement sizes the measurement cadence; the cadence revises the appetite. Breaking any one breaks the others.
