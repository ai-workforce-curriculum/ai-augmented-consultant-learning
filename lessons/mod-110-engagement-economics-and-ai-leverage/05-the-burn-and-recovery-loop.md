# Chapter 5 — The Burn-and-Recovery Loop

> *The engagement is sold on an AI-assumed burn plan. Weekly, measure the actual burn against the plan. When reality diverges from the plan, replan honestly with the client — not when it is already too late. This is the operational cadence the engagement principal and the engagement-owning consultant run.*

## Motivation

The WBS and burn plan in Chapter 3 is a claim. The engagement is the test. Every week between kickoff and handover, actual hours are burned against actual tasks; actual AI-assumed productivity either materialises or does not; actual verification time either matches plan or does not. The engagement that runs well is not the engagement that got the plan right (no plan survives the engagement); it is the engagement that noticed the gap between plan and reality within one week of its opening, named the gap honestly, and took one of three specific actions — adjust the work, adjust the scope, or adjust the fee — before the gap became a crisis.

The burn-and-recovery loop is the cadence that runs this. It is a specific ritual: a weekly review, with specific measurements, a specific decision tree, and a specific escalation path to the client. Under AI leverage the loop has to be more disciplined than it was pre-AI, because the AI-assumed productivity multipliers from Chapter 3 are the single most uncertain variable in the plan — more uncertain than any other hour estimate — and the failure mode of letting them slide for three weeks is catastrophic for the engagement's margin and the client's confidence.

This chapter is the operational cadence. It is less about new concepts and more about the mechanics of running the loop under pressure.

## Core concepts

### The weekly cadence

The core ritual is a 30-minute Monday-morning engagement-team meeting with a fixed agenda. The manager runs it; consultants attend; analysts attend; the principal attends at least every other week, and every week if the engagement is tight.

The agenda:

1. **Actuals vs. plan for the prior week** (10 minutes). Actual hours burned by level and by workstream; actual deliverable state vs. planned state; actual AI-assumed productivity landing vs. assumed. Numbers, not narratives.
2. **Variance diagnosis** (10 minutes). Where the plan and actuals diverged, why. One of: AI delivered less than assumed; verification took longer than assumed; scope expanded; client delay; team sickness or churn; estimation error.
3. **Replan trigger assessment** (5 minutes). Does the variance cross the replan threshold? The default threshold: a single phase or workstream running >15% over hours plan, or cumulative engagement running >10% over hours plan, or a verification failure that will force rework of a client-visible exhibit.
4. **Action decisions** (5 minutes). One of: no action (variance within tolerance); internal reallocation (shift hours between workstreams within the plan); escalate to principal (variance beyond consultant authority); invoke replan protocol with client (variance beyond engagement-team authority).

The ritual is non-negotiable; the engagement that skips it twice in an eight-week engagement is the engagement that loses margin by the end. The 30-minute cap is also non-negotiable; conversations that need more time move out of the ritual into their own sessions.

### The three measurements that matter most

Dozens of things can be measured on a running engagement. Three are load-bearing; the ritual spends its ten minutes on these first.

- **Hours-to-plan variance per phase.** Actual burned hours divided by planned burned hours for each in-flight phase, cumulatively. A number over 1.0 is over-budget; under 1.0 is under-budget (which is not always good — may signal missing work). Tracked per level and per workstream so the variance can be localised.
- **AI-multiplier variance per phase.** The AI-assumed multiplier for the phase (per Chapter 3) vs. the actual multiplier observed. If the research-sweep multiplier was assumed at 0.6 and the actuals suggest 0.9, the AI did not accelerate as expected and the plan is wrong for the rest of this phase and probably the next similar one.
- **Deliverable-state vs. plan.** The engagement owes specific deliverable components at specific week-ends; the ritual asks for each, is it where plan said it should be? A deliverable component behind plan is a leading indicator of a hours-over-budget week ahead.

A fourth, lower-frequency measurement — verification-pass rate — is tracked across the engagement (per `mod-109` Chapter 5's ledger) and reviewed in the weekly ritual when it drifts below 90% (i.e., >10% of AI-produced claims fail primary-source verification on first pass, signalling a model or prompt issue that needs its own intervention).

### The replan decision tree

When variance crosses the threshold, the engagement team runs a specific decision tree rather than improvising. Four nodes, in order:

1. **Can we absorb the variance inside the engagement's contingency?** If the engagement was planned with a 10–15% contingency (per Chapter 3) and the variance can be covered within it, log the variance and continue. No scope / timeline / fee change.
2. **Can we reallocate hours within the plan?** If one workstream is over-burning but another is under-burning, can hours shift between them while delivering the same scope? The manager decides; the principal is informed. No scope / timeline / fee change; internal reallocation only.
3. **Can we re-sequence to deliver the same scope on a modestly extended timeline?** If the client's steering committee has a flexible date and the scope is intact, a one- or two-week extension can be negotiated internally with the firm (absorbed into margin or partly absorbed into a next-engagement credit). Principal decides; client informed if the extension affects their calendar.
4. **Must we invoke the replan protocol with the client?** When variance cannot be absorbed by the first three nodes, the principal convenes with the client sponsor and offers one of three honest options: (a) narrow scope to fit the original plan, (b) extend timeline with a modest fee increase, (c) absorb the overrun on the firm's margin for relationship reasons and commit to recovering the pattern on the next engagement. Each option is explicit; the client chooses.

The tree is run in order. Jumping to node 4 when node 2 would have worked wastes client goodwill; staying at node 1 when node 4 is clearly needed destroys client trust later.

### Replanning honestly with the client

Node 4 — the client conversation — is where the engagement's professional standing is actually tested. The honest conversation has four moves.

1. **Name the variance specifically.** "We are three weeks into the research phase; our burn plan assumed the AI-assisted market sizing would take 40 hours and it has taken 65." Vague ("things are running tight") is worse than specific; specific ("a 60% overrun on the sizing") invites a specific decision.
2. **Explain the variance without hiding the AI assumption.** "Our assumption was that the deep-research tool would produce a credible first-pass sizing against our usual primary-source cross-check. In practice the tool's output on this industry needed substantially more verification than we had budgeted for, because the industry data is sparse on the private-company side." The AI-assumed productivity did not land; say so.
3. **Offer the three options explicitly.** "We see three paths: narrow the sizing to the top three sub-segments, which fits the original plan; extend by one week with a ~7% fee increase; or deliver on the original timeline with the top five sub-segments but lower primary-source depth on sub-segments four and five. We recommend option one; which option would you like?"
4. **Commit to the recovery.** "On future engagements with this profile we will budget sizing verification at the observed rate rather than the AI-assumed rate; we will carry a wider contingency on first engagements with new AI-tool capabilities. We will publish the lesson internally — this is in our engagement-debrief practice per Chapter 8."

The move the client remembers is the honesty, not the variance. Clients forgive variance; they do not forgive variance that was hidden from them until it blew up.

### What not to do when variance opens up

Three common failure modes under pressure, each visible in the weekly ritual if the team is running it honestly.

- **Silently absorb the overrun on the team's weekends.** Analysts and consultants work extra hours; the burn plan looks healthy; the manager closes the week on plan. The engagement burnout is unmeasured but real, and the firm pays in next-quarter attrition. The honest move is to name the overrun in the ritual, decide which node of the tree to invoke, and stop pretending the plan is holding.
- **Blame the AI tool.** "The model is just worse than we expected." This is sometimes true; it is also sometimes a cover for a prompt the team did not iterate on, a prompt library the firm did not invest in, or a verification policy too loose for the deliverable bar. Diagnose precisely — was it the model, the prompt, the input data, the verification standard? — before escalating. The debrief in Chapter 8 lives on this diagnosis.
- **Wait until Week 7 to replan a Week-4 problem.** The engagement team waits because they hope Weeks 5 and 6 will recover; they do not; by Week 7 the client conversation is urgent and the options have narrowed. The honest conversation at Week 4 would have offered three good options; the honest conversation at Week 7 offers one bad one.

The weekly ritual exists to force the honest conversation at Week 4. Teams that skip the ritual to "get back to work" are deferring the conversation to Week 7 and will pay for it.

### The firm-internal escalation path

Some variances cannot be fixed at the engagement level. The principal's second-order job is knowing when to escalate within the firm and to whom.

- **Partner escalation.** When the engagement is likely to miss its contribution margin by more than 15%, when client relationship risk is material, or when a verification failure has exposed an AI-slop issue that reached the client. Partner-level is where cross-engagement reallocation and client-recovery conversations happen.
- **Methods-and-tools escalation.** When the AI-tool capability gap is diagnostic of a wider firm issue — the deep-research tool producing bad outputs on an industry where the firm has other engagements, the modelling AI stack producing inconsistent code, the interview-synthesis pipeline missing a category of signal. The firm's methods partner pulls the issue into the firm-level tooling review (per Chapter 6).
- **Firm-wide risk escalation.** When the variance involves a verification failure that surfaced a confabulation in a client-visible deliverable, trigger `mod-109` Chapter 5's post-incident ledger entry and the firm's incident-response process. This is below the client-notifiable bar for most variances but above it when the confabulation reached an external audience.

Each path has its own cadence; the engagement team knows which path is right for which variance before the variance happens.

### Measuring the right thing

The burn plan's hours are the easiest thing to measure and not the most important. The engagement's genuine health depends on three measurements that are less visible but more diagnostic:

- **Client satisfaction signals, running.** Mid-engagement steering committee affect, the client sponsor's response time to the principal's emails, side-channel feedback from the client's middle-layer stakeholders. These are leading indicators of the final survey; a declining trajectory in Week 5 is worth more than a clean burn plan.
- **Deliverable quality trajectory.** The hostile-reviewer pre-flight (per `mod-109` Chapter 3) run on mid-engagement drafts is the most honest early-warning for deliverable quality. If the pre-flight at Week 4 is finding material confabulation, the engagement will not clear the Week-7 partner review; act now.
- **Team health signals.** Analyst and consultant working hours trajectory, verification-pass-rate trajectory, rework rate on first-draft exhibits. A team running 55+ hour weeks in Week 3 will not sustain through Week 8; the ritual catches this and escalates to partner for reallocation help.

The weekly ritual carries the hours measurements as the surface metric and reviews the three deeper measurements as the leading indicators behind them.

## Example: a Week-4 replan conversation, running engagement

The eight-week diagnostic, Week 4 close. The burn plan assumed the quantitative modelling phase (Weeks 3–5) would use ~340 hours total; actuals through Week 4 show 265 hours burned with the phase 50% complete, implying ~530 hours to completion — a 56% overrun on the phase. The variance is diagnosed: the AI-assumed modelling multiplier was 0.6 (the firm had measured ~0.65 on three prior engagements), but the specific client data this time has structural issues that the model cannot reliably handle, and the analysts are rebuilding substantial portions by hand.

**Monday ritual (Week 5), variance diagnosis:** AI-assumed multiplier of 0.6 is running closer to 0.95 — essentially no AI leverage on this engagement's modelling. Root cause: the client's cost data is in a legacy ERP export format the model cannot parse reliably and the firm has not invested in the parsing utility needed. Not a model-quality issue; a data-shape issue the engagement's intake missed.

**Decision tree:** Contingency (10%, ~180 hours) cannot cover a projected 190-hour overrun on this phase alone. Reallocation (node 2) — some hours can shift from the Options workstream, which is tracking under-plan — but only ~60 hours. Re-sequencing (node 3) — a one-week extension would help but the client's steering committee date is fixed because of a board meeting. Node 4 required: client replan conversation.

**Client conversation, principal + client sponsor, Thursday of Week 5:**

Principal: "We have a specific issue I want to flag early. Our quantitative modelling phase assumed AI co-pilot leverage that is not materialising on your cost data because the data shape is harder for the tooling than we projected. We are seeing about a 55% overrun on this phase. Three options for discussion.

Option one: narrow the cost analysis to the two top sub-segments (Industrial Fasteners and Electrical Components) rather than all five. We can deliver the full depth there and a lighter benchmark on the other three. Fits the original fee and timeline.

Option two: deliver all five sub-segments at full depth with a one-week timeline extension and a ~5% fee increase — about $36K — to cover the additional analyst hours.

Option three: deliver all five at full depth on the original timeline with lower primary-source cross-check on sub-segments three to five. This is the one I would recommend against — it risks the deliverable's standing with your board.

We would recommend option one. On future engagements with this ERP shape we will carry a specific line item for data-parsing utilities; we will publish this lesson internally. What is your preference?"

**Client sponsor:** "Board wants all five. Can we do option two?"

**Principal:** "Yes. I will send the revised SOW with the fee adjustment this afternoon."

The conversation takes 25 minutes. The engagement recovers at option two; the firm absorbs ~$15K of the overrun as goodwill above the fee increase; the deliverable clears the Week-8 board moment. The debrief in Chapter 8 writes up the data-parsing-utility lesson and the firm's next engagement in this vertical carries the line item.

## Summary

- The burn-and-recovery loop is a weekly 30-minute ritual with a fixed agenda: actuals-vs.-plan, variance diagnosis, replan-trigger assessment, action decisions.
- Three load-bearing measurements: hours-to-plan variance per phase, AI-multiplier variance per phase, deliverable-state vs. plan. A fourth — verification-pass rate — is reviewed when it drifts.
- Replan decision tree runs in order: absorb within contingency; reallocate within plan; re-sequence with internal timeline flexibility; invoke client replan protocol. Each node has a different cost and a different authority.
- The honest client conversation at Node 4 is four moves: name the variance specifically, explain without hiding the AI assumption, offer three explicit options, commit to the recovery lesson.
- Three failure modes under pressure: silently absorbing the overrun on team weekends; vaguely blaming the AI tool; waiting until Week 7 to replan a Week-4 problem.
- Three deeper measurements — client satisfaction signals, deliverable quality trajectory, team health — are the leading indicators behind the hours surface metric.
- The running example's Week-5 replan arrives at a scope-preserved, fee-increased option (option two) in a 25-minute client conversation, with a specific recovery lesson published internally.
