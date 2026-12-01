# Chapter 5 — OWASP LLM Top 10, Microsoft Responsible AI Standard, and Google AI Principles

> *NIST gives you the spine. The EU AI Act gives you the regulation. OWASP LLM Top 10 gives you the engineering-risk categories you cite in the Measure and Manage columns. Microsoft RAI Standard and Google AI Principles give you the industry self-regulatory vocabulary clients already read.*

## Motivation

The policy exhibit's spine is NIST AI RMF (Chapter 3). The regulatory anchors are the EU AI Act articles (Chapter 4). This chapter adds the three sources a level-30 consultant uses to round out the exhibit:

- **OWASP Top 10 for LLM Applications** — the working engineering-risk taxonomy for LLM-shaped deployments. It is where the exhibit gets concrete about prompt injection, insecure output handling, data poisoning, and supply-chain risk. The consultant does not implement these controls; the consultant cites them so the client's engineering and risk functions know which categories they are being asked to cover.
- **Microsoft Responsible AI Standard** — the clearest widely-published enterprise RAI programme document. Many clients already use Microsoft (Azure, M365, Copilot) and already have internal programmes shaped by it; citing it lets the exhibit inherit vocabulary the client already uses.
- **Google AI Principles** — Google's publicly stated principles on AI development and deployment. Shorter than the Microsoft document; useful as a cross-reference when a client's AI Council has already adopted a principles statement and wants the exhibit linked back to it.

Neither Microsoft RAI nor Google AI Principles is a regulatory framework. Neither is NIST-equivalent. Both are industry-self-regulatory documents useful as references *because* clients cite them in their own internal policies.

## Core concepts

### OWASP Top 10 for Large Language Model Applications

The OWASP project publishes an evolving Top 10 list for LLM applications; the 2025 version (and its predecessors) organises the risks that application-layer teams building with LLMs most consistently encounter. The categories (names stable across recent versions; specific IDs and wording shift year to year — verify against the project's current page before citing in a client deliverable):

| OWASP LLM | Category (2025 edition) | One-sentence client-translation |
|---|---|---|
| **LLM01** | Prompt Injection | Untrusted input causing the model to perform unintended actions, including direct and indirect injection paths (through retrieved documents, tool outputs, and multi-agent loops). |
| **LLM02** | Sensitive Information Disclosure | Model output leaking training-data PII, injected context secrets, system-prompt contents, or confidential organisational information. |
| **LLM03** | Supply Chain | Vulnerabilities in the ingredients of an LLM application — base models, datasets, embeddings, plug-ins, agent frameworks, and vendor pipelines. |
| **LLM04** | Data and Model Poisoning | Malicious or low-quality data injected into training, fine-tuning, retrieval corpora, or feedback loops. |
| **LLM05** | Improper Output Handling | Downstream consumption of model output without sanitisation, enabling XSS, SQL injection, SSRF, or arbitrary code execution. |
| **LLM06** | Excessive Agency | Agents granted tools, permissions, or autonomy beyond what the use case requires, enabling unintended external actions. |
| **LLM07** | System Prompt Leakage | Exposure of system prompts and their secrets through model output or side channels. |
| **LLM08** | Vector and Embedding Weaknesses | Risks specific to retrieval-augmented generation — embedding inversion, retrieval poisoning, cross-tenant leakage in shared vector stores. |
| **LLM09** | Misinformation | Confabulation and plausibility-biased output presented as fact without calibration. |
| **LLM10** | Unbounded Consumption | Denial-of-service and cost-exhaustion attacks against inference endpoints (prompt amplification, context-window flooding, tool-call storms). |

<!-- needs-research: the OWASP LLM Top 10 category list is updated roughly annually; confirm the current edition and category IDs from the project's canonical page before using these names in a client-facing deliverable. -->

The consultant's job on OWASP LLM at engagement scope is **naming** the categories in the Measure and Manage columns of the policy exhibit — stating which are in scope for the client's deployment postures, and routing the controls to the client's engineering and InfoSec teams (and, when depth is needed, to `ai-risk-engineer` peer, L25, and `ai-eval-engineer` peer, L30).

Where OWASP LLM lands in the exhibit:

- **Measure column** — "Pre-deployment TEVV covers LLM01 (prompt injection), LLM05 (output handling), LLM09 (misinformation), and LLM10 (resource exhaustion) per the client's engineering runbook." The *content* of the test battery is `ai-eval-engineer` / `ai-risk-engineer` depth.
- **Manage column** — "Incident categories align to OWASP LLM01–10 for classification and response-playbook lookup."

### Microsoft Responsible AI Standard

Microsoft's Responsible AI Standard (public v2, June 2022) is a company-internal programme document Microsoft has published. It is organised around six principles — fairness, reliability and safety, privacy and security, inclusiveness, transparency, and accountability — each decomposed into goals, requirements, and practices across the AI development lifecycle.

Why a consultant cites Microsoft RAI in the exhibit:

- **Microsoft-heavy clients** — a client that already runs on Azure, Microsoft 365, and Copilot has often adopted Microsoft RAI vocabulary internally. Citing the Standard anchors the exhibit in vocabulary the client's internal teams already use.
- **Deployer-side documentation inheritance** — when a client uses Microsoft products (Copilot for M365, Azure OpenAI Service), Microsoft's own transparency documentation already exists (model cards, transparency notes). The exhibit cites them rather than re-authoring.
- **Impact assessment** — Microsoft's publicly available *Responsible AI Impact Assessment Template* composes with the EU AI Act's data-governance and risk-management articles. A client building a high-risk system can use the template as a starting point for its Article 10 data-governance documentation.

What the consultant does not do with Microsoft RAI:

- Treat it as a regulatory baseline. It is a company-internal programme publicly shared; it has no legal force.
- Replicate the Microsoft lifecycle implementation inside the client's exhibit. The exhibit cites Microsoft RAI's principles where helpful and inherits the client's own lifecycle; it does not re-import a vendor's internal programme in full.

### Google AI Principles

Google's AI Principles (published originally in 2018 and updated subsequently) are a short, principles-level statement. Where Microsoft RAI is a programme, Google AI Principles are a principles-and-prohibitions statement — a list of what Google will build and what it will not. The structure (subject to Google's published updates):

- Stated principles for AI development (socially beneficial, avoiding unfair bias, built and tested for safety, accountable to people, incorporating privacy-design principles, upholding high standards of scientific excellence, made available for uses accordant with these principles).
- Application prohibitions (categories Google has stated it will not pursue).

Why a consultant cites Google AI Principles:

- **Cross-reference** — many clients lift one or two statements from Google AI Principles when drafting their own AI principles; citing the source avoids re-authorship.
- **Consistency check** — if the client's internal statement contradicts both NIST AI RMF's Govern function *and* publicly stated principles from the industry's largest players, that is worth flagging in the exhibit's review.

Google AI Principles is **not** the spine of the policy exhibit. It is a reference document; NIST is the spine. <!-- needs-research: Google's AI Principles have been updated multiple times since 2018; confirm the current version and whether any stated prohibitions have been modified before citing in a client deliverable. -->

### How the three compose into the exhibit's columns

With NIST (Chapter 3) + EU AI Act articles (Chapter 4) + the three sources in this chapter, the policy exhibit's columns have a full vocabulary:

- **Govern column** — NIST Govern categories + ISO 42001 clauses 4–5 + Microsoft RAI's "accountability" principle + the client's own risk-tolerance statement.
- **Map column** — NIST Map categories + ISO 42001 clause 6 impact assessment + Microsoft RAI's Impact Assessment Template (optional) + the client's AI inventory.
- **Measure column** — NIST Measure + EU AI Act Articles 10, 15 + OWASP LLM Top 10 categories for engineering-risk testing + ISO 42001 clause 9 + the client's own TEVV runbook.
- **Manage column** — NIST Manage + EU AI Act Articles 14, 50, 72, 73 + OWASP LLM response-playbook alignment + ISO 42001 clause 10.

Each citation anchors a one-paragraph clause. The clause is written in client voice; the citation is in brackets. The exhibit stays three to six pages.

### The source hierarchy the exhibit observes

A policy exhibit that treats every source equally is confused. Observe a hierarchy:

1. **Regulation** (EU AI Act, GDPR, sector regulation) — mandatory; obligations flow from law. The consultant cites; counsel opines.
2. **Framework standards** (NIST AI RMF, ISO/IEC 42001) — voluntary but authoritative; provide shape and vocabulary.
3. **Engineering-risk catalogues** (OWASP LLM Top 10) — operational; populate specific columns.
4. **Industry self-regulatory documents** (Microsoft RAI, Google AI Principles) — references; cited where they anchor vocabulary the client already uses.
5. **Vendor documentation** (Anthropic RSP, OpenAI PF, DeepMind FSF — covered in Chapter 6) — provider-side; cited to explain to the client why a particular vendor-tier posture exists.

The exhibit's structure reflects this hierarchy. Mandatory obligations lead; framework language organises; engineering catalogues populate the operational columns; industry references appear in brackets where they anchor vocabulary.

### What clients commonly over- or under-weight

- **Over-weighted — "Microsoft RAI alignment."** On the strength of being named in the client's existing Microsoft contracts, Microsoft RAI sometimes gets treated as the primary standard. It is not. The regulations are primary; the frameworks are secondary; Microsoft RAI is a reference.
- **Over-weighted — "Google AI Principles compliance."** Similar inversion. Google AI Principles are principles, not a compliance regime.
- **Under-weighted — OWASP LLM Top 10.** Because it is an engineering-oriented community document, clients outside of engineering sometimes miss it. For any deployment posture that includes embedded AI in client products or internal AI systems (Chapter 3), OWASP LLM categories need to be named in the exhibit.
- **Under-weighted — ISO/IEC 42001.** Because it is a procedural management-system standard, clients unfamiliar with annex-SL frameworks under-appreciate it. For clients that already run ISO 27001, ISO 42001 is the natural next step and the exhibit should point there.

## Example: the Measure column of the policy exhibit with OWASP LLM cited

Returning to the mid-market financial-services client from Chapter 3. The Measure column of the exhibit, in abbreviated form:

> **Pre-deployment testing — generative AI systems (NIST Measure 2 / EU AI Act Art. 15 / OWASP LLM Top 10 / ISO 42001 clause 9).** Every generative-AI deployment on the approved-AI inventory is subject to pre-deployment TEVV proportionate to its risk tier. For customer-facing deployments: evaluation against OWASP LLM01 (prompt injection), LLM02 (sensitive information disclosure), LLM05 (improper output handling), LLM07 (system-prompt leakage), LLM09 (misinformation), and LLM10 (unbounded consumption) per the Engineering AI-Readiness Runbook [exhibit Y]. For internal deployments: TEVV depth is scaled to data class (see tool-selection matrix, [exhibit X]) and to decision criticality. Depth on evaluation harness design, judge-model selection, and red-team methodology routes to the AI Engineering team working with a specialist advisor (`ai-eval-engineer` / `ai-risk-engineer` scope); the AI Council reviews outputs quarterly.
>
> *Evidence:* Per-system TEVV report attached to the approved-AI inventory entry; red-team findings and remediations tracked in the GRC system; quarterly posture report to the AI Council.

Two paragraphs; one is the policy clause, one is the evidence line. The exhibit cites NIST, EU AI Act, OWASP, and ISO; it does not re-explain any of them. It routes depth sideways and upward and names the artifacts the client already has.

## Summary

- The policy exhibit uses NIST as its spine (Ch. 3), EU AI Act articles as its mandatory anchors (Ch. 4), OWASP LLM Top 10 as the engineering-risk vocabulary in the Measure and Manage columns, and Microsoft RAI / Google AI Principles as reference documents that anchor vocabulary the client already uses.
- OWASP LLM01–10 populate specific Measure and Manage clauses; implementation routes to `ai-risk-engineer` (L25) and `ai-eval-engineer` (L30).
- Microsoft RAI is an industry self-regulatory programme; its Impact Assessment Template composes with EU AI Act Article 10 for data-governance documentation.
- Google AI Principles is a short principles statement; used as cross-reference, not spine.
- The exhibit observes a source hierarchy: regulation → framework standards → engineering-risk catalogues → industry references → vendor documentation.
- Next step — Chapter 6 adds the provider-side deployment-tier framings (Anthropic RSP, OpenAI PF, DeepMind FSF) the consultant uses to explain vendor-tier choices to the client.
