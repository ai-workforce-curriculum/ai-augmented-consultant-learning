# Chapter 3 — NIST AI RMF (AI 100-1 + 600-1 GenAI Profile) as the Spine of the Policy Exhibit

> *NIST AI RMF is a voluntary framework. That is its strength. It gives you a non-regulatory vocabulary — Govern / Map / Measure / Manage — that composes cleanly with the EU AI Act, ISO/IEC 42001, OWASP LLM Top 10, and the client's existing control catalog. Use it as the spine of the policy exhibit, not as a checklist.*

## Motivation

A client-facing AI-use-policy exhibit — the artifact an in-house AI Transformation Lead would then execute against — needs a spine. Without one it becomes a list of clauses that duplicate each other, miss obvious categories, and age badly. With one it fits on three to six pages, cites authoritative sources for every obligation, and maps cleanly onto the client's existing GRC machinery.

The spine this chapter builds on is the **NIST AI Risk Management Framework** — AI 100-1 for the core framework and AI 600-1 for the Generative AI Profile. It is the spine because it is voluntary, cross-sector, and explicitly designed to compose with other frameworks. A consultant who can walk a client through the four NIST functions is a consultant who can translate the client's EU AI Act, ISO 42001, SOC 2, or sector-specific obligations into one coherent policy exhibit, not six overlapping ones.

## Core concepts

### The two NIST documents

- **AI RMF 1.0 (NIST AI 100-1)** — released January 2023. The core framework. Voluntary, sector-agnostic, outcome-oriented. Not a compliance regime; a shared vocabulary.
- **Generative AI Profile (NIST AI 600-1)** — released July 2024. A companion profile to AI 100-1 that enumerates risks unique or amplified by generative AI and maps them to the four AI 100-1 functions.
- **AI RMF Playbook** — a companion resource with suggested actions by function and category. Useful as a drafting prompt; not normative.

All three are on NIST's AIRC site; direct links are in [`resources.md`](resources.md). A level-30 consultant does not need to have memorised the subcategory numbers. The consultant needs to know the four functions, the twelve risks the GenAI Profile names, and the mapping discipline.

### The four functions — Govern, Map, Measure, Manage

AI RMF 1.0 organises AI risk management into four functions. Read them as the four columns of a policy exhibit, not as a sequential process. The GenAI Profile and the Playbook decompose each function into categories and subcategories; the shape below is sufficient for a L30 policy exhibit.

| Function | What it covers | Policy-exhibit translation |
|---|---|---|
| **Govern** | Organisational structures, policies, accountabilities, culture, legal/regulatory obligations, risk tolerance, documentation and record-keeping. | Who owns AI use at the client, which committees approve what, which policies apply, what the client's risk tolerance statement is, how AI-use decisions are documented. |
| **Map** | Context. Which AI systems are in use or being considered, what they do, who uses them, what data they see, what the intended and foreseeable uses are, what the harms could be. | The AI inventory (Chapter 7 is the engagement-scope version; the client's enterprise inventory is the counterpart). Use-case classification. Stakeholder mapping. |
| **Measure** | Testing, evaluation, verification, and validation (TEVV). Metrics, benchmarks, red-team, bias assessment, explainability, robustness, uncertainty quantification. | What testing is required before deployment, what ongoing monitoring applies, what evaluation criteria are specific to generative AI (hallucination rate, prompt-injection resistance, etc.). *Depth defers to `ai-risk-engineer` and `ai-eval-engineer`.* |
| **Manage** | Operational response: risk treatment, prioritisation, incident response, communication, continuous improvement. | Incident categories, response procedures, who is on the call tree, how the client documents and communicates incidents to users and (where required) regulators. |

### The twelve GenAI-specific risks (AI 600-1)

AI 600-1 enumerates twelve risk categories unique or amplified by generative AI. The consultant should be able to name them and give a one-sentence client-facing translation for each. The list in AI 600-1 § 2:

1. **CBRN Information or Capabilities** — lowered barriers to chemical, biological, radiological, or nuclear weapon design or use.
2. **Confabulation** — fabricated or misleading output that appears plausible ("hallucination").
3. **Dangerous, Violent, or Hateful Content** — generation of or incitement to violence, hate, or self-harm.
4. **Data Privacy** — exposure of training-data personal information, prompt-time personal information leakage, memorisation.
5. **Environmental Impacts** — energy and water footprint of training and inference at scale.
6. **Harmful Bias or Homogenisation** — representational and allocational harms; convergence on narrow outputs.
7. **Human-AI Configuration** — automation bias, inappropriate reliance, misuse, over- and under-reliance.
8. **Information Integrity** — mis- and disinformation, synthetic media, attribution problems.
9. **Information Security** — prompt injection, jailbreaking, insecure plug-in / tool-use, adversarial inputs; overlap with OWASP LLM Top 10 (Chapter 5).
10. **Intellectual Property** — training-data IP risk, output IP risk, infringement liability.
11. **Obscene, Degrading, and/or Abusive Content** — including non-consensual intimate imagery and CSAM risk.
12. **Value Chain and Component Integration** — opacity and risk inheritance from third-party models, APIs, and data suppliers.

Not every risk is in-scope on every engagement. A B2B strategy diagnostic does not need the CBRN category; a public-health engagement might. The translation discipline is *name the risk, state whether it is in scope, and if yes, name the control.* Risks that are out of scope get one sentence. Risks that are in scope get one paragraph.

### ISO/IEC 42001:2023 and how it composes

ISO/IEC 42001:2023 is the first management-system standard for AI. Its structure (clauses 4–10, following the ISO annex-SL pattern shared with ISO 27001 / 9001 / 22301) is procedural: context, leadership, planning, support, operation, performance evaluation, improvement. The content is AI-specific: AI system impact assessment, AI system life-cycle controls, data management for AI, AI-specific competence.

For the consultant: NIST AI RMF is the vocabulary; ISO 42001 is the shape the client's compliance function will want (because they already run an ISO-27001-shaped ISMS and the annex-SL structure is familiar). A good policy exhibit maps the ISO 42001 clauses to the NIST functions so the client's quality / security / privacy functions can inherit the exhibit without re-mapping it.

An illustrative mapping — treat as orientation, not authoritative:

- ISO 42001 clauses 4–5 (context, leadership) ↔ NIST **Govern**.
- ISO 42001 clause 6 (planning, including AI system impact assessment) ↔ NIST **Map** (plus Govern for policy linkage).
- ISO 42001 clause 7–8 (support, operation) ↔ NIST **Map** and **Manage**.
- ISO 42001 clause 9 (performance evaluation) ↔ NIST **Measure**.
- ISO 42001 clause 10 (improvement) ↔ NIST **Manage**.

Depth on this mapping is the senior-ai-governance-architect scope (`senior-ai-governance-architect`, level 50). The consultant gestures at the mapping so the client's team can run with it; the consultant does not author the ISO 42001 implementation.

### Translating NIST into a policy exhibit — the five questions

For each of the four functions, a L30 policy exhibit answers five questions. Keep the exhibit short; the engagement-scope exhibit is three to six pages, not thirty.

1. **Who owns it at the client?** A named role or committee — AI Council, CAIO office, Privacy Office, Information Security, specific BU leader. Named individuals are a nice-to-have; named roles are required.
2. **What is the policy statement?** One or two sentences in client voice. E.g., for Govern: "The AI Council reviews all tool additions to the approved-AI inventory monthly; use outside the inventory requires a time-boxed exception approved by the Council."
3. **Which standards does it inherit?** NIST AI RMF function, AI 600-1 risk categories, EU AI Act articles (Chapter 4), OWASP LLM categories (Chapter 5), ISO 42001 clauses, Microsoft RAI or Google AI Principles items (Chapter 5). The exhibit cites; it does not re-explain.
4. **What is the evidence?** What the client expects to see at audit — a policy document, a tool inventory, an impact assessment template, a review-cadence meeting record, an incident log, a training record.
5. **What is out of scope?** The client's AI Governance Architect (`senior-ai-governance-architect`) will build out the next layer; the engagement scope is the exhibit. Deep eval design, red-team methodology, guardrail implementation are explicitly out of scope and routed.

### The three deployment postures the policy exhibit must cover

A policy exhibit that covers only "our employees paste into ChatGPT" is incomplete. Most client environments have three deployment postures running at once:

- **Tool use** — employees using AI-assistant products (consumer chat UIs, enterprise copilots, office-suite copilots). Governance questions are consent, data classification, acceptable use, licensed-tool inventory.
- **Embedded AI in client-facing products** — AI features in the client's own product offering (recommendations, summarisation, generation). Governance questions are user disclosure, data minimisation, evaluation, incident response.
- **Internal AI systems** — RAG stacks, agents, and automations the client builds internally for operations. Governance questions are development process, pre-deployment TEVV, change management, monitoring.

The policy exhibit addresses all three, labelled explicitly, so the client's AI Transformation Lead knows which clauses apply to which posture.

## Example: the Govern column of a three-page policy exhibit

The engagement is a six-week AI-governance advisory sprint for a mid-market financial-services client. The deliverable is a three-page AI-use-policy exhibit the client's AI Transformation Lead will execute against. The consultant drafts the Govern column first because it anchors everything else.

Three paragraphs on one page, each tagged to a NIST AI RMF 1.0 category and an ISO 42001 clause.

> **Ownership and accountability.** *Govern 1.1 / ISO 42001 clause 5.* The AI Council — standing attendees: Chief Risk Officer (chair), Chief Technology Officer, Chief Data Officer, Head of Privacy, Head of Information Security, BU heads of Retail, Commercial, and Wealth — approves additions to the approved-AI inventory, approves time-boxed exceptions, and reviews quarterly posture. The Council delegates operational enforcement to the AI Transformation Lead; the Transformation Lead reports monthly to the CRO. Decisions and exceptions are logged in the client's GRC system; the Council quarterly review is a formal standing meeting on the CRO's calendar.
>
> **Policy and standards.** *Govern 1.2 / ISO 42001 clause 6.1.* This policy exhibit is the enterprise-level AI-use policy. It inherits the client's existing information-classification policy, acceptable-use policy, and privacy policy; where the AI-use policy adds requirements, the additions apply. The client follows the NIST AI RMF 1.0 as the AI-risk vocabulary and the ISO/IEC 42001 clause structure as the management-system shape. Deep control-library architecture against EU AI Act, OWASP LLM Top 10, and the firm's sector-specific obligations is scoped as a 12-month program, managed by the AI Transformation Lead with support from the client's existing InfoSec architecture team (and, for engineered-risk depth, a sideways engagement with an AI Risk Engineer or a specialist-advisor engagement).
>
> **Risk tolerance.** *Govern 1.3 / ISO 42001 clause 4.* The client's AI risk tolerance is stated as: no deployment of generative-AI outputs in customer-facing final decisions (loan approval, claim denial, hiring) without a documented human-in-the-loop checkpoint meeting EU AI Act Article 14 criteria. Internal-use generative AI is allowed on the approved-AI inventory with data-class-appropriate tooling (see tool-selection matrix, [exhibit X]). The risk-appetite statement is reviewed annually by the Council and following any material incident on the AI Incident Database tracker.

This is one third of one page. The Map, Measure, and Manage columns run the same shape — three to five paragraphs each, each tagged to NIST and ISO 42001, each stating owner / policy / standards-inherited / evidence / out-of-scope. The complete exhibit is three to six pages. The AI Transformation Lead inherits it; `mod-111` carries the hand-off conversation.

## Summary

- NIST AI RMF 1.0 (AI 100-1) + GenAI Profile (AI 600-1) is the spine of the engagement-scope AI-use-policy exhibit. Govern / Map / Measure / Manage are the four columns.
- AI 600-1 names twelve GenAI-specific risk categories. The consultant can name all twelve, scopes which are in play on the engagement, and skips the rest in one line.
- ISO/IEC 42001:2023 is the management-system standard that composes with NIST; clients with an ISO-27001 ISMS already run the annex-SL structure and will want the exhibit mapped to it. Depth routes to `senior-ai-governance-architect` (L50).
- A policy exhibit answers five questions per function — owner, policy, standards inherited, evidence, out-of-scope — in three to six pages, not thirty.
- The exhibit covers three deployment postures (tool use, embedded AI in products, internal AI systems) labelled explicitly.
- Next step — Chapter 4 adds the EU AI Act articles the exhibit cites by number; Chapter 5 adds OWASP LLM Top 10, Microsoft RAI, and Google AI Principles.
