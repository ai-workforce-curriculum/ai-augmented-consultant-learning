# Chapter 4 — Handoff Contracts: Down, Sideways, Up, and Out

> *Half of this job is knowing which questions are not yours to answer. The other half is handing them off clean.*

## Motivation

Chapter 1 named the ladder. Chapter 3 told you to label a "deferred" column in every engagement phase. This chapter gives you the **handoff contracts** — a working routing table for every question that lands on an L30 consultant's desk and does not belong there.

A level-30 consultant on a live engagement typically fields, in a week, dozens of asks that are shaped like AI-related consulting questions. Many are yours. Many are not — they belong to an analyst, an engineer, a risk engineer, a governance analyst, a managing consultant, an enablement lead, an engineering manager, a governance architect, a head of governance, a CAIO, or — client-side — to legal, procurement, HR, IT identity, or SecOps. Taking on work that belongs to a neighbour is the single most common cause of burnout at L30 this cycle; silently letting work drift to the wrong neighbour is how an engagement's AI posture becomes incoherent by week three.

The handoff is cheap when it is explicit and named at the right altitude. Three questions, answered in sixty seconds each, route 90% of asks correctly. The remaining 10% are where you earn your pay.

## Core concepts

### The three routing questions

Ask, in order:

1. **Is this at engagement scope, or beyond it?** If beyond (multi-engagement firm policy, in-house multi-year transformation at the client, board-level firm or client question, regulator-facing posture), route **up**.
2. **Is this IC analytical / engineering / governance-operational legwork I should be consuming, not producing?** If yes, route **down**.
3. **Is this a peer discipline's craft, where I commission but do not re-build?** If yes, route **sideways**.

If "no" to all three, it is yours.

A fourth routing destination — **out** — covers everything client-side that an engagement does not touch: legal opinion, procurement execution, IT identity, SecOps / DFIR, HR. The consultant feeds signal; the function owns the outcome.

### Route **down**: IC craft and operational legwork

Three roles sit below you on the AI-Workforce / AI-Engineering / AI-Governance ladders this track positions against. Route **down** when the question is IC craft or operational legwork.

**`ai-augmented-analyst` (level 20, AI Workforce).** The IC analyst craft this role consumes but does not re-perform. Route down for:

- AI-assisted SQL, notebook workflow, dashboard authoring on an engagement.
- Reproducible analytical paths — the queries, the transforms, the sensitivity-table regeneration — behind any number in the engagement deliverable.
- IC-level number-verification mechanics — "did this pivot sum match that pivot?" type checks.
- Day-to-day prompt craft on a specific analytical artifact.

What you own, by contrast, is the **engagement-level translation** of the analyst's output: which number lands in the deck, which sensitivity ranges carry forward, which exhibit the CFO sees Friday. `mod-105` is where this handoff is practiced in depth.

**`ai-assisted-software-engineer` (level 20, AI Engineering).** IC-scope AI-assisted engineering. Route down for:

- Cursor / Claude Code / Copilot IC-mechanics on a prototype engagement.
- Agent-authoring mechanics (MCP tool wiring, AGENTS.md authoring at IC depth).
- IC-level repo setup for a client-facing prototype.

What you own is the engagement-level question of *whether* a prototype belongs in the deliverable at all, *what* it demonstrates, and *how* it hands off to the client's build team at engagement close. `mod-105` and `mod-110` treat this.

**`ai-governance-analyst` (level 15, AI Governance).** Operational governance legwork that an engagement consumes. Route down for:

- AI-system / vendor / use-case intake triage at the client, when the client has an analyst in place.
- Inventory maintenance.
- Framework crosswalks (NIST AI RMF ↔ ISO/IEC 42001 ↔ EU AI Act) at the clause level.
- First-draft impact assessments the consultant then reviews at engagement scope.

What you own is the engagement-scoped translation: "given the analyst's crosswalk, what does the client do differently this quarter and in the policy exhibit we're drafting?" `mod-108` and `mod-111` treat this.

### Route **sideways**: peer disciplines you commission from

Four peers at L30 and one at L25 matter most.

**`ai-augmented-product-manager` (peer, level 30, AI Workforce).** Route sideways when the question is:

- AI-feature product scope — what the AI feature does, for which customer, at what price, on which roadmap.
- Product-ROI framing — product-level revenue, retention, NPS, unit economics.
- Customer-facing explanation of model behaviour.

You both read DX Core 4 / SPACE / DORA; the PM frames product ROI, you frame engagement ROI (`mod-110`). On engagements where the client has an in-house PM, the PM is the counterpart; you are not the PM for a quarter.

**`applied-ai-engineer` (peer, level 30, AI Engineering).** Route sideways when the question is:

- Application-layer AI engineering build — RAG, agents, serving, inference cost at the application tier.
- Production-grade code for a client prototype.
- Integration with the client's data plane.

You commission this work in build-shaped engagements; you do not re-perform it. On a strategy diagnostic (`project-101`), applied-ai work is out of scope entirely; on a prototype-shaped engagement, the peer does the build and you own the storyline around it.

**`agentic-ai-engineer` (peer, level 30, AI Engineering).** Route sideways for agentic prototype depth — tool-use design, delegation ladders, agent orchestration — when the engagement produces an agentic prototype.

**`ai-eval-engineer` (peer, level 30, AI Engineering).** Route sideways for evaluation-harness construction, judge-model design, benchmarking methodology. On engagements with an evaluation deliverable (policy-advisory engagements that specify an eval posture), you commission the eval design; you do not build the harness.

**`ai-risk-engineer` (peer, level 25, AI Governance).** Route sideways on governance-advisory engagements (e.g., `project-102`) for:

- Engineered risk evaluation — adversarial tests, jailbreak probes, dangerous-capability checks on a client's AI deployment.
- Guardrail depth — input / output filters, tool-authorisation policies at the implementation layer.
- Red-team engagements against a client's AI feature.

You commission with a brief, consume the evidence, and translate findings into client-facing policy and change exhibits. `mod-108` and `project-102` are where you practice this.

### Route **up** on the firm side (people-management, delivery management, practice leadership)

Two destinations on the firm-side AI-Workforce / AI-Engineering ladders.

**`ai-augmented-team-manager` (level 40, AI Workforce).** Route up when the question is:

- People management of a stable team of 5–30 ICs on the firm side — performance, growth, hiring, feedback, formal reviews.
- Team-level operating-system work — review standards, ritual calendar, 1:1 cadence, delegation ladder at the firm.

On the consulting ladder, this is the managing-consultant / principal transition. You are stepping onto that track when your week is dominated by people-management rather than engagement work. `mod-112` details the move.

**`ai-engineering-manager` (level 45, AI Engineering).** Route up when the question is:

- Delivery management of an engineering team — multiple engineers reporting into one manager, cross-team architecture, portfolio planning.
- Engineering-shape second-line manager work.

The natural destination for a consultant moving client-side into an engineering-leadership role after an engagement.

**Firm-partner altitudes (not on the role ladder — firm-side, parallel).** Route up when the question is:

- Partner / principal sponsor sign-off on the engagement storyline.
- Cross-engagement firm-practice policy (billing standards, AI-use policy at the firm, methodology authorship for the practice).
- Client-side C-suite relationship beyond the scope of your engagement sponsor.

These are not AI-Workforce ladder roles; they are firm titles. The deferral is to the partner or principal on the engagement.

### Route **up** on the client side (post-engagement execution and architecture)

Four destinations the engagement hands off *to* at the client at close.

**`ai-enablement-lead` (level 45, AI Workforce).** The in-house owner of multi-year AI enablement and transformation at the client. Route up when:

- A workstream from the engagement requires 12+ months of execution — a pilot graduates to a program, a function-wide rollout, an org-wide upskilling curriculum.
- The deliverable is a change-framing artifact (workforce-impact map, upskilling plan, measurement cadence) that an in-house owner now executes against.
- Cross-functional coordination across the client's HR, CTO, CIO, CAIO, CHRO, CFO offices is required beyond the engagement window.

The engagement is not this role. If the client does not have an enablement lead, `mod-111`'s handoff artifacts include "identify and staff this role" as the first recommendation.

**`ai-engineering-manager` (level 45, AI Engineering).** Route up when client-side engineering-team delivery of an AI product is required — e.g., the engagement delivered a prototype, the client now builds it in-house.

**`senior-ai-governance-architect` (level 50, AI Governance).** Route up when the engagement surfaces questions at control-library-architecture depth — cross-jurisdiction reconciliation (US + EU + UK + Singapore), policy taxonomy design, enterprise-grade control-set architecture across multiple business units.

**`head-of-ai-governance` (level 60) / `chief-ai-officer` (level 70).** Route up when the question is:

- Board reporting on AI posture.
- Regulator engagement.
- Enterprise AI strategy or portfolio P&L.
- Executive-level external positioning.

Engagement-scoped framing is a consultant's role; executive-altitude execution is not.

### Route **out**: client-side functions the engagement does not touch

Five destinations are always out of scope for this role, at the client.

- **Legal counsel.** You do not deliver legal opinion. If a question needs legal opinion — regulatory interpretation, contract language, employment-law application, a DPA redline past the engagement charter's scope — route to the client's counsel (or your firm's counsel in support). You may *draft* policy exhibits that cite regulatory texts (`mod-108`); you may not *opine* on them.
- **Procurement.** SOW execution, contract negotiation beyond engagement charter, vendor onboarding on the client side. You contribute inputs (vendor-selection analysis, risk posture); you do not run the process.
- **HR / employee relations.** Workforce impact on specific people, formal employment actions (role elimination, PIP, severance, union negotiation). You *frame* role redesign (`mod-111`); you do not execute workforce actions.
- **IT identity.** SSO, IAM, tenancy provisioning, access management on the client side.
- **Security operations / DFIR.** SOC-side incident handling, threat-actor attribution, forensic investigation, law-enforcement coordination. You feed AI-specific signal — a prompt-injection incident surfaced in an interview, a shadow-IT concern surfaced in a workflow walk — into the SOC / CISO office; you do not run the chain.

### The ambiguous 10%

Some asks sit on the boundary. A short heuristic:

- **"Should we use this AI tool for this workflow?"** Engagement-scope decision is yours (`mod-108`); multi-tool, multi-function, long-horizon decision routes to `ai-enablement-lead` at the client.
- **"The AI gave us this answer — is it right?"** If the question is engagement-level judgement, yours (`mod-109`); if it's engineered guardrail / adversarial probing on a production AI system, `ai-risk-engineer`.
- **"How do we tell our board about AI?"** Engagement framing (SCQA memo for one board meeting) is yours; ongoing board-reporting cadence routes to `head-of-ai-governance` / CAIO at the client.
- **"We have a bad actor using the AI tool to do X."** HR + SecOps + legal, in some combination, at the client. You surface, you do not front-run.
- **"How do we structure the AI budget for next year?"** Engagement-level sizing and justification (`mod-110`) can be yours; ongoing portfolio management at the client is CAIO / finance partner / enablement lead territory.
- **"Can we use this AI output in a regulated artifact — a public financial statement, an HR notice, a legal document?"** The *drafting* process advice is yours; the *acceptance* decision is the client's legal / audit / HR partner. Do not front-run.

When in doubt, write the ask down with one sentence explaining why it's ambiguous, and route both to the likely neighbour and to your engagement sponsor at the firm. You will be right on the route 90% of the time within three engagements of running the rubric.

### What a clean handoff looks like

A clean handoff has four elements, every time:

1. **Named destination.** A role (on-ladder or off-ladder) and, where possible, a named person.
2. **Named artifact.** The thing you hand over — a memo, a policy exhibit, a model, a dataset, a transcript, a brief.
3. **Named decision.** What the destination is being asked to decide, by when.
4. **Named back-channel.** How the engagement stays informed on the outcome without taking the decision back.

A handoff missing any of the four is a handoff that will land back on your desk in two weeks. `mod-111`'s change-framing artifacts are the depth read on handoff design.

## Example: five Monday-morning asks on a live engagement, routed

Five asks arrive before your first coffee on week two of a six-week AI-governance advisory sprint (shape of `project-102`). Run the rubric.

1. "Our CISO wants to know if the new Claude 4 model changes what can be run in-prem via Bedrock." — **Down then up.** Route the primary-source read (vendor docs, Bedrock announcement) to the engagement analyst or governance-analyst (L15/L20) for a first paraphrase; the posture question — does our policy change — is yours this engagement, with the answer flagged up to `senior-ai-governance-architect` on the client side if the engagement lands "yes."
2. "Can your team redline our Anthropic enterprise DPA before we sign on Thursday?" — **Out.** Legal opinion is client legal's call. You may contribute a reading (`mod-108`) on the clauses that typically matter for an engagement of this shape and forward to counsel.
3. "Our analyst needs help structuring the SQL for the usage audit." — **Down.** `ai-augmented-analyst` (L20) IC craft. You review the output; you do not write the query.
4. "Our board would like to meet your partner next month to discuss the AI roadmap." — **Up, firm-side.** Partner-to-C-suite conversation; route to your principal at the firm. You may staff the meeting as the engagement IC.
5. "A VP asks whether we should red-team the client's new agent before launch." — **Sideways.** `ai-risk-engineer` (L25); frame the commission, carry the output into the engagement deliverable. On a non-governance engagement, flag as a gap and recommend the client's SecOps or an external red-team specialist.

All five routed in under ninety seconds. None are wrong.

## Summary

- Three routing questions: beyond engagement scope → **up**; IC craft or operational legwork → **down**; peer discipline's craft → **sideways**. Else it's yours. **Out** covers client-side functions the engagement does not touch.
- Route **down** to `ai-augmented-analyst` (L20) for IC analyst craft; `ai-assisted-software-engineer` (L20) for IC-level engineering; `ai-governance-analyst` (L15) for operational governance legwork.
- Route **sideways** to `ai-augmented-product-manager` (L30) for product scope; `applied-ai-engineer` / `agentic-ai-engineer` / `ai-eval-engineer` (L30) for application-layer build and eval; `ai-risk-engineer` (L25) for engineered-risk / red-team.
- Route **up on the firm side** to `ai-augmented-team-manager` (L40), `ai-engineering-manager` (L45), and the partner / principal on the engagement.
- Route **up on the client side** to `ai-enablement-lead` (L45) for multi-year execution; `ai-engineering-manager` (L45) client-side for engineering delivery; `senior-ai-governance-architect` (L50), `head-of-ai-governance` (L60), `chief-ai-officer` (L70) for governance architecture / program / executive scope.
- Route **out** to client legal (opinion), client procurement (SOW execution), client HR (workforce actions), client IT identity (SSO / IAM), client SecOps (SOC-side incident).
- A clean handoff has four elements: named destination, named artifact, named decision, named back-channel. A handoff missing any of the four comes back to you.
- Exercise 01 asks you to encode this rubric for your current engagement and test it against ten real asks.
