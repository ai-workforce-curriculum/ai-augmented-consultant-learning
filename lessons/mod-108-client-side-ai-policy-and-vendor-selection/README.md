# mod-108 — Client-Side AI Policy, Data-Handling, and Vendor Selection at Engagement Scope

**Estimated effort:** 14 hours.

## What this module does

Teaches the policy, data-handling, and vendor-selection work the level-30 AI-augmented consultant actually owns on an engagement — the surface between the client's data, the engagement's AI stack, the vendors in that stack, and the regulatory frames the client is read against. Four reading moves and one authoring move anchor the module:

1. **Read client-side DPAs.** Open Anthropic, OpenAI, Google, Microsoft, Meta, and specialist-provider DPAs and know which clauses matter — training-on-data, retention, residency, sub-processors, SOC 2 / ISO 27001 scope — and where to raise redlines for the client's legal partners to then opine on. The consultant flags clauses; the consultant does not author legal opinion.
2. **Shape engagement-time tool selection** against the client's data-handling posture. Which data can leave the client's perimeter to which vendor; which vendor tier (free / Plus / Team / Enterprise / API / cloud-hosted / BAA-covered) each engagement needs; how the consultant's own AI stack composes with the client's.
3. **Translate standards into client-facing AI-use-policy exhibits.** Read NIST AI RMF (AI 100-1 + 600-1 GenAI Profile), EU AI Act (Articles 4 / 9 / 10 / 14 / 15 / 50 / 72 / 73), OWASP Top 10 for LLM Applications, Microsoft Responsible AI Standard, and Google AI Principles, and translate what they require into a short policy exhibit an in-house AI Transformation Lead would then execute against.
4. **Read provider-side deployment-tier framings.** Anthropic Responsible Scaling Policy, OpenAI Preparedness Framework, Google DeepMind Frontier Safety Framework — the frame the consultant uses to explain to a client scoping a model-dependent deliverable *why* a model tier has the guardrails it has.
5. **Author the engagement-scoped AI inventory** — which AI tools the engagement uses, what data each sees, what is logged, what the client agreed to — as a ship-with-the-report artifact.

Everything below legal opinion, deep engineered-risk evaluation, red-team, guardrail design, control-library architecture, and governance-program leadership routes to a neighbour: `ai-risk-engineer` (peer, level 25, AI Governance), `senior-ai-governance-architect` (level 50), and the client's own legal, procurement, and SecOps functions.

## Learning objectives

- Read client-side DPAs with the major AI vendors (Anthropic, OpenAI, Google, Microsoft, Meta, specialist providers) — know which clauses matter and where to raise redlines; route legal opinion to counsel.
- Shape engagement-time tool selection against the client's data-handling posture — what data can leave to which vendor, which tier each engagement needs, how the consultant's own AI stack composes with the client's.
- Translate NIST AI RMF, EU AI Act (Articles 4 / 9 / 10 / 14 / 15 / 50 / 72 / 73), OWASP LLM Top 10, Microsoft Responsible AI Standard, and Google AI Principles into client-facing AI-use-policy exhibits.
- Read Anthropic RSP, OpenAI Preparedness Framework, and DeepMind FSF as provider-side deployment-tier framing an advisor explains to a client scoping a model-dependent deliverable.
- Author the engagement-scoped AI inventory as a ship-with-the-report artifact.
- Defer engineered-risk / red-team depth to `ai-risk-engineer` (peer, level 25) and governance architecture to `senior-ai-governance-architect` (level 50).

## Chapters

1. [Chapter 1 — Reading client-side DPAs: the clauses that matter and where to raise redlines](01-reading-client-side-dpas.md)
2. [Chapter 2 — Engagement-time tool selection and vendor tiers](02-engagement-time-tool-selection-and-vendor-tiers.md)
3. [Chapter 3 — NIST AI RMF (AI 100-1 + 600-1 GenAI Profile) as the spine of the policy exhibit](03-nist-ai-rmf-as-the-spine.md)
4. [Chapter 4 — EU AI Act: the articles a consultant cites by number](04-eu-ai-act-articles-by-number.md)
5. [Chapter 5 — OWASP LLM Top 10, Microsoft Responsible AI Standard, and Google AI Principles](05-owasp-llm-top-10-microsoft-rai-google-ai-principles.md)
6. [Chapter 6 — Provider-side deployment-tier framings: Anthropic RSP, OpenAI Preparedness Framework, DeepMind FSF](06-provider-side-deployment-tier-framings.md)
7. [Chapter 7 — The engagement-scoped AI inventory artifact](07-engagement-scoped-ai-inventory.md)
8. [Chapter 8 — Deferring to ai-risk-engineer and senior-ai-governance-architect](08-deferrals-to-risk-engineer-and-governance-architect.md)

## Exercises

1. [Exercise 01 — DPA reading and redline list for one vendor](exercises/exercise-01-dpa-reading-and-redline-list-for-one-vendor.md) (3 h) — read one named vendor's DPA end-to-end and produce a clause-indexed redline list the engagement's legal partners can opine on.
2. [Exercise 02 — Engagement-time tool selection matrix](exercises/exercise-02-engagement-time-tool-selection-matrix.md) (3 h) — map the data classes on a specific engagement against candidate vendors and tiers and defend the resulting stack.
3. [Exercise 03 — Client-facing AI-use-policy exhibit](exercises/exercise-03-client-facing-ai-use-policy-exhibit.md) (4 h) — translate NIST AI RMF + EU AI Act articles + OWASP LLM Top 10 into a short policy exhibit for a named engagement context.
4. [Exercise 04 — Engagement AI inventory artifact](exercises/exercise-04-engagement-ai-inventory-artifact.md) (4 h) — produce the ship-with-the-report AI inventory for a real or hypothetical engagement.

Labs and quizzes are authored in subsequent cycles.

## Resources

Primary sources — NIST AI RMF (AI 100-1 + 600-1), EU AI Act, OWASP LLM Top 10, Microsoft RAI Standard, Google AI Principles, ISO/IEC 42001, Anthropic RSP / DPA, OpenAI Preparedness / enterprise privacy, Google Cloud DPA, Microsoft Azure OpenAI terms, Meta privacy, Perplexity enterprise, and the sibling governance tracks — are catalogued in [`resources.md`](resources.md).

## Where this fits in the track

- Chapter 5 of `mod-101` (30-day engagement entry plan) names "data-handling policy review" and "AI-tool approval" as two of the five tracks; this module is the depth read for both.
- The policy exhibit authored in Chapter 3–5 here is the same artifact `mod-111` hands off to the client's in-house AI Enablement Lead for multi-year execution.
- The AI inventory authored in Chapter 7 here ships with every project deliverable in [`project-101`](../../projects/project-101-ai-augmented-strategy-diagnostic/), [`project-102`](../../projects/project-102-ai-governance-advisory-sprint/), and [`project-103`](../../projects/project-103-ai-augmented-transformation-roadmap/).
- Engineered-risk depth, red-team design, guardrail selection, and control-library architecture defer to the sibling tracks named in Chapter 8; this module is deliberately above-the-waterline advisor work, not below-the-waterline engineering.
