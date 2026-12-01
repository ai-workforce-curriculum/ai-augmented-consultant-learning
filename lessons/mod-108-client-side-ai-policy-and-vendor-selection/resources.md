# Resources — mod-108: Client-Side AI Policy, Data-Handling, and Vendor Selection at Engagement Scope

Primary sources for the eight chapters in this module. Grouped by chapter. Every reference is a public, canonical source; where a specific clause, article, or section is load-bearing, it is called out. Treat vendor pages as the source of truth; refresh links before citing in a client-facing deliverable because tier names, specific terms, and framework versions are revised on roughly quarterly cadences.

## Chapter 1 — Reading client-side DPAs

Vendor-side primary pages — the DPA, enterprise privacy page, acceptable-use policy, and trust centre for each vendor family:

- **Anthropic.** Enterprise DPA: <https://www.anthropic.com/legal/dpa>. Privacy policy: <https://www.anthropic.com/legal/privacy>. Commercial usage policy / acceptable-use: <https://www.anthropic.com/legal/aup>. Trust centre: <https://trust.anthropic.com/>.
- **OpenAI.** Enterprise privacy: <https://openai.com/enterprise-privacy/>. Data Processing Addendum (via commercial terms): <https://openai.com/policies/data-processing-addendum/>. Usage policies: <https://openai.com/policies/usage-policies/>. Trust portal: <https://trust.openai.com/>.
- **Google.** Cloud Data Processing Addendum: <https://cloud.google.com/terms/data-processing-addendum>. Workspace DPA: <https://workspace.google.com/terms/dpa_terms.html>. Google Cloud compliance / trust: <https://cloud.google.com/security/compliance>. Gemini terms (consumer): <https://policies.google.com/terms/generative-ai>. NotebookLM: <https://notebooklm.google/>.
- **Microsoft.** Product Terms and Data Protection Addendum (Microsoft Products and Services DPA): <https://www.microsoft.com/licensing/docs/view/Microsoft-Products-and-Services-Data-Protection-Addendum-DPA>. Azure OpenAI Service data, privacy, and security: <https://learn.microsoft.com/en-us/legal/cognitive-services/openai/data-privacy>. Microsoft 365 Copilot privacy: <https://learn.microsoft.com/en-us/copilot/microsoft-365/microsoft-365-copilot-privacy>. Microsoft Trust Center: <https://www.microsoft.com/en-us/trust-center>.
- **Meta.** Llama licence and acceptable-use policy: <https://ai.meta.com/llama/license/> and <https://ai.meta.com/llama/use-policy/>. Meta privacy: <https://www.facebook.com/privacy/policy/>. (Meta AI consumer product has a distinct consumer-privacy posture — generally out of scope at engagement level.)
- **Specialist providers.** Perplexity enterprise: <https://www.perplexity.ai/hub/legal/perplexity-enterprise-service-agreement>; Perplexity privacy: <https://www.perplexity.ai/hub/legal/privacy-policy>. Cursor: <https://www.cursor.com/privacy> and <https://www.cursor.com/terms-of-service>. Cohere terms: <https://cohere.com/terms-of-use>; data policy: <https://cohere.com/security>. Mistral: <https://mistral.ai/terms/>. xAI: <https://x.ai/legal>. Hugging Face Inference endpoints and enterprise: <https://huggingface.co/terms-of-service>.

Supporting legal and standards vocabulary:

- **GDPR Article 28 (processor obligations):** <https://gdpr-info.eu/art-28-gdpr/>.
- **Standard Contractual Clauses (EU-US and third-country transfers):** <https://commission.europa.eu/law/law-topic/data-protection/international-dimension-data-protection/standard-contractual-clauses-scc_en>.
- **European Data Protection Board — Guidelines 07/2020 on concepts of controller and processor:** <https://edpb.europa.eu/our-work-tools/our-documents/guidelines/guidelines-072020-concepts-controller-and-processor-gdpr_en>.
- **AICPA SOC 2 overview:** <https://www.aicpa-cima.com/topic/audit-assurance/audit-and-assurance-greater-than-soc-2>.
- **ISO/IEC 27001 (information security management):** <https://www.iso.org/standard/27001>.
- **HIPAA Business Associate Agreements (HHS guidance):** <https://www.hhs.gov/hipaa/for-professionals/covered-entities/sample-business-associate-agreement-provisions/index.html>.
- **FedRAMP marketplace and authorisations:** <https://marketplace.fedramp.gov/>.

## Chapter 2 — Engagement-time tool selection and vendor tiers

Vendor product and tier pages (the authoritative source for what each tier carries):

- **Anthropic.** Products / Claude: <https://www.anthropic.com/claude>; Claude Enterprise: <https://www.anthropic.com/enterprise>; Anthropic API pricing and tiers: <https://www.anthropic.com/pricing>; Claude on Amazon Bedrock: <https://aws.amazon.com/bedrock/claude/>; Claude on Vertex AI: <https://cloud.google.com/vertex-ai/generative-ai/docs/partner-models/use-claude>.
- **OpenAI.** ChatGPT pricing / tiers: <https://openai.com/chatgpt/pricing/>; ChatGPT Enterprise: <https://openai.com/chatgpt/enterprise/>; OpenAI API pricing: <https://openai.com/api/pricing/>; Azure OpenAI Service: <https://azure.microsoft.com/en-us/products/ai-services/openai-service>.
- **Google.** Gemini for Workspace: <https://workspace.google.com/solutions/ai/>; Vertex AI Gemini: <https://cloud.google.com/vertex-ai/generative-ai/docs/learn/models>; NotebookLM Plus / Enterprise: <https://notebooklm.google/plus> and Enterprise overview pages; Google Cloud assured workloads (FedRAMP, CJIS): <https://cloud.google.com/assured-workloads>.
- **Microsoft.** Microsoft 365 Copilot: <https://www.microsoft.com/en-us/microsoft-365/copilot>; Copilot Studio: <https://www.microsoft.com/en-us/copilot/microsoft-copilot-studio>; GitHub Copilot: <https://github.com/features/copilot>; Azure Government: <https://azure.microsoft.com/en-us/explore/global-infrastructure/government/>.
- **Specialist providers.** Perplexity tiers: <https://www.perplexity.ai/pricing>; Perplexity Enterprise Pro: <https://www.perplexity.ai/enterprise>; Cursor: <https://cursor.com/pricing>; Cohere models: <https://cohere.com/pricing>; Mistral: <https://mistral.ai/>; xAI: <https://x.ai/>.

Hyperscaler compliance scopes:

- **AWS compliance programs (incl. HIPAA eligibility, FedRAMP, ISO):** <https://aws.amazon.com/compliance/programs/>.
- **Azure compliance offerings:** <https://learn.microsoft.com/en-us/azure/compliance/>.
- **Google Cloud compliance resource center:** <https://cloud.google.com/security/compliance/offerings>.

<!-- needs-research: specific tier names, BAA availability, and compliance scopes shift per quarter — before any client-facing cite, open the vendor's current tier and compliance page and confirm. -->

## Chapter 3 — NIST AI RMF (AI 100-1 + 600-1 GenAI Profile) as the spine

Primary NIST references:

- **NIST AI Risk Management Framework 1.0 (AI 100-1), January 2023:** <https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf>.
- **NIST AI RMF Generative AI Profile (AI 600-1), July 2024:** <https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf>. AIRC landing: <https://airc.nist.gov/AI_RMF_Knowledge_Base/AI_RMF/Uses/GenAI-Profile>.
- **NIST AI RMF Playbook:** <https://airc.nist.gov/AI_RMF_Knowledge_Base/Playbook>.
- **NIST AI Resource Centre (AIRC):** <https://airc.nist.gov/>.
- **NIST AI 100-2 Adversarial Machine Learning taxonomy:** <https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-2e2023.pdf>.

ISO / management-system references:

- **ISO/IEC 42001:2023 — Information technology — Artificial intelligence — Management system:** <https://www.iso.org/standard/81230.html>.
- **ISO/IEC 23894:2023 — Guidance on risk management:** <https://www.iso.org/standard/77304.html>.
- **ISO/IEC 23053:2022 — Framework for AI systems using ML:** <https://www.iso.org/standard/74438.html>.
- **ISO/IEC 27001:2022 — ISMS (annex-SL template for the structure clients already run):** <https://www.iso.org/standard/27001>.

## Chapter 4 — EU AI Act: articles by number

Primary regulatory text:

- **Regulation (EU) 2024/1689 (Artificial Intelligence Act), consolidated text:** <https://eur-lex.europa.eu/eli/reg/2024/1689/oj>. Load-bearing articles for this module: 4 (AI literacy), 9 (risk management system), 10 (data and data governance), 14 (human oversight), 15 (accuracy, robustness, cybersecurity), 50 (transparency obligations), 72 (post-market monitoring), 73 (reporting of serious incidents). Also structurally important: Article 2 (scope), Article 5 (prohibited practices), Chapter V (general-purpose AI, Articles 51–56), Article 43 (conformity assessment), Articles 99–101 (penalties), Article 113 (entry into force and application).
- **European Commission AI Act overview:** <https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai>.
- **European AI Office:** <https://digital-strategy.ec.europa.eu/en/policies/ai-office>.
- **European Commission AI Pact (voluntary early-adoption initiative):** <https://digital-strategy.ec.europa.eu/en/policies/ai-pact>.
- **Annex III (high-risk use cases):** linked from the consolidated regulation text above.

Supporting EU data-protection and sector material:

- **GDPR consolidated text:** <https://gdpr-info.eu/>. Load-bearing articles for AI work: 6 (lawfulness), 9 (special categories), 22 (automated decision-making), 25 (data protection by design), 32 (security), 35 (DPIAs).
- **European Data Protection Board (EDPB):** <https://edpb.europa.eu/>.
- **DORA (Regulation (EU) 2022/2554) — financial-sector digital operational resilience:** <https://eur-lex.europa.eu/eli/reg/2022/2554/oj>.
- **NIS2 (Directive (EU) 2022/2555):** <https://eur-lex.europa.eu/eli/dir/2022/2555/oj>.

<!-- needs-research: AI Act applicability dates (Articles 113 et seq.) and the Commission's published guidance and implementing acts evolve; refresh dates and implementing-act references before citing in a client deliverable. -->

## Chapter 5 — OWASP LLM Top 10, Microsoft RAI Standard, Google AI Principles

OWASP:

- **OWASP Top 10 for Large Language Model Applications (project landing):** <https://owasp.org/www-project-top-10-for-large-language-model-applications/>.
- **OWASP GenAI Security Project:** <https://genai.owasp.org/>.
- **Current LLM Top 10 list (2025 edition at time of writing):** linked from the project page above; download the PDF for the current categories and IDs before citing in a deliverable.

Microsoft Responsible AI:

- **Microsoft Responsible AI programme:** <https://www.microsoft.com/en-us/ai/principles-and-approach>.
- **Microsoft Responsible AI Standard v2 (June 2022):** <https://blogs.microsoft.com/wp-content/uploads/prod/sites/5/2022/06/Microsoft-Responsible-AI-Standard-v2-General-Requirements-3.pdf>.
- **Responsible AI Impact Assessment Template:** linked from the Microsoft RAI page above.
- **Azure OpenAI Transparency Note:** <https://learn.microsoft.com/en-us/legal/cognitive-services/openai/transparency-note>.
- **Microsoft Responsible AI Transparency Reports:** <https://www.microsoft.com/en-us/ai/tools-practices>.

Google AI Principles and Responsible AI material:

- **Google AI Principles:** <https://ai.google/responsibility/principles/>.
- **Google Responsible AI practices:** <https://ai.google/responsibility/responsible-ai-practices/>.
- **Google Cloud Responsible AI resources:** <https://cloud.google.com/responsible-ai>.
- **DeepMind responsibility and safety:** <https://deepmind.google/discover/safety/>.

<!-- needs-research: OWASP LLM Top 10 category IDs are revised on an annual-ish cadence; the Microsoft RAI Standard v2 has been the current version in several recent reviews but could be revised; Google AI Principles were updated in 2024 and may be updated again. Confirm each before cite. -->

## Chapter 6 — Provider-side deployment-tier framings

- **Anthropic Responsible Scaling Policy (RSP):** <https://www.anthropic.com/rsp>. Also archived versions linked from the page; cite the current version with its revision date.
- **Anthropic Core Views (framing document for Anthropic's approach to safety):** <https://www.anthropic.com/news/core-views-on-ai-safety>.
- **Anthropic Responsible Disclosure Policy (for security researchers):** <https://www.anthropic.com/responsible-disclosure-policy>.
- **OpenAI Preparedness Framework:** <https://openai.com/safety/preparedness/>. Framework PDF updates linked from the page.
- **OpenAI Safety (top-level):** <https://openai.com/safety/>.
- **OpenAI System Cards:** indexed from the research and safety pages above.
- **Google DeepMind Frontier Safety Framework (FSF):** <https://deepmind.google/discover/blog/introducing-the-frontier-safety-framework/>. Published framework PDF linked from the blog.
- **Google DeepMind safety and alignment:** <https://deepmind.google/discover/safety/>.
- **UK AI Security Institute (external frontier-model evaluation):** <https://www.aisi.gov.uk/>.
- **US AI Safety Institute (NIST):** <https://www.nist.gov/aisi>.

<!-- needs-research: RSP, Preparedness Framework, and FSF versions and named thresholds/CCLs are updated per revision; confirm current version and effective date before citing specific thresholds. -->

## Chapter 7 — The engagement-scoped AI inventory artifact

This chapter is a synthesis artifact. The schema builds on Chapter 1–6 sources. Supporting references on inventory shape:

- **NIST AI RMF Map function (AI 100-1):** the enterprise AI-inventory anchor; cited in Chapter 3.
- **ISO/IEC 42001 clause 6 (AI system impact assessment):** the management-system shape of the enterprise inventory the engagement inventory composes into.
- **NIST AI RMF Playbook — Map category actions:** <https://airc.nist.gov/AI_RMF_Knowledge_Base/Playbook>.
- **Microsoft Responsible AI Impact Assessment Template:** linked from the Microsoft RAI page in Chapter 5 — an engagement-level starting point for client-side impact-assessment work.
- **AI Incident Database (incident taxonomy and public record of AI incidents):** <https://incidentdatabase.ai/>.
- **OECD.AI Incidents Monitor:** <https://oecd.ai/en/incidents>.

## Chapter 8 — Deferring to `ai-risk-engineer` and `senior-ai-governance-architect`

Sibling track references on the AI Governance ladder:

- **`ai-risk-engineer-learning` (peer, level 25, AI Governance — engineered-risk IC):** <https://github.com/ai-governance-curriculum/ai-risk-engineer-learning>.
- **`senior-ai-governance-architect-learning` (above, level 50, AI Governance — control-library architecture):** <https://github.com/ai-governance-curriculum/senior-ai-governance-architect-learning>.
- **`ai-governance-analyst-learning` (below, level 15, AI Governance — operational governance legwork):** <https://github.com/ai-governance-curriculum/ai-governance-analyst-learning>.
- **`head-of-ai-governance-learning` (above, level 60, AI Governance — governance program leadership):** <https://github.com/ai-governance-curriculum/head-of-ai-governance-learning>.
- **`chief-ai-officer-learning` (above, level 70, AI Governance — enterprise AI strategy):** <https://github.com/ai-governance-curriculum/chief-ai-officer-learning>.

Other sibling tracks referenced for cross-functional handoffs:

- **`ai-enablement-lead-learning` (above, level 45, AI Workforce — in-house multi-year transformation):** <https://github.com/ai-workforce-curriculum/ai-enablement-lead-learning>.
- **`ai-eval-engineer-learning` (peer, level 30, AI Engineering — evaluation harness):** <https://github.com/ai-engineering-curriculum/ai-eval-engineer-learning>.

Governance credential reference:

- **IAPP AI Governance Professional (AIGP):** <https://iapp.org/certify/aigp/>.
- **IAPP AI Governance Center (standards tracker, policy watch):** <https://iapp.org/resources/topics/ai-governance/>.

## Forward references to other modules in this track

- **AI co-pilots embedded in each engagement phase:** [`mod-102`](../mod-102-hypothesis-driven-consulting-with-ai-copilots/), [`mod-103`](../mod-103-ai-augmented-research-and-competitive-intelligence/), [`mod-104`](../mod-104-ai-augmented-interviews-and-qualitative-synthesis/), [`mod-105`](../mod-105-ai-augmented-quantitative-analysis-and-modelling/), [`mod-106`](../mod-106-ai-augmented-deliverable-craft/), [`mod-107`](../mod-107-workshop-and-facilitation-design-with-ai-assistants/).
- **Honest uncertainty, demo discipline, and anti-hallucination practice** (the provenance layer the AI inventory in Chapter 7 references): [`mod-109`](../mod-109-honest-uncertainty-and-anti-hallucination/).
- **Engagement economics and the cost-side implications of tier-up decisions:** [`mod-110`](../mod-110-engagement-economics-and-ai-leverage/).
- **Change-management framing and the handoff of the policy exhibit and AI inventory to the client's AI Transformation Lead:** [`mod-111`](../mod-111-change-management-for-client-side-ai-adoption/).
- **Three capstone projects that each ship with the AI inventory and policy exhibit:** [`project-101`](../../projects/project-101-ai-augmented-strategy-diagnostic/), [`project-102`](../../projects/project-102-ai-governance-advisory-sprint/), [`project-103`](../../projects/project-103-ai-augmented-transformation-roadmap/).
