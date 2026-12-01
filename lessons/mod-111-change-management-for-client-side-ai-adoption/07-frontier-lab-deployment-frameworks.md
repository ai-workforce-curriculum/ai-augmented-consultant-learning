# Chapter 7 — Reading Frontier-Lab Deployment Frameworks for Model-Dependency Risk

> *The client is committing to a multi-year adoption anchored in a model whose capabilities, pricing, and policies are being set by a handful of labs. The labs have published their own deployment postures. The consultant reads them in the way an advisor explains cross-vendor dependency risk.*

## Motivation

Every multi-year AI-adoption roadmap the consultant frames is implicitly a multi-year commitment to a model family. Sometimes to a specific vendor; sometimes to a specific model generation; almost always to a specific set of capability assumptions that the frontier labs are shipping against. If those assumptions shift — because the lab tightens its usage policies, because a capability regresses in a new model generation, because the lab's deployment posture changes, or because the lab's pricing shifts — the roadmap shifts with it.

The frontier labs have published their own deployment postures in a set of public documents. Anthropic publishes a Responsible Scaling Policy (RSP). OpenAI publishes a Preparedness Framework. Google DeepMind publishes a Frontier Safety Framework (FSF). These documents are the labs' public commitments on how they will develop, evaluate, and deploy increasingly capable AI systems. They are the single clearest input a 2026 advisor has into *what the vendor is telling the market about the future shape of the model*. A consultant who has not read them cannot honestly explain model-dependency risk to a client committing to a three-year roadmap.

This chapter reads the three canonical frontier-lab frameworks, names the other anchor documents (US and UK AI Safety Institutes, Seoul Frontier AI Safety Commitments, EU AI Act Article 51 obligations for general-purpose AI), and shows how they compose into the client's Chapter 6 risk-appetite statement and Chapter 9 handoff.

## Core concepts

### What a frontier-lab deployment framework is, in one paragraph

A frontier-lab deployment framework is a vendor-published commitment stating:

- **Capability levels** at which specific evaluations are triggered (safety evaluations, dangerous-capability evaluations, misuse evaluations).
- **Evaluation protocols** the lab commits to running before deploying models at each capability level.
- **Deployment constraints** the lab commits to applying if evaluations reveal risks (restricted access, output filters, delayed release, additional controls).
- **Governance and oversight commitments** — internal review bodies, external review, incident reporting, update cadence.

The frameworks are *voluntary* and *self-published*. They are not binding regulation. They are a statement of the lab's public posture, intended to signal to customers, regulators, and the broader ecosystem what the lab is doing about safety and responsibility. For the consultant framing a multi-year engagement, they are the best single-source reading of what each lab plans to keep doing — and what it may do differently — as capability advances.

### The three canonical frameworks as of early 2026

**Anthropic's Responsible Scaling Policy (RSP).** First published in 2023; versioned iteratively through 2024 and 2025. The RSP defines AI Safety Levels (ASL-1 through ASL-5, with ASL-3 and above being the operationally-live thresholds in 2026). Each ASL carries required evaluations (including evaluations for dangerous capabilities in biology, cyber, and autonomy) and required deployment safeguards. The policy is maintained publicly on Anthropic's site and updated with version numbers; Anthropic's Usage Policy and acceptable-use provisions compose with it.

**OpenAI's Preparedness Framework.** First published in 2023; updated through 2024 and 2025. Defines a set of risk categories (including cybersecurity, chemical/biological/radiological/nuclear, model autonomy, and persuasion) with threshold levels (low / medium / high / critical) per category. Models are evaluated against the thresholds; deployment is constrained accordingly. The Preparedness Framework is paired with OpenAI's Usage Policies, the Model Spec, and the System Cards for specific model releases.

**Google DeepMind's Frontier Safety Framework (FSF).** Published in 2024 and updated through 2025. Defines Critical Capability Levels (CCLs) across a set of risk domains (misuse CBRN, cyber, machine learning R&D, and others). Each CCL triggers evaluation and mitigation requirements. The FSF composes with Google's AI Principles and with specific model-release documentation.

These three are the labs that collectively ship the largest share of frontier model capability consumed by enterprise customers in 2026. Meta's Llama release notes and Frontier AI Framework, Mistral's responsibility documentation, and other labs' postures matter for specific client stacks; the three above are the canonical reading.

### The three governmental and multilateral anchors

Three governmental / multilateral documents compose with the lab frameworks.

- **The Seoul Frontier AI Safety Commitments (May 2024).** A multilateral set of commitments signed by the major frontier labs at the Seoul AI Safety Summit, committing the labs to publish safety frameworks, run evaluations against defined risks, and support external evaluation. The lab-published frameworks above are explicitly the labs' delivery against these commitments.
- **The US AI Safety Institute (US AISI) at NIST, and the UK AI Safety Institute (UK AISI).** Government bodies that evaluate frontier models against safety and capability benchmarks and publish findings. Individual model evaluations are published on their sites. The US AISI operates under NIST and publishes AI Risk Management Framework updates, model-evaluation reports, and consortium outputs.
- **EU AI Act Article 51 (general-purpose AI).** The AI Act's obligations on general-purpose AI model providers — technical documentation, acceptable-use policy, copyright compliance, systemic-risk evaluation for the largest models — are law in the EU as of 2024, with phased applicability. These are the first binding regulations on the frontier-lab layer; they compose with the labs' voluntary frameworks.

The consultant's reading is: the voluntary lab frameworks are the operational posture; the governmental documents are the enforceable layer and the independent evaluation layer. A multi-year dependency on a frontier lab has to be read against both.

### What to extract from each framework for the risk-appetite statement

For each lab the client's stack depends on (typically one primary and one secondary), the consultant extracts a short, structured read for the Chapter 6 risk-appetite statement.

- **Current capability-level posture.** Which capability tier the lab's frontier model is operating at (per the lab's own framework), which evaluations have been run, and what the lab has published about the results.
- **Deployment-constraint posture.** What constraints the lab currently applies at that capability level — API access controls, output filters, restricted-feature gating, enterprise-vs-consumer differentiation, specific-use-case prohibitions.
- **Usage-policy posture.** The acceptable-use / usage-policy document; the specific prohibited uses relevant to the client's industry.
- **Update cadence.** How often the lab has versioned the framework; how often the usage policy has changed; what changes would require the client to re-paper.
- **Governance posture.** The lab's internal and external review bodies; the lab's commitment to update the framework; the labour / regulator / academic commentary on the framework's credibility.

A one-page-per-lab read summarises the above. The two-lab read (primary + secondary) is the input to the risk-appetite statement's *single-vendor over-reliance* category.

### How to describe model-dependency risk to the client

The conversation with the sponsoring executive about model-dependency risk has three parts.

**(1) Name the specific dependencies.** The client's AI-adoption roadmap depends on specific capability properties of the specific model family they are standardising on. The consultant names the top three to five properties the roadmap depends on (e.g., "retention of long-context performance at 200k tokens", "stability of the structured-output JSON mode", "acceptable use of the model for competitive-intelligence synthesis under the vendor's usage policy").

**(2) Map each dependency to the framework.** For each dependency, the consultant locates where in the lab's framework or documentation the capability or posture is addressed. Some dependencies are clearly committed to; some are market-norm but not committed to; some are explicitly subject to change.

**(3) Produce the contingency posture.** For dependencies that are not firmly committed to, the consultant names the contingency: dual-sourcing, abstraction layer, portability plan, or accepted risk with named trigger. This is Chapter 6's single-vendor over-reliance row in operational form.

The conversation does not require the consultant to predict the future. It requires the consultant to be *explicit about where the predictions are missing*.

### The abstraction-and-portability pattern

A commonly-recommended pattern for mitigating single-vendor over-reliance is an abstraction layer: the client's internal applications call an abstract AI interface, and the vendor-specific model implementation sits behind it. This pattern is well-documented in the AI-engineering literature and is appropriate for client stacks with meaningful custom development. The consultant's read:

- **For clients with heavy custom-development programs,** an abstraction layer is a reasonable commitment; the client's AI engineering function owns it. The consultant notes the commitment and defers depth to `applied-ai-engineer` / `ai-ops-engineer` sibling roles.
- **For clients whose AI consumption is primarily through vendor-native tools** (Copilot for Microsoft 365, Claude Enterprise, Gemini Enterprise, ChatGPT Enterprise, Perplexity Enterprise), the abstraction pattern is weaker — the vendor-native integration is the value, and abstracting over it loses most of it. For these clients, the portability posture is through vendor-redundancy at the task level (have workers trained on more than one tool) and through contractual exit terms (DPA and MSA negotiated with portability in mind — `mod-108` Chapter 1).
- **For clients spanning both,** the abstraction pattern applies to the custom-development side; the vendor-redundancy pattern applies to the vendor-native-tools side. The risk-appetite statement names both.

The consultant does not recommend an abstraction layer by default; the appropriateness depends on the client's stack shape.

### The scenario planning the consultant hands to the AI Enablement Lead

The Chapter 9 handoff packet includes a short scenario-planning note anchored in the frontier-lab frameworks. Three scenarios are standard.

- **Base case.** The labs continue to update their frameworks iteratively; capability advances; pricing stabilises or declines modestly; usage policies evolve; the client's roadmap executes roughly as framed.
- **Capability-regression case.** A new model generation regresses on a capability the client's roadmap depends on. The lab's framework typically does not explicitly commit to backward capability-stability, so this is a real risk. Contingency: delay dependent workstreams; maintain prior-generation access per vendor contract if available; accept partial capability degradation on specific tasks with Chapter 5 canvas revisions.
- **Policy-shift case.** A lab tightens its usage policy in a way that restricts a specific client-relevant use case. Contingency: shift the restricted use to a secondary vendor whose policy permits it, or redesign the workflow to not require the restricted use.

The three-scenario note is not a probability forecast; it is a stress-test. Naming the scenarios in the handoff makes the Lead's first-year planning harder and more realistic.

### What a sophisticated reading of the frameworks does NOT claim

Four claims the consultant should decline to make from the frameworks.

- **"The framework guarantees X."** The frameworks are voluntary postures, not guarantees. The language is commitment-adjacent; the enforcement surface is the governmental and multilateral layer (and not uniformly strong).
- **"The lab has evaluated X at level Y so the model is safe for use case Z."** The labs' evaluations focus on specific risk categories (dangerous capability, misuse). Fitness-for-purpose for the client's specific business use case is the client's evaluation to run.
- **"Because the framework commits to version update by date D, the roadmap is safe until D."** The frameworks commit to the lab's development posture, not to the client's roadmap. Changes in the lab's posture do not usually have advance notice to enterprise customers.
- **"The framework is the right level of safety."** This is a values claim and is not the consultant's position to adjudicate. The consultant reports what the framework says; the client decides whether it matches their appetite.

## Example: the running engagement's one-page lab read, in short form

For the Commercial Finance engagement, the client's primary stack is Claude Enterprise plus Microsoft Copilot for Microsoft 365. Primary and secondary are Anthropic (primary for analytical work, via Claude Enterprise) and OpenAI (secondary, via Copilot's underlying model family and via a backup ChatGPT Enterprise tenancy for policy-redundancy). A compact one-page read on Anthropic for the risk-appetite statement:

- *Current capability-level posture.* Anthropic's RSP defines ASL thresholds; the operationally-live threshold in 2026 is ASL-3 with ASL-4 evaluations ongoing. The RSP is versioned on Anthropic's site; the version active on the engagement date is to be named in the client's artefact.
- *Deployment-constraint posture.* Enterprise tier includes zero-retention commitments and extended-use agreements; usage policy restricts specific prohibited uses (named in the policy document); enterprise customers receive a specific set of commitments beyond the consumer tier.
- *Usage-policy posture.* Commercial Finance work (reconciliation, template analysis, FP&A-deck drafting) is within Anthropic's permitted uses; no explicit per-industry carve-outs apply to this client's industry.
- *Update cadence.* The RSP has been versioned on a multi-month cadence; usage policies have been updated with public notice. The client's AI Enablement Lead subscribes to the lab's update channels.
- *Governance posture.* Anthropic maintains an internal Responsible Scaling committee and publishes framework updates; external commentary (AISI reporting, academic analysis) exists; the client's view of credibility is a judgment call the risk-appetite-statement owners make.

A matching one-page read on OpenAI covers the Preparedness Framework, Usage Policies, enterprise-tier commitments, and the equivalent fields. The two reads together feed the risk-appetite statement's single-vendor and vendor-exposure rows and inform Chapter 9's handoff scenario-planning note.

## Summary

- Frontier-lab deployment frameworks — Anthropic RSP, OpenAI Preparedness Framework, Google DeepMind Frontier Safety Framework — are the labs' public postures on how they will develop, evaluate, and deploy frontier models. They are voluntary and self-published.
- Governmental and multilateral anchors — the Seoul Frontier AI Safety Commitments, the US AISI and UK AISI, the EU AI Act Article 51 — compose with the voluntary frameworks as the enforceable and independently-evaluated layer.
- For each lab the client depends on, the consultant extracts a one-page read: current capability-level posture, deployment-constraint posture, usage-policy posture, update cadence, governance posture.
- The model-dependency conversation with the client is three parts: name the specific dependencies, map each to the framework, produce the contingency posture.
- Abstraction-layer and vendor-redundancy patterns are tools, not defaults; the right pattern depends on whether the client's stack is custom-development-heavy or vendor-native-tools-heavy.
- The Chapter 9 handoff includes a three-scenario stress test: base case, capability-regression case, policy-shift case.
- The consultant does not claim the frameworks guarantee safety, do not substitute for client fitness-for-purpose evaluation, and do not represent a values judgment on whether the framework is "enough". The consultant reports; the client decides.
