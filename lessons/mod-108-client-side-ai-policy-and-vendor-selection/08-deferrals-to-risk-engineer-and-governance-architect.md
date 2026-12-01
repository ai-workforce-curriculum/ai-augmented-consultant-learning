# Chapter 8 — Deferring to `ai-risk-engineer` and `senior-ai-governance-architect`

> *Everything in Chapters 1–7 is a level-30 advisor's scope. The next floor down is engineered risk; the next floor up is governance architecture. Knowing where you stop is as important as knowing what you do.*

## Motivation

Level-30 work is dangerous when it over-reaches. The failure mode is specific: a consultant who has read a DPA, translated a framework, and drafted a policy exhibit begins to feel like a de-facto AI risk engineer or a de-facto governance architect, and starts producing deliverables that belong to those roles — a red-team methodology, a controls library, a conformity-assessment submission. The consequence is predictable: deliverables that are not quite right at the depth the receiving function actually needs, time spent building things the client could have inherited from a specialist, and a sign-off problem when the client's internal audit or regulator asks "who wrote this?"

The level-30 consultant's job on this surface is to produce the policy exhibit, the DPA pack, the tool-selection matrix, and the engagement AI inventory — and to route everything below that to `ai-risk-engineer` (peer, level 25, AI Governance) and `senior-ai-governance-architect` (above, level 50, AI Governance), and to counsel, procurement, and SecOps on the client side. This chapter is the explicit rubric.

## Core concepts

### `ai-risk-engineer` (peer, level 25, AI Governance)

The AI Risk Engineer sits on the AI Governance IC ladder and owns the engineered-risk surface: red-team methodology and operation, guardrail selection and implementation, evaluation-harness design for safety-relevant properties (prompt-injection resistance, jailbreak resistance, output filter calibration, tool-use safety), incident forensics, and the engineering side of AI-system assurance work. They work in code; they read model outputs at scale; they own the depth of the OWASP LLM Top 10 (Chapter 5) and the Measure column of the NIST AI RMF (Chapter 3) in a way the consultant does not.

Position relative to the level-30 consultant: **peer, five levels below on the governance ladder but at IC-depth** — this is a sideways deferral, not a downward one. Treat like `applied-ai-engineer` or `ai-eval-engineer` (peer level-30 AI Engineering ICs): you commission depth; you review; you do not re-perform.

What to route to `ai-risk-engineer` on a L30 engagement:

- **Red-team design and execution** against a specific deployment. Scope, tooling (open-source and vendor), methodology, reporting.
- **Guardrail selection and calibration.** Pre-prompt and post-generation filters, classifier thresholds, rate limits, tool-use sandboxing. The consultant may name *that* a guardrail is needed; the specific set and tuning are engineered work.
- **Evaluation-harness for safety-relevant properties.** Prompt-injection, jailbreak, PII-leakage, tool-abuse, confabulation-rate calibration. Depth routes here; summary numbers for the policy exhibit come back.
- **OWASP LLM01–10 implementation.** The policy exhibit cites OWASP LLM categories (Chapter 5); which specific controls, mitigations, and pre-production tests cover them is engineered work.
- **Incident forensics for AI-specific incidents.** The consultant can run the engagement-team-level postmortem (see `mod-109`); forensic depth routes here.

What the consultant does keep:

- Naming which OWASP LLM categories are in scope for the engagement's deployments.
- Writing the policy-exhibit clauses that commit to coverage.
- Scoping the follow-on engagement in which `ai-risk-engineer` depth would be commissioned.

### `senior-ai-governance-architect` (above, level 50, AI Governance)

The Senior AI Governance Architect sits twenty levels above the consultant on the AI Governance ladder and owns the control-library architecture — the organising structure under which the client's compliance function runs AI governance at scale. Control libraries mapped to EU AI Act articles, NIST AI RMF subcategories, ISO 42001 clauses, and sector-specific regulation; conformity-assessment artefacts; GRC-system data models; the multi-system risk register; the organisation-wide AI incident taxonomy.

Position relative to the level-30 consultant: **above, on the AI Governance side**. This is an upward deferral analogous to `ai-enablement-lead` on the AI Workforce side. The consultant's engagement-scoped policy exhibit is the *input* to the governance architect's work, not a substitute for it.

What to route to `senior-ai-governance-architect`:

- **Control-library architecture.** The multi-year work of standing up a traceable control library mapped across frameworks. The policy exhibit the consultant writes is three to six pages; the control library is three to six hundred.
- **GRC-system data model for AI.** The client's GRC (Archer, ServiceNow IRM, OneTrust, LogicGate, etc.) needs an AI-specific data model — systems, risks, controls, assessments, incidents. Architecting it is this role's work.
- **Multi-system AI risk register.** An organisation-wide view across all deployed and planned AI systems. The engagement-scope AI inventory from Chapter 7 feeds in; the enterprise register is architectural.
- **Conformity-assessment artefact architecture.** For high-risk EU AI Act systems (Article 43), the structure of the conformity-assessment submission is architectural.
- **Standards-watching and framework-evolution integration.** When NIST publishes a profile update, when a new harmonised standard is published under the AI Act, when ISO 42001 revises — this role integrates. The consultant flags; the architect integrates.

What the consultant does keep:

- Writing the engagement-scope policy exhibit that a governance architect would then expand.
- Walking the client through the sources (NIST, EU AI Act articles, OWASP LLM, ISO 42001) so they know what the architect will inherit.
- Framing the scope and value of the follow-on governance-architecture engagement, often with the governance architect as a specialist named in that follow-on.

### Client-side out-of-scope routes

The handoff is not only to sibling roles in other tracks. On the client side, several functions are out-of-scope for the consultant and need explicit routing:

- **Legal counsel** — in-house legal + outside counsel. Every interpretation of regulation, every DPA negotiation, every indemnification / liability question routes here. The consultant proposes redlines; counsel opines.
- **Procurement** — vendor master-agreement execution, pricing, renewal, billing mechanics. The consultant identifies vendor-tier choice; procurement closes.
- **IT identity (SSO / IAM)** — provisioning, de-provisioning, SSO tenancy, SCIM. The inventory's "stack" field references the IAM tenant; identity itself routes here.
- **Security operations / DFIR** — incident triage, forensic investigation, SOC-side detection. The inventory names what is logged; who consumes the logs is a SecOps function.
- **Privacy office / DPO** — data-subject rights, DPIA execution, GDPR Article 35 compliance. The policy exhibit flags DPIA requirements; the privacy office runs them.
- **Internal audit** — audit of the client's AI programme. The inventory is an audit *input*; the audit itself is an independent function.

For each, the inventory and the policy exhibit should name the counterpart at the client when known.

### The "if you find yourself…" rubric

Three one-sentence rules for level-30 self-correction on policy-and-vendor work:

1. **If you find yourself writing code to test a model's safety behaviour, stop.** That is `ai-risk-engineer` work. Commission it.
2. **If you find yourself writing clauses that cover more than the engagement's actual AI use, stop.** You are leaking into `senior-ai-governance-architect` scope. Hand it off.
3. **If you find yourself opining on what a specific DPA clause means under a specific jurisdiction's law, stop.** You are in counsel's lane. Flag the clause; route the interpretation.

Each of these is a "you have gone too far" signal. Each is cheap to notice; each is expensive to let run.

### Honest handoff scripts

Three one-paragraph scripts for the most common escalations, in client-facing voice:

> **To an AI Risk Engineer peer (or specialist advisor) for red-team depth.** "The policy exhibit commits to pre-deployment testing against OWASP LLM01–10 for the three customer-facing systems named in the inventory. Designing and running that evaluation is engineered-risk work, not advisor work; our recommended next step is a focused engagement with your internal AI risk engineering team or, if that is not available, a specialist advisor. We have structured the policy exhibit so the output of their work lands in the Measure column of the exhibit, trackable by exhibit ID."
>
> **To a Senior AI Governance Architect for multi-year control-library build.** "The policy exhibit we have delivered is the engagement-scope artifact. For your AI Transformation Lead to execute it as an auditable enterprise programme — mapped to EU AI Act articles, ISO 42001 clauses, and your existing ISO 27001 control library — you will want a 12- to 18-month governance architecture engagement led by a senior AI governance architect. We can scope that, or recommend specialist advisors."
>
> **To the client's legal counsel.** "The DPA pack for each vendor (exhibits [X–Y]) carries the redline list we are proposing; the policy exhibit cites regulation by article. Interpretation of each cited regulation against your corporate footprint and sector obligations is counsel's call; our role is to flag, not opine. Please have your AI-practice counsel review and return any changes to the exhibit's regulation citations."

Each uses "advisor / flag / route" language explicitly. Each names the receiving role. Each is honest about what the consultant is not.

### When the client has none of the receiving roles

A common situation: mid-market or growth-stage clients may have no AI Risk Engineer, no AI Governance Architect, no AI Transformation Lead, and a small (or outsourced) legal function. In that case:

- Flag the absences in the inventory's "known limits" field and the exhibit's "out of scope" lines.
- Route to the roles the client *does* have — CTO office absorbing risk-engineering scope, CISO absorbing governance-architecture scope, General Counsel or external counsel absorbing both.
- In `mod-111`'s change-management framing, surface the role-gap as an organisational finding. The client's board or operating committee owns the decision to hire.

Do **not** silently extend the engagement scope to fill the gaps. That is level-50 work being done by a level-30 consultant on a six-week engagement budget; the quality will not be there and the handover will not stick.

## Example: a two-paragraph "deferral section" in the final deliverable

Appended to the policy exhibit and the AI inventory, one page of the final deliverable states explicit deferrals:

> **What this engagement did and did not deliver.** This engagement delivered an engagement-scope AI inventory, a tool-selection matrix, a DPA-pack redline list per in-scope vendor, and a three-page AI-use-policy exhibit mapped to NIST AI RMF, the applicable EU AI Act articles, OWASP LLM Top 10, and ISO 42001. These are the advisor-level artefacts a client's incoming AI Transformation Lead or AI Governance Architect executes against.
>
> **What we recommend as the next step.** First, commission an AI-engineered-risk engagement (specialist AI risk engineer or in-house equivalent) to execute pre-deployment TEVV against the systems named in the inventory — OWASP LLM01–10, confabulation-rate calibration, prompt-injection and jailbreak testing. Second, scope a 12- to 18-month governance-architecture engagement with a senior AI governance architect to extend this exhibit into a mapped control library against ISO 42001, EU AI Act, and your sector obligations, and to integrate the resulting controls into your existing GRC system. Third, align the client's privacy office and in-house / external counsel to the DPA redline dispositions attached in exhibit [Y]. These three work-streams are explicitly out of scope of this engagement.

One page. Signed by the engagement principal and the client sponsor. It is the honest frame around the rest of the deliverable; without it, the deliverable reads as more complete than it is.

## Summary

- Level-30 policy-and-vendor advisor work has two neighbours on the AI Governance ladder — `ai-risk-engineer` (peer, L25) for engineered-risk depth, and `senior-ai-governance-architect` (above, L50) for control-library architecture.
- Route to `ai-risk-engineer` for red-team design/execution, guardrail selection, safety-evaluation harness depth, OWASP LLM implementation, AI-specific incident forensics.
- Route to `senior-ai-governance-architect` for control-library architecture, GRC-system data models, multi-system risk registers, conformity-assessment artefact architecture, standards-evolution integration.
- Route client-side to legal, procurement, IT identity, SecOps/DFIR, privacy office / DPO, and internal audit.
- "If you find yourself writing safety-test code / enterprise control libraries / legal opinions, stop."
- When the client lacks a receiving role, flag the gap in the exhibit and route to the role the client *does* have; do not silently extend scope.
- The engagement's final deliverable should include an explicit one-page "what we did and did not deliver" deferral section.
- The policy exhibit and AI inventory you ship with the deliverable are the two artifacts the client's incoming Transformation Lead inherits — they are the hand-off and the start of the multi-year execution `mod-111` carries.
