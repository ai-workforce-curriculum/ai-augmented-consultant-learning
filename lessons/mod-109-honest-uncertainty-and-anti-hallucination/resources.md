# Resources — mod-109: Honest Uncertainty, Demo Discipline, and Anti-Hallucination Practice

Primary sources for the seven chapters and four exercises in this module. Grouped by chapter, with the single most load-bearing reference per chapter called out first. Every reference is a public, canonical source.

## Chapter 1 — Every AI output is a draft

The empirical anchor:

- Fabrizio Dell'Acqua, Edward McFowland III, Ethan R. Mollick, Hila Lifshitz-Assaf, Katherine C. Kellogg, Saran Rajendran, Lisa Krayer, François Candelon, Karim R. Lakhani, "Navigating the Jagged Technological Frontier: Field Experimental Evidence of the Effects of AI on Knowledge Worker Productivity and Quality," Harvard Business School Working Paper 24-013 (2023). HBS page: <https://www.hbs.edu/faculty/Pages/item.aspx?num=64700>. SSRN: <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4573321>. Load-bearing findings: inside-the-frontier vs. outside-the-frontier task effects; confidence-without-accuracy on outside-frontier tasks; centaur-vs-cyborg usage patterns.

Vendor-side documentation on model behaviour, limitations, and known failure modes (the shape of confabulation as documented by the labs themselves):

- Anthropic documentation — Claude limitations, model cards, and prompt-engineering best practices: <https://docs.anthropic.com/>.
- Anthropic trust centre and enterprise materials: <https://trust.anthropic.com/>.
- OpenAI documentation — model-behaviour and safety pages: <https://platform.openai.com/docs/overview>.
- OpenAI model index with system cards: <https://platform.openai.com/docs/models>.
- Google AI documentation — Gemini usage guidance and safety guidance: <https://ai.google.dev/>.
- Microsoft Azure OpenAI service — responsible-AI and transparency documentation: <https://learn.microsoft.com/en-us/azure/ai-services/openai/overview>.
- Meta Llama — model cards and responsible-use guidance: <https://www.llama.com/docs/overview/>.

Background reading on hallucination and confabulation (academic surveys, maintained for the current generation):

- Lei Huang et al., "A Survey on Hallucination in Large Language Models: Principles, Taxonomy, Challenges, and Open Questions," ACM Transactions on Information Systems (2024): <https://arxiv.org/abs/2311.05232>.
- Ziwei Ji et al., "Survey of Hallucination in Natural Language Generation," ACM Computing Surveys (2023): <https://dl.acm.org/doi/10.1145/3571730>.
- Stanford Center for Research on Foundation Models — HELM evaluation suite (includes hallucination benchmarks): <https://crfm.stanford.edu/helm/>.

## Chapter 2 — Per-category verification depth

Hallucination categorisation and benchmark surfaces (the empirical basis for the confabulation ranking across categories):

- Stephen Casper et al., "Open Problems and Fundamental Limitations of Reinforcement Learning from Human Feedback" (arXiv 2023): <https://arxiv.org/abs/2307.15217> — explains the training-side mechanisms that produce the fluent-but-wrong pattern.
- Yejin Bang et al., "A Multitask, Multilingual, Multimodal Evaluation of ChatGPT on Reasoning, Hallucination, and Interactivity" (arXiv 2023): <https://arxiv.org/abs/2302.04023>.
- Google DeepMind — SAFE (Search-Augmented Factuality Evaluator) for long-form factuality: <https://deepmind.google/discover/blog/evaluating-factuality-in-long-form-text-generation/>.

Category-specific primary-source conventions:

- For regulatory text (EU AI Act, 2024/1689, consolidated): <https://eur-lex.europa.eu/eli/reg/2024/1689/oj>. Article 50 (transparency obligations) and Article 14 (human oversight) are the two most frequently cited in this module.
- For US federal regulation, the Federal Register publication portal: <https://www.federalregister.gov/>.
- For NIST AI RMF 1.0 (AI 100-1) and the GenAI Profile (AI 600-1): <https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf> and <https://airc.nist.gov/AI_RMF_Knowledge_Base/AI_RMF/Uses/GenAI-Profile>.
- For ISO/IEC 42001:2023 AI management system: <https://www.iso.org/standard/81230.html>.
- For OWASP Top 10 for Large Language Model Applications (including LLM09 — misinformation): <https://owasp.org/www-project-top-10-for-large-language-model-applications/>.

Postmortem and incident surfaces (used in `mod-103` and composed back into Chapter 2's failure-mode library):

- AI Incident Database: <https://incidentdatabase.ai/>.
- OECD.AI Incidents Monitor: <https://oecd.ai/en/incidents>.
- MIT AI Risk Repository: <https://airisk.mit.edu/>.

## Chapter 3 — Demo discipline and the hostile-reviewer pre-flight pass

The deliverable-craft prerequisites the pre-flight checks against:

- Barbara Minto, *The Pyramid Principle: Logic in Writing and Thinking*. Pearson edition: <https://www.pearson.com/en-gb/subject-catalog/p/pyramid-principle-the-logic-in-writing-and-thinking/P200000005086/9780273710516>.
- Cole Nussbaumer Knaflic, *Storytelling with Data*: <https://www.storytellingwithdata.com/books>.
- Edward R. Tufte, *The Visual Display of Quantitative Information*: <https://www.edwardtufte.com/tufte/books_vdqi>.

Review-and-demo canon the hostile-reviewer frame borrows from:

- Google SRE Book — "Postmortem Culture: Learning from Failure": <https://sre.google/sre-book/postmortem-culture/>.
- John Allspaw — "Blameless Post-Mortems": <https://www.etsy.com/codeascraft/blameless-postmortems/>.
- Atul Gawande, *The Checklist Manifesto*. The underlying argument for operationalised checklists under time pressure: <https://atulgawande.com/book/the-checklist-manifesto/>.

Hostile-reviewer prompting references (model-side scaffolding):

- Anthropic — prompt-engineering guide (chain-of-thought, roles, adversarial prompts): <https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview>.
- OpenAI — prompt-engineering best practices: <https://platform.openai.com/docs/guides/prompt-engineering>.

## Chapter 4 — The AI-disclosure norm with the client

Regulatory-side disclosure surfaces the engagement composes with:

- EU AI Act, 2024/1689, Article 50 (transparency obligations for providers and deployers of AI systems): <https://eur-lex.europa.eu/eli/reg/2024/1689/oj>.
- EU AI Act, Article 4 (AI literacy obligations): <https://eur-lex.europa.eu/eli/reg/2024/1689/oj>.
- NIST AI RMF 1.0 — Govern function (GV-5 transparency controls): <https://airc.nist.gov/AI_RMF_Knowledge_Base/Core_And_Profiles/4-sec-Core>.
- Executive Order 14110 (where applicable to US federal contexts) and successor policy documents on AI transparency: <https://www.federalregister.gov/documents/2023/11/01/2023-24283/safe-secure-and-trustworthy-development-and-use-of-artificial-intelligence> (archival — check the current US AI policy page for the live policy).
- UK Government — AI regulation and transparency framing: <https://www.gov.uk/government/publications/implementing-the-uks-ai-regulatory-principles-initial-guidance-for-regulators>.

Vendor-side data-handling references that disclosures point to:

- Anthropic DPA: <https://www.anthropic.com/legal/dpa>. Anthropic privacy: <https://www.anthropic.com/legal/privacy>.
- OpenAI enterprise privacy: <https://openai.com/enterprise-privacy/>.
- Google Cloud DPA (Gemini / Vertex / NotebookLM contexts): <https://cloud.google.com/terms/data-processing-addendum>.
- Microsoft Azure OpenAI data privacy: <https://learn.microsoft.com/en-us/legal/cognitive-services/openai/data-privacy>.
- Meta enterprise and privacy references: <https://www.meta.com/business/privacy/>.
- Perplexity enterprise and privacy: <https://www.perplexity.ai/enterprise>.

Disclosure and transparency craft (how other professions do it):

- AICPA — guidance on auditor's responsibilities regarding technology: <https://us.aicpa.org/interestareas/frc/auditattest/technology>.
- American Bar Association — model rules on competence and technology (including Rule 1.1, Comment 8): <https://www.americanbar.org/groups/professional_responsibility/publications/model_rules_of_professional_conduct/>.

## Chapter 5 — The sign-off chain and provenance ledger

Provenance and audit-trail canon (the engineering side the ledger borrows from):

- NIST AI RMF 1.0 — Manage function and Measure function sub-categories on documentation and traceability: <https://airc.nist.gov/AI_RMF_Knowledge_Base/Core_And_Profiles/4-sec-Core>.
- NIST AI RMF Playbook: <https://airc.nist.gov/AI_RMF_Knowledge_Base/Playbook>.
- ISO/IEC 42001:2023 — AI management system (clauses on documentation and operation): <https://www.iso.org/standard/81230.html>.
- SOC 2 Trust Services Criteria (AICPA) — the broader audit-trail framing the ledger composes with: <https://us.aicpa.org/interestareas/frc/assuranceadvisoryservices/aicpasoc2report>.

Model and dataset provenance references:

- Model Cards (Mitchell et al., 2019): <https://arxiv.org/abs/1810.03993>. The engagement AI inventory is a client-facing cousin of the model card.
- Datasheets for Datasets (Gebru et al., 2018): <https://arxiv.org/abs/1803.09010>.
- Data Statements for Natural Language Processing (Bender & Friedman, 2018): <https://aclanthology.org/Q18-1041/>.

Engineering postmortem-ledger patterns:

- Google SRE — "Postmortem Culture: Learning from Failure": <https://sre.google/sre-book/postmortem-culture/>.
- Honeycomb — observability-side audit patterns: <https://www.honeycomb.io/blog>.

## Chapter 6 — Likierman on judgement

The anchor:

- Andrew Likierman, "The Elements of Good Judgment," *Harvard Business Review*, January–February 2020: <https://hbr.org/2020/01/the-elements-of-good-judgment>. Load-bearing concepts: judgement as distinct from analysis; the six elements — learning, trust, experience, detachment, options, delivery.

Adjacent reading on professional judgement:

- Daniel Kahneman, Olivier Sibony, Cass R. Sunstein, *Noise: A Flaw in Human Judgment*: <https://www.hachettebookgroup.com/titles/daniel-kahneman/noise/9780316451406/>.
- Daniel Kahneman, *Thinking, Fast and Slow*: <https://us.macmillan.com/books/9780374533557/thinkingfastandslow>.
- Philip E. Tetlock, Dan Gardner, *Superforecasting: The Art and Science of Prediction*: <https://www.penguinrandomhouse.com/books/227815/superforecasting-by-philip-e-tetlock-and-dan-gardner/>.
- Gary Klein, *Sources of Power: How People Make Decisions*: <https://mitpress.mit.edu/9780262534291/sources-of-power/>.

Consulting-canon references on judgement as craft (reused from `mod-101` and `mod-102`):

- Ethan M. Rasiel, Paul N. Friga, *The McKinsey Mind*: <https://www.mheducation.com/highered/product/mckinsey-mind-rasiel-friga/9780071374293.html>.
- Marc P. Cosentino, *Case in Point: Complete Case Interview Preparation*: <https://www.caseinpoint.com/books.html>.

## Chapter 7 — Dell'Acqua *et al.* and the AI-at-work literature

The consulting-specific anchor (repeated from Chapter 1 for prominence):

- Fabrizio Dell'Acqua, Edward McFowland III, Ethan R. Mollick, Hila Lifshitz-Assaf, Katherine C. Kellogg, Saran Rajendran, Lisa Krayer, François Candelon, Karim R. Lakhani, "Navigating the Jagged Technological Frontier: Field Experimental Evidence of the Effects of AI on Knowledge Worker Productivity and Quality," HBS Working Paper 24-013 (2023). HBS page: <https://www.hbs.edu/faculty/Pages/item.aspx?num=64700>. SSRN: <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4573321>.

The adjacent AI-at-work papers:

- Erik Brynjolfsson, Danielle Li, Lindsey R. Raymond, "Generative AI at Work," NBER Working Paper 31161 (2023): <https://www.nber.org/papers/w31161>. Peer-reviewed version subsequently published; see author page for the current citation.
- Shakked Noy, Whitney Zhang, "Experimental evidence on the productivity effects of generative artificial intelligence," *Science* (2023): <https://www.science.org/doi/10.1126/science.adh2586>.
- Sida Peng, Eirini Kalliamvakou, Peter Cihon, Mert Demirer, "The Impact of AI on Developer Productivity: Evidence from GitHub Copilot" (arXiv:2302.06590): <https://arxiv.org/abs/2302.06590>.
- Albert Ziegler et al., "Measuring GitHub Copilot's Impact on Productivity," *Communications of the ACM* (2024): <https://cacm.acm.org/research/measuring-github-copilots-impact-on-productivity/>.

Ongoing survey material relevant to the module (used lightly; always read the methodology section):

- McKinsey Global Survey, *The State of AI*: <https://www.mckinsey.com/capabilities/quantumblack/our-insights/the-state-of-ai>.
- BCG, *AI at Work*: <https://www.bcg.com/publications/2024/ai-at-work-friend-and-foe>.
- Deloitte, *State of Generative AI in the Enterprise*: <https://www2.deloitte.com/us/en/pages/consulting/articles/state-of-generative-ai-in-enterprise.html>.
- MIT Sloan Management Review, *AI & Business Strategy* topic page: <https://sloanreview.mit.edu/topic/artificial-intelligence-and-business-strategy/>.
- Stanford Institute for Human-Centered AI — AI Index Report: <https://aiindex.stanford.edu/report/>.

Ethan Mollick's ongoing work on AI-at-work patterns (the author on Dell'Acqua *et al.* whose public writing extends the paper):

- Ethan Mollick's Substack, *One Useful Thing*: <https://www.oneusefulthing.org/>.
- Ethan Mollick, *Co-Intelligence: Living and Working with AI*: <https://www.penguinrandomhouse.com/books/740806/co-intelligence-by-ethan-mollick/>.

## Cross-references into other modules in this track

- Chapter 2's per-category policy is operationalised per phase in `mod-103` (research triangulation), `mod-104` (raw-quote provenance), and `mod-105` (number verification).
- Chapter 3's pre-flight is composed with `mod-106`'s deliverable-craft chapter on the hostile-reviewer prompt and the exec-memo bar.
- Chapter 4's disclosure script composes with `mod-108` Chapters 1 (DPAs) and 7 (AI inventory).
- Chapter 5's ledger composes with `mod-111`'s handover artifact, where the ledger ships to the in-house AI Enablement Lead.
- Chapter 7's jagged-frontier reading is the empirical foundation reused in `mod-110` for engagement-economics defensibility.

## Cross-references to sibling role tracks

- IC-level number verification, notebook-side provenance, and honest-uncertainty communication: [`ai-augmented-analyst`](https://github.com/ai-workforce-curriculum/ai-augmented-analyst-learning) (level 20).
- Engineered evaluation harness, judge-model design, and hallucination-benchmark depth: [`ai-eval-engineer`](https://github.com/ai-engineering-curriculum/ai-eval-engineer-learning) (level 30).
- Engineered-risk red-team and guardrail depth: [`ai-risk-engineer`](https://github.com/ai-governance-curriculum/ai-risk-engineer-learning) (level 25).
- Control-library architecture and governance-program leadership (client-side): [`senior-ai-governance-architect`](https://github.com/ai-governance-curriculum/senior-ai-governance-architect-learning) (level 50) and [`head-of-ai-governance`](https://github.com/ai-governance-curriculum/head-of-ai-governance-learning) (level 60).
- In-house multi-year execution the engagement hands off to: [`ai-enablement-lead`](https://github.com/ai-workforce-curriculum/ai-enablement-lead-learning) (level 45).
