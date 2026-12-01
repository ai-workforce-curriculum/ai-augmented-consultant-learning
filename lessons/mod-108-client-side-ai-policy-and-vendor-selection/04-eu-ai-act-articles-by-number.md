# Chapter 4 — EU AI Act: The Articles a Consultant Cites by Number

> *The EU AI Act is a regulation, not a framework. It applies by operation of law to systems placed on the Union market or whose output is used in the Union. A level-30 consultant cites the specific articles — not "the Act" — and routes every interpretation question to counsel.*

## Motivation

Clients operating in or into the EU single market — and in practice most multinationals with EU subsidiaries, EU employees, EU customers, or EU-origin personal data — are bound by Regulation (EU) 2024/1689, the Artificial Intelligence Act. The regulation entered into force 1 August 2024 with staged applicability through 2026 and beyond.

A client-facing policy exhibit that mentions "we comply with the EU AI Act" is not a policy exhibit. An exhibit that references **specific articles** by number — "see Articles 4, 9, 10, 14, 15, 50, 72, 73" — against **specific obligations** is. This chapter is the article-by-article short reader the consultant uses to translate the Act into exhibit clauses the client's AI Transformation Lead can execute against, and the explicit limit: the consultant cites, counsel opines, the client complies.

## Core concepts

### Structural anchors to carry alongside the articles

- **Risk categorisation.** The Act's substance is organised around four risk tiers: *unacceptable* (prohibited practices under Article 5), *high-risk* (listed in Annex III and governed by Chapters III and IV), *limited risk* (transparency obligations under Article 50), and *minimal risk* (no obligations). The consultant's job on classification is to flag; the determination is the client's compliance officer's.
- **Actors.** Providers, deployers, importers, distributors, product manufacturers, authorised representatives. The consultant usually advises a *deployer* (a client putting a system into service) or a *provider* (a client developing or placing a system on the market). Obligations differ.
- **General-purpose AI (GPAI).** Chapter V (Articles 51–56) covers providers of general-purpose AI models with specific additional obligations for models with systemic risk. This applies to frontier-model providers; clients typically engage with GPAI indirectly through products.
- **Applicability timeline.** Prohibitions (Article 5) apply from 2 February 2025; GPAI obligations (Chapter V) from 2 August 2025; the main high-risk regime and most other provisions from 2 August 2026 and 2027. Dates shift with Commission acts and member-state transposition; a consultant cites "per Article 113" rather than paraphrasing dates. <!-- needs-research: refresh exact applicability dates against the Commission's latest guidance before citing in a client deliverable; dates were staggered in the published regulation and have been subject to interpretive guidance. -->
- **Penalties.** Articles 99–101 set administrative-fine ceilings (up to €35M or 7% of worldwide annual turnover for prohibited-practice violations; up to €15M or 3% for non-compliance with other obligations; up to €7.5M or 1% for supplying incorrect information). The number belongs in the exhibit only if the client wants it to.

### The eight articles the exhibit cites by number

The learning objective names eight articles — 4, 9, 10, 14, 15, 50, 72, 73 — because these are the articles that turn into specific clauses in a client-facing policy exhibit. Here is each one, in a consultant-usable paraphrase. Primary text sits in [`resources.md`](resources.md); the consultant reads the regulation, not a textbook summary, before citing.

| Article | Short title | What it requires | Exhibit translation |
|---|---|---|---|
| **4** | AI literacy | Providers and deployers must take measures to ensure a sufficient level of AI literacy among their staff and other persons dealing with the operation and use of AI systems, taking into account their technical knowledge, experience, education, training, and the context in which the systems are used. | A named AI-literacy / training programme for the client's workforce, scoped by role. Evidence: training records, role-based curriculum, review cadence. |
| **9** | Risk management system | Providers of high-risk AI systems must establish, implement, document, and maintain a risk management system — a continuous iterative process planned and run throughout the entire lifecycle of a high-risk AI system — including identification and analysis of foreseeable risks, estimation of risks arising when used in accordance with intended purpose and foreseeable misuse, and adoption of targeted risk-management measures. | Risk-management policy and process clause for high-risk use cases the client owns as provider. Evidence: documented risk-management file per system, updated periodically. Depth defers to `ai-risk-engineer` and `senior-ai-governance-architect`. |
| **10** | Data and data governance | Training, validation, and testing datasets for high-risk AI systems must be subject to data-governance and management practices — including provenance, data-preparation steps, examination for possible biases that may affect health and safety or lead to discrimination, measures to detect and prevent such biases, and relevance, representativeness, and suitability checks. | Data-governance clause for training/validation/test data on client-built high-risk systems. Evidence: dataset documentation, bias-assessment records, data-provenance registers. |
| **14** | Human oversight | High-risk AI systems must be designed and developed to be effectively overseen by natural persons during the period of use, with measures enabling persons to understand the system's capabilities and limitations, remain aware of the possible tendency to automatically rely on output (automation bias), interpret the output correctly, decide not to use the output or disregard/override it, and intervene on the operation of the system or interrupt it through a 'stop' button. | Human-in-the-loop requirement for in-scope high-risk use cases. Evidence: documented oversight procedure, operator training, interface design that supports override. |
| **15** | Accuracy, robustness, cybersecurity | High-risk AI systems must be designed and developed to achieve, in light of their intended purpose, an appropriate level of accuracy, robustness, and cybersecurity, and to perform consistently throughout their lifecycle. Metrics and resilience characteristics must be declared in the instructions for use. | Pre-deployment TEVV requirements. Evidence: evaluation reports, cybersecurity assessments, published metrics in user documentation. Depth routes to `ai-eval-engineer` and `ai-risk-engineer`. |
| **50** | Transparency obligations for certain AI systems | Providers and deployers must meet specific transparency obligations: natural-person users must be informed they are interacting with an AI system (unless obvious); emotion-recognition and biometric-categorisation systems' subjects must be informed; deep-fake content must be labelled as artificially generated or manipulated; text generated or manipulated for the purpose of informing the public on matters of public interest must be disclosed as artificially generated, with carve-outs. | User-disclosure clauses: AI-chatbot disclosure, deep-fake labelling, synthetic-content disclosure. Evidence: UI-level disclosures, content metadata, publishing workflows. |
| **72** | Post-market monitoring by providers | Providers of high-risk AI systems must establish and document a post-market monitoring system proportionate to the nature of the AI system and the risks. The system must actively and systematically collect, document, and analyse relevant data on the performance of high-risk AI systems throughout their lifetime and allow the provider to evaluate continuous compliance. | Post-market monitoring clause for client-provider role. Evidence: monitoring plan, telemetry capture, review cadence, link to serious-incident reporting under Article 73. |
| **73** | Reporting of serious incidents | Providers of high-risk AI systems placed on the Union market must report any serious incident to the market-surveillance authorities of the member states where the incident occurred, within the time windows specified (shortened for widespread infringements, fundamental-rights infringements, and critical-infrastructure incidents). | Incident-response clause with reporting procedure for client-provider role. Evidence: incident taxonomy, call tree, documented reporting path to each relevant market-surveillance authority. |

### What the consultant does with these eight articles in the exhibit

The exhibit's EU-AI-Act column reads, per article, one paragraph with four slots:

1. **Applicability call.** "In scope per Article X." / "Applies because the client is a *deployer* of a system classified as *high-risk* under Annex III category [n]." / "Out of scope — no provider role; no high-risk system as classified." The classification itself is a counsel-plus-compliance decision; the consultant states the assumption.
2. **Obligation paraphrase.** One sentence in plain language.
3. **Client-side implementation statement.** The policy clause that satisfies the obligation.
4. **Evidence.** What an auditor would look for.

### Member-state transposition, supervisory authorities, and the AI Office

The AI Act is a Regulation (directly applicable, not transposed), but each member state designates competent authorities and market-surveillance authorities. The **European AI Office** (part of the European Commission) supervises GPAI models and coordinates national authorities on cross-border matters. For a multinational client, the policy exhibit names the relevant authorities per jurisdiction; the client's legal function maintains the list, not the consultant. The exhibit cites "the relevant national competent authority under Article 70" rather than a specific authority name.

### Harmonised standards and what counts as "state of the art"

Articles 40–42 anchor conformity on harmonised standards developed under CEN/CENELEC/ETSI mandates. As those standards are published, compliance with the harmonised standard is a presumption of conformity. In 2026 the relevant standards are still being finalised. The exhibit should state how the client's compliance function tracks publication (through their existing standards-watching programme), not try to predict which drafts will become normative.

### Interaction with GDPR, DMA, DSA, NIS2, and sector regulation

The AI Act does not replace the GDPR; it supplements it. Client systems processing personal data continue to be governed by GDPR Articles 6, 9, 22, 25, 32, 35 among others. Clients regulated under DORA (financial sector), NIS2 (critical infrastructure), MDR/IVDR (medical devices), or equivalent frameworks carry sector-specific obligations the exhibit must flag. The consultant's job is to say "GDPR + AI Act + [sector regulation] apply — route to counsel for the interaction read."

### What the consultant explicitly does not do on EU AI Act work

- Classify specific systems as high-risk or not. That is a client-counsel-plus-compliance decision; the consultant flags candidates and routes.
- Interpret applicability edge cases (extra-territoriality under Article 2, provider-vs-deployer boundary, substantial modification). All route to counsel.
- Author the conformity assessment under Article 43. That is the provider's regulatory submission, not a consulting deliverable.
- Opine on penalty exposure. Route to counsel.

The consultant's redline: *"These articles apply under the stated assumption; here are the policy-exhibit clauses that would discharge them; confirmation of applicability and the interpretation of \[edge case] is routed to counsel."*

## Example: the Article 50 clause in the policy exhibit

A client with a mid-market retail bank in several EU member states deploys a generative-AI chatbot for customer service. The consultant drafts the Article 50 clause of the policy exhibit:

> **User disclosure — AI system interaction (EU AI Act Article 50).** The bank discloses to natural persons at the start of every chatbot interaction that they are interacting with an AI system. The disclosure is presented in the user's language of choice, in the opening message of every session, and in the conversation UI's persistent header. Where the chatbot is handed off to a human agent, that transition is also disclosed. Deep-fake or AI-generated media are not produced by any client-operated system in the retail-banking line as of this exhibit's effective date; the bank's media-production stack is explicitly out of scope. If AI-generated public-information text is published on client-controlled channels in future, Article 50 synthetic-text disclosure applies, per Article 50(4) and the Commission's implementing guidance (route to counsel on exact wording).
>
> *Evidence:* UI screenshots of chatbot disclosure in each market language; UX acceptance tests covering the disclosure; conversation-UI header component commits linked to this policy clause; quarterly review by the AI Council as part of the posture review.

One paragraph, one evidence block. The exhibit cites the article; it does not re-explain the regulation. The client's compliance officer and counsel own the interpretation.

## Summary

- The EU AI Act is Regulation (EU) 2024/1689; it applies by operation of law to systems placed on the Union market or whose output is used in the Union.
- A level-30 policy exhibit cites eight articles by number — 4 (AI literacy), 9 (risk management), 10 (data governance), 14 (human oversight), 15 (accuracy/robustness/cybersecurity), 50 (transparency), 72 (post-market monitoring), 73 (serious-incident reporting) — with one four-slot paragraph each.
- Every applicability call, classification question, conformity assessment, and extra-territoriality interpretation routes to counsel. The consultant flags; counsel opines.
- GDPR, DORA, NIS2, MDR/IVDR, and sector-specific regulation stack on top of the AI Act; the exhibit flags the interactions; counsel owns the read.
- Harmonised-standards publication is a moving target; the exhibit states how the client tracks it, not what the standards will say.
- Next step — Chapter 5 adds OWASP LLM Top 10 (for the Measure/Manage columns), Microsoft RAI Standard, and Google AI Principles.
