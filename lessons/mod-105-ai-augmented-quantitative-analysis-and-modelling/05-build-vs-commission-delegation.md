# Chapter 5 — Build-vs-Commission: When to Delegate the Model to an Analyst, Software Engineer, or AI Engineer Peer

> *The Level-30 consultant commissions and reviews. When the engagement crosses the line from "the deliverable is an exhibit" to "the deliverable is a thing that runs", the IC work moves sideways to the peers who own that depth. The consultant's job at that moment is to scope the handoff, not to build.*

## Motivation

The prior four chapters operated the Level-30 quant workstream in its *commissioning-and-review* shape: the consultant specifies, the model drafts, the consultant verifies, the exhibit carries the band. The output is a slide, a memo, an exhibit — an artifact the client reads once and acts on. This is the native deliverable shape of a strategy, operations, or diligence engagement.

But modern consulting engagements increasingly ship *things that run* — a prototype dashboard the client's team will use after the engagement ends; an internal tool that automates a diagnostic the consultant found; a data pipeline that keeps feeding a KPI; a bespoke RAG assistant for a specific team. When the engagement requires one of these, the consultant has a decision to make: *build it IC-level, commission it to a peer, or scope it out*.

This chapter operates that decision. It specifies the signals that distinguish an exhibit-shaped deliverable from a thing-that-runs; names the two peer roles that own the build depth (`ai-assisted-software-engineer` at level 20 and `applied-ai-engineer` at level 30); names the analyst role below the consultant that owns IC-level analytical craft (`ai-augmented-analyst` at level 20); and provides the scoping-pack shape the consultant hands over at the delegation moment. The role-ladder discipline is from [`mod-101/01`](../mod-101-role-ladder-and-engagement-contract/01-level-30-scope-and-the-ladder-around-you.md); this chapter is the quant-shape instantiation.

The engagement-economics implications of each delegation path are the depth read in [`mod-110`](../mod-110-engagement-economics-and-ai-leverage/).

## Core concepts

### The three failure modes at the boundary

The Level-30 consultant, working under AI leverage, has three characteristic failure modes at the build-vs-commission boundary:

- **IC-level drift.** The consultant builds the thing themselves because "the AI makes it easy". A week later, the thing is 70% working, nobody has code-reviewed it, there is no test suite, no error handling, no deployment path, and the engagement clock has burned. This is the most common failure under current frontier-model leverage, precisely because the models can produce plausible code fast enough that the consultant feels productive while actually taking on IC debt the engagement cannot afford.
- **Over-scoping.** The consultant commissions a prototype that becomes a product — a six-month build when the engagement window is six weeks. The engineering peer onboards but has no realistic landing path. This pattern tends to come from under-specifying the "thing that runs" at scoping time; the deliverable grows between scoping and delivery because its boundaries were never named.
- **Under-commissioning the analyst.** The consultant does IC-level analytical work (writing the notebook, cleaning the data, building the reproducibility pipeline) that an analyst on the team could do better, faster, and more reproducibly. The analyst runs light because the consultant did the IC work; the engagement loses the analyst's leverage; the consultant ships artifacts that would have been cleaner if an analyst had owned the mechanics.

The chapter's framing is the recovery from each of these. The decision tree below is the operating discipline.

### The decision: exhibit vs thing-that-runs vs ongoing capability

At the start of a quant workstream (or when a new sub-question surfaces mid-engagement), ask three questions in order:

1. **Is the deliverable an exhibit the client reads once, or a thing the client's team uses after we leave?** Exhibit → stays in the consultant-plus-analyst scope. Thing-that-runs → engineer peer(s).
2. **If thing-that-runs: is it a one-off prototype we hand over, or an ongoing capability the client operates?** One-off prototype that supports *this* engagement's recommendation → `ai-assisted-software-engineer` at level 20 (or a more senior engineer). Ongoing capability with eval, iteration, deployment, and ownership → the engagement team may not be the right vehicle at all; the chapter names when to defer the whole build down the line.
3. **If exhibit: is the IC-level analytical work (data pulls, SQL depth, notebook management, reproducibility) owned by an analyst on the team, or am I about to do that work myself?** Analyst on team → analyst owns the IC mechanics, consultant verifies and signs. No analyst → explicit choice: tighten scope, scope in an analyst, or do the IC work knowing the engagement economics ([`mod-110`](../mod-110-engagement-economics-and-ai-leverage/)) are different.

The consultant's default answer, under AI leverage, drifts toward "I can do this myself quickly with the model's help". The discipline is to hold the default at "what role does this work?" and act accordingly.

### What each peer role owns

Four roles figure in the decision tree. Their scopes, as relevant to this module:

#### `ai-augmented-analyst` (level 20, below the consultant)

Owns: IC-level analytical craft. Pulling data, writing SQL that runs against the client's warehouse, Python / Pandas notebooks, dbt transformations, reproducibility pipelines (DVC / dvc-lite, Papermill, uv-locked environments), AI-assisted notebook workflows (Code Interpreter, Claude Code, Cursor), verification of numerical results at the IC level. For a quant workstream: writes the analysis, maintains the workpaper, surfaces the figures, and does the AI-assisted analytical commissioning described in the analyst track's own modules.

The consultant commissions the analyst with: the business question, the sources, the acceptance criteria. The consultant does *not* commission the analyst with "write this SQL for me"; the analyst is at level 20, not a transcription service. The analyst's AI co-pilot work is the analyst's own operating surface.

#### `ai-assisted-software-engineer` (level 20, sibling track in AI Engineering)

Owns: AI-assisted engineering at the IC level — Cursor / Claude Code / Copilot-driven coding of applications, prototypes, internal tools, and CI/CD-shipped work. For an engagement that needs a shipped artifact — a dashboard the client's team will use, a small internal tool that automates a diagnostic, a client-side configured piece of Zapier / Airtable / Retool work — this is the role the consultant commissions.

The commission shape: a scoping pack (below), an acceptance test, a review cadence. The consultant does *not* commission the engineer with "build me a thing"; the commission is scoped to a specific artifact with specific inputs, acceptance criteria, and a defined end state.

#### `applied-ai-engineer` (level 30, sibling-peer in AI Engineering)

Owns: AI-application-layer IC work — prompt engineering at production grade, retrieval-augmented generation (RAG) architectures, agent orchestration, evaluation and iteration, production deployment of AI-enabled applications. For an engagement that needs an AI-powered artifact the client will operate — a bespoke AI assistant over a corpus, a RAG system for a specific team, a workflow where an agent runs steps — this is the role.

The commission shape is heavier than for the engineer-at-20, because the artifact typically has evaluation and iteration loops. The consultant scopes the business question, the data posture ([`mod-108`](../mod-108-client-side-ai-policy-and-vendor-selection/)), the evaluation harness at a non-technical level, and the end-state criteria; the peer at level 30 owns the technical depth.

#### The consultant (Level 30, this track)

Owns: the business question, the engagement charter, the hypothesis, the commissioning, the verification, the exhibit, the recommendation. The consultant does not own IC-level engineering depth; does not own IC-level analytical depth; does not own production AI-system depth. The consultant *commissions and reviews* across all three.

### The scoping pack: what the consultant hands over

Whichever peer role the consultant commissions (analyst, software engineer, applied AI engineer), the scoping pack has the same six sections. The pack lives in the engagement workpaper folder and is the artifact a partner spot-audit checks first when the delegation is in question.

1. **Business question in one sentence.** Same shape as the workstream specification from [Chapter 1](01-commissioning-ai-drafted-quantitative-analysis.md). Why this work exists; what decision it supports.
2. **Deliverable definition.** What the thing is when it is done. For an analyst commission: the specific analysis output (a verified sizing, a driver-tree model, a sensitivity workpaper). For an engineer commission: the specific artifact (a dashboard at a URL, a script with a defined CLI, a service with a defined endpoint). The definition is testable — a reader can check whether the thing exists and is working.
3. **Inputs and sources.** Everything the peer needs to do the work: data sources with access paths, credentials routing, client-side vendor constraints ([`mod-108`](../mod-108-client-side-ai-policy-and-vendor-selection/)), existing workpaper lines the new work builds on.
4. **Acceptance criteria.** How the consultant will know the work is done and correct. For an analyst commission: the five-step verification loop from [Chapter 2](02-the-number-verification-discipline.md), with specific workpaper-line coverage. For an engineer commission: the acceptance tests the engineer runs before handing back (unit tests, smoke tests, user-facing scenario pass-throughs).
5. **Scope boundary.** What is out of scope. Named explicitly — "this does NOT include production monitoring, user authentication, or a second client tenant". Over-scoping happens when the boundary is implicit.
6. **Review and sign-off cadence.** When the consultant and peer meet, what artifacts show up at each meeting, who co-signs the final deliverable.

The pack takes under two hours to write. Writing it saves the engagement a week of ambiguity for a sub-engagement that would otherwise over-scope.

### Signals: "build this yourself" vs "commission to peer"

A short diagnostic for when the consultant notices themselves drifting into IC-level work. If more than one of the following is true, the work has crossed the build-vs-commission line:

- You are writing code that will need to be *maintained* beyond this engagement (as opposed to code that runs the analysis once and is archived).
- You are writing a tool that another user — someone not on the engagement team — will operate.
- You are adding error handling, logging, authentication, or deployment infrastructure.
- You are integrating with a client-side system that has its own operational lifecycle (a CRM, a data warehouse, a production application).
- You cannot describe the code you just wrote as "the arithmetic in my analysis" — it is doing more than arithmetic.
- You are stacking more than a day's work of what was supposed to be "a quick AI-assisted thing I'll do myself".

If the signals fire: stop building, write the scoping pack, commission the peer. The engagement economics ([`mod-110`](../mod-110-engagement-economics-and-ai-leverage/)) favour the commission; the risk posture favours the commission (unmaintained consultant-built code is a liability the client inherits); and the deliverable quality favours the commission (an engineer at level 20 produces shippable code faster than a consultant does with AI help).

### The analyst commission in depth

The most common delegation, and the one most often under-executed on AI-leveraged engagements, is the commission *down* to the analyst. The signals are different from the engineer commission:

- The work involves data at the client-scale (millions of rows, multiple tables, SQL depth).
- The work involves a reproducibility artifact that will be referenced across multiple workstreams.
- The work involves AI-assisted notebook workflows at a grade the consultant has not been drilled in (Papermill reproducibility, dvc-tracked outputs, Cursor-driven refactors of analytical code).
- The engagement team includes an analyst and the consultant is doing the analyst's IC work.

Where any of these is true, the commission shape is: the consultant writes the scoping pack (same six sections), the analyst produces the workpaper and the verified output, the consultant verifies and co-signs, the exhibit lands under the consultant's name. The analyst's AI co-pilot work — which may be substantial, and which may include the Shape P1 / P2 / P3 / P4 moves from [Chapter 1](01-commissioning-ai-drafted-quantitative-analysis.md) — happens inside the analyst's track-specific operating discipline. The consultant's commissioning is at the *business-question* layer, not at the "please write this SQL" layer.

The consultant's engagement value, in this frame, is *not* to do the work the analyst can do better. The engagement value is: frame the question, verify the numbers, carry the uncertainty, land the recommendation.

### The engineer commission in depth

When the engagement crosses into a thing-that-runs, the commission to `ai-assisted-software-engineer` (or `applied-ai-engineer` for AI-enabled artifacts) is heavier. Three practical moves:

- **Define the build at the smallest useful scope.** "A dashboard that shows these three charts, backed by a CSV the client's team updates weekly" beats "a BI integration". The MVP that supports the engagement's recommendation — not the roadmap the client might take forward.
- **Name the handoff state.** Where does the artifact live when the engagement ends? Who owns it after? If the answer is "nobody — this is an engagement-time prototype only", say so in the scoping pack. If the answer is "the client's IT team", that implies code review, documentation, and a handoff ceremony that the scope needs to include.
- **Carry the AI-code-provenance posture.** AI-drafted code in a client-shipped artifact raises the same issues as AI-drafted numbers in an exhibit — the engineering peer verifies, tests, and signs off; the artifact ships under their name. The engineer's track has its own disciplines for this (`ai-assisted-software-engineer`); the consultant commissioning is at the "what should this artifact do" layer, not at the "please refactor this into a clean class" layer.

### What stays with the consultant

Across all the delegation moves, four responsibilities do not delegate:

- **The business question.** The one-sentence frame is the consultant's. If it changes mid-engagement, the consultant re-scopes, not the peer.
- **The verification at the consultant layer.** The analyst runs the five-step verification loop at the IC level; the consultant does the partner-walk-back test ([Chapter 2](02-the-number-verification-discipline.md)) against the exhibit. These are different tests at different altitudes.
- **The exhibit and the recommendation.** The exhibit lands under the consultant's name. The band discipline ([Chapter 4](04-honest-uncertainty-bands-in-quantitative-exhibits.md)) is a consultant-layer discipline — the analyst can produce the sensitivity table; the exhibit framing is the consultant's.
- **The client relationship.** The engineer or analyst may interact with the client on specific technical questions; the engagement relationship is the consultant's. Delegation is internal; the client sees the consultant.

## Example: the specialty-coffee engagement, five delegations

Return to the engagement thread through the module. Across the ten weeks, the consultant makes five delegation calls:

- **Delegation 1 — analyst (level 20).** The sizing workpaper, the driver-tree P&L, the startup-cost waterfall, the breakeven workpaper, and the NPV workpaper are all built by the analyst. The analyst runs the Shape P1 / P2 moves with their own AI co-pilot stack; the consultant commissions each workstream with a scoping pack and verifies with the five-step loop. Each workpaper is co-signed; each exhibit lands under the consultant's name.
- **Delegation 2 — analyst (level 20).** A cohort-retention estimate from the client's existing adjacent-DTC business. The analyst pulls the data from the client's warehouse, builds the cohort view, and hands over a verified retention curve. The consultant uses the curve as the "closest available evidence" for retention in the NPV ([Chapter 4](04-honest-uncertainty-bands-in-quantitative-exhibits.md) footnote).
- **Delegation 3 — `ai-assisted-software-engineer` (level 20).** The client wants an interactive version of the NPV model so their CFO's team can run their own scenarios after the engagement ends. The consultant scopes: a web app with the driver-tree inputs as sliders, the scenario spread as the output chart, hosted at a URL the client's team can access, with the scenario definitions pre-loaded. The engineer builds it in three days; the consultant verifies the arithmetic against the workpaper; the engineer signs off on the code and the deployment.
- **Delegation 4 — `applied-ai-engineer` (level 30), deferred.** The client's head of digital asks if we could build a subscriber-churn-prediction model to feed back into the retention estimate. The consultant scopes it: this is an ongoing-capability build (training data pipeline, retraining cadence, evaluation harness, deployment integration) that an engagement-time commission cannot land well. The consultant produces a scoping memo for a follow-on engagement with an `applied-ai-engineer` lead, rather than trying to force it into the current engagement window. The CEO reads the memo and schedules the follow-on.
- **Delegation 5 — do-not-commission.** The CDO asks for "a dashboard that monitors our launch metrics against plan, live, after launch". The consultant scopes it as out-of-engagement: a BI tool implementation with the client's own data team is the right vehicle, not an engagement-time build. A one-page scoping note goes to the CDO with the list of BI vendors on the client's approved list and the recommended monitoring KPIs; the engagement does not build the dashboard.

Each delegation is in a scoping-pack file in the engagement folder. Each peer's deliverable is co-signed. Each consultant-level verification is logged.

**What the consultant does not do.** Build the interactive NPV app themselves because "Cursor + Claude Code makes it quick". Pull client-warehouse SQL themselves rather than commission the analyst. Try to land the churn-prediction build inside the current engagement because the client would be "excited to see it". Build the BI dashboard because "I can wire a Looker Studio in an afternoon". Each of those is the IC-level-drift failure mode; each costs the engagement more than it saves.

## Summary

- The Level-30 consultant commissions and reviews. When the deliverable is an exhibit, the IC analytical work defers down to `ai-augmented-analyst` (level 20). When the deliverable is a thing that runs, the IC engineering work defers sideways to `ai-assisted-software-engineer` (level 20) or `applied-ai-engineer` (level 30).
- The three failure modes at the boundary: IC-level drift (the consultant builds it themselves under AI leverage); over-scoping (the prototype becomes a product); under-commissioning the analyst (the consultant does the analyst's IC work and the analyst runs light).
- The decision runs in three questions: exhibit or thing-that-runs? One-off prototype or ongoing capability? If exhibit, analyst-owned IC mechanics or consultant-doing-the-IC-work?
- Each delegation lands in a scoping pack with six sections: business question in one sentence; deliverable definition; inputs and sources; acceptance criteria; scope boundary; review and sign-off cadence. The pack takes under two hours; it saves the engagement a week of ambiguity.
- Diagnostic signals for "stop building, commission the peer": maintenance beyond the engagement; a user not on the engagement team; error handling / auth / deployment; integration with a client operational system; code that isn't just arithmetic; more than a day's work stacking on a "quick thing".
- The analyst commission at level 20 is the most common delegation on AI-leveraged engagements and the one most often under-executed. The consultant's engagement value is to frame the question, verify, carry the uncertainty, and land the recommendation — not to do the work the analyst can do better.
- The engineer commission for a thing-that-runs defines the build at the smallest useful scope, names the handoff state, and carries the AI-code-provenance posture — the engineer verifies, tests, and signs off, and the artifact ships under their name.
- Four responsibilities do not delegate: the business question; the consultant-layer verification (partner walk-back); the exhibit and the recommendation; the client relationship. Delegation is internal; the client sees the consultant.
- The engagement-economics implications of the delegation calls are the depth read in [`mod-110`](../mod-110-engagement-economics-and-ai-leverage/); the role-ladder framing this chapter instantiates is in [`mod-101/01`](../mod-101-role-ladder-and-engagement-contract/01-level-30-scope-and-the-ladder-around-you.md).
