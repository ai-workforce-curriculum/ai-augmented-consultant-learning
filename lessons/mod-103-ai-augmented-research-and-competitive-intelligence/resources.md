# Resources — mod-103: AI-Augmented Desktop Research and Competitive Intelligence

Primary sources for the five chapters in this module. Grouped by chapter. Every reference is a public, canonical source; where a specific chapter / clause / finding is load-bearing, it is called out.

Shared across all chapters:

- Barbara Minto, *The Pyramid Principle: Logic in Writing and Thinking*. Pearson edition: <https://www.pearson.com/en-gb/subject-catalog/p/pyramid-principle-the-logic-in-writing-and-thinking/P200000005086/9780273710516>. Load-bearing: the "governing thought" and the exhibit-footnote discipline that carries sources to the reader; MECE as the structural bar for research scoping.
- Ethan M. Rasiel and Paul N. Friga, *The McKinsey Mind*. McGraw-Hill: <https://www.mheducation.com/highered/product/mckinsey-mind-rasiel-friga/9780071374293.html>. Load-bearing: the research-as-service-to-hypothesis cadence; the engagement-partner audit question ("how did this claim reach the deck?") that the research log answers.
- Andrew Likierman, "The Elements of Good Judgment," *Harvard Business Review*, Jan–Feb 2020: <https://hbr.org/2020/01/the-elements-of-good-judgment>. Load-bearing: the "delivery" element — judgement observable in how you present what you do and do not know (every chapter); detachment and spot-audit discipline (Chapter 5).
- Fabrizio Dell'Acqua, Edward McFowland III, Ethan R. Mollick, Hila Lifshitz-Assaf, Katherine C. Kellogg, Saran Rajendran, Lisa Krayer, François Candelon, Karim R. Lakhani, "Navigating the Jagged Technological Frontier: Field Experimental Evidence of the Effects of AI on Knowledge Worker Productivity and Quality," Harvard Business School Working Paper 24-013 (2023). HBS: <https://www.hbs.edu/faculty/Pages/item.aspx?num=64700>. SSRN: <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4573321>. Load-bearing: confidence-without-accuracy on complex business tasks (every chapter); centaur / cyborg patterns inform the commissioning-not-chatting discipline (Chapter 1); productivity-gain claims must be honest about which tasks sit on which side of the frontier (all chapters).

## Chapter 1 — Commissioning the AI research-assistant stack

Provider-side primary documentation (vendors rename features; check these at the start of every engagement):

- Anthropic, *Build with Claude — Prompt Engineering Overview*: <https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview>. Load-bearing: the four-part prompt shape used throughout the module (role / context / task / constraints).
- Anthropic, *Build with Claude — Tool Use*: <https://docs.anthropic.com/en/docs/build-with-claude/tool-use>. Supporting reference for Claude's agentic retrieval shape.
- Anthropic, *Build with Claude — Citations*: <https://docs.anthropic.com/en/docs/build-with-claude/citations>. Load-bearing: provider-side support for grounded citation that NotebookLM-style prompts rely on.
- OpenAI, *Prompting Best Practices*: <https://platform.openai.com/docs/guides/prompt-engineering>. Load-bearing: "ask for N candidates" and "flat list, do not pre-structure" style constraints used in the widen-pass prompt (Shape C).
- OpenAI Help Center, *Deep Research FAQ*: <https://help.openai.com/en/articles/10500283-deep-research-faq>. Load-bearing: provider-side description of ChatGPT Deep Research's retrieval and synthesis.
- Google, *Prompting Guide (Gemini API)*: <https://ai.google.dev/gemini-api/docs/prompting-strategies>. Supporting reference for Gemini prompt-shape guidance.
- Google, *Gemini Deep Research*: <https://blog.google/products/gemini/google-gemini-deep-research/>. Provider-side description of the Deep Research research-plan flow in Gemini.
- Google, *NotebookLM*: <https://notebooklm.google/>. Product overview; the corpus-grounded prompt shape (Shape B) is anchored on NotebookLM's grounding model.
- Perplexity, *Documentation*: <https://docs.perplexity.ai/>. Provider-side description of Perplexity's retrieval, models, and citation behaviour; Deep Research product page: <https://www.perplexity.ai/hub/blog/introducing-perplexity-deep-research>.

Research on AI research-assistant behaviour that shapes the commissioning discipline:

- Dell'Acqua *et al.* (above). Load-bearing for the plural-stack argument and the "do not trust any one tool past its frontier" discipline.

Classical research-methods anchoring (assumed baseline — see [`PREREQUISITES.md`](../../PREREQUISITES.md)):

- Wayne C. Booth, Gregory G. Colomb, Joseph M. Williams *et al.*, *The Craft of Research*, 4th ed. University of Chicago Press: <https://press.uchicago.edu/ucp/books/book/chicago/C/bo23533671.html>. Load-bearing: primary-source preference, triangulation across sources, the research question as the unit of scope.

## Chapter 2 — Source triangulation and the verification loop

Classical citation and verification canon:

- Booth *et al.*, *The Craft of Research* (above). Chapters on sources and evidence.
- Kate L. Turabian, *A Manual for Writers of Research Papers, Theses, and Dissertations*, 9th ed. University of Chicago Press: <https://press.uchicago.edu/ucp/books/book/chicago/M/bo29395014.html>. Load-bearing: citation specificity at the page / passage level — the exhibit-footnote discipline is a consulting instantiation of this.

The empirical case that the verification loop is not optional:

- Dell'Acqua *et al.* (above). "Outside-the-frontier" task underperformance when participants accepted AI output uncritically; the archetype of the failure mode the loop prevents.
- Ziwei Ji, Nayeon Lee, Rita Frieske, Tiezheng Yu, Dan Su, Yan Xu, Etsuko Ishii, Yejin Bang, Andrea Madotto, Pascale Fung, "Survey of Hallucination in Natural Language Generation," *ACM Computing Surveys* 55(12), 2023, doi:10.1145/3571730. Open-access on arXiv: <https://arxiv.org/abs/2202.03629>. Load-bearing: a broad survey of hallucination categories in LM outputs; the categories informing [Chapter 3](03-the-ai-confabulation-risk-register.md).
- Stephanie Lin, Jacob Hilton, Owain Evans, "TruthfulQA: Measuring How Models Mimic Human Falsehoods," *ACL 2022*: <https://aclanthology.org/2022.acl-long.229/>. arXiv: <https://arxiv.org/abs/2109.07958>. Load-bearing: an empirical benchmark on model truthfulness under natural prompts; evidence that fluency does not imply factuality.

Primary-source infrastructure the verification loop consumes:

- U.S. SEC EDGAR: <https://www.sec.gov/edgar/search-and-access>. Load-bearing: the primary-source anchor for U.S. company filings cited in a deliverable.
- Internet Archive — Wayback Machine: <https://web.archive.org/>. Load-bearing: archive-of-record for URL-rot sub-case of the verification loop.
- CrossRef DOI resolver: <https://www.crossref.org/>. Load-bearing: canonical resolution of peer-reviewed research citations.

## Chapter 3 — The AI-confabulation risk register

Hallucination and confabulation taxonomy:

- Ji *et al.* (above). Canonical survey used to structure the categories in the register.
- Lin, Hilton, Evans (above). TruthfulQA; informs the general-paraphrase vs. recent-numbers category split.
- Emily M. Bender, Timnit Gebru, Angelina McMillan-Major, Shmargaret Shmitchell, "On the Dangers of Stochastic Parrots: Can Language Models Be Too Big?" *FAccT 2021*: <https://dl.acm.org/doi/10.1145/3442188.3445922>. Load-bearing: the mechanism-level argument that fluency is not grounding, which underpins the per-category depth decisions.

Sycophancy and user-framing sensitivity:

- Ethan Perez *et al.*, "Discovering Language Model Behaviors with Model-Written Evaluations," Anthropic, 2022, arXiv:2212.09251: <https://arxiv.org/abs/2212.09251>. Load-bearing: evidence that RLHF-trained models display sycophancy as a measurable behaviour.
- Mrinank Sharma *et al.*, "Towards Understanding Sycophancy in Language Models," Anthropic, 2023, arXiv:2310.13548: <https://arxiv.org/abs/2310.13548>. Load-bearing: mechanistic account of sycophancy; informs the "do not prompt for a confident figure when uncertainty is honest" discipline.
- Miles Turpin *et al.*, "Language Models Don't Always Say What They Think: Unfaithful Explanations in Chain-of-Thought Prompting," 2023, arXiv:2305.04388: <https://arxiv.org/abs/2305.04388>. Load-bearing: the model's surface reasoning may not reflect its actual basis; a reason to verify against sources rather than against the model's self-explanation.

Confabulation of citations and references, specifically:

- Lakshmi Nair *et al.* and related empirical reporting of fabricated citations in LLM outputs across legal and medical settings. See *Mata v. Avianca, Inc.*, 22-cv-1461 (S.D.N.Y. 2023) as a landmark incident: U.S. District Court opinion and sanctions order via <https://www.courtlistener.com/docket/63107798/mata-v-avianca-inc/>. Load-bearing: concrete illustration of the fabricated-citation failure in a live professional setting; directly motivates the primary-source verification rule in [Chapter 2](02-source-triangulation-and-the-verification-loop.md).

Governance-side framing of hallucination risk management:

- NIST AI Risk Management Framework 1.0 (AI 100-1): <https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf>. Supporting reference for the "measure" and "manage" functions as the frame for per-category verification depth.
- NIST AI RMF Generative AI Profile (AI 600-1): <https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf>. Load-bearing: the GenAI-specific risk taxonomy, including confabulation (hallucination) as a named risk category.
- OWASP Top 10 for Large Language Model Applications: <https://genai.owasp.org/llm-top-10/>. Load-bearing: LLM01 (prompt injection) and LLM09 (misinformation / hallucination) as named risks motivating the register.

## Chapter 4 — Competitive landscape sweep and prune

Classical competitive-strategy framing (assumed baseline; cited for continuity):

- Michael E. Porter, *Competitive Strategy: Techniques for Analyzing Industries and Competitors*. Free Press: <https://www.simonandschuster.com/books/Competitive-Strategy/Michael-E-Porter/9780684841489>. Load-bearing: the five-forces frame that direct / adjacent / analogue bands implicitly draw on.
- Michael E. Porter, "What Is Strategy?" *Harvard Business Review*, Nov–Dec 1996: <https://hbr.org/1996/11/what-is-strategy>. Load-bearing: positioning logic that informs axis choice in the two-axis chart.
- Clayton M. Christensen, *The Innovator's Dilemma*. Harvard Business Review Press: <https://store.hbr.org/product/the-innovator-s-dilemma-when-new-technologies-cause-great-firms-to-fail/8963>. Load-bearing: adjacency and disruption framing that motivates the adjacent-players band.

Modern applied references for competitive-landscape craft:

- Cole Nussbaumer Knaflic, *Storytelling with Data*: <https://www.storytellingwithdata.com/books>. Load-bearing: the "fewer logos, sharper point" exhibit discipline Chapter 4 names.
- Edward R. Tufte, *The Visual Display of Quantitative Information*: <https://www.edwardtufte.com/tufte/books_vdqi>. Supporting reference on data-ink and axis design.

Provider-side tooling (as in Chapter 1):

- Perplexity Deep Research product page: <https://www.perplexity.ai/hub/blog/introducing-perplexity-deep-research>.
- Gemini Deep Research: <https://blog.google/products/gemini/google-gemini-deep-research/>.
- Claude (web search / research): <https://www.anthropic.com/claude>.
- NotebookLM: <https://notebooklm.google/>.

## Chapter 5 — The research charter and the research log

Classical audit-trail canon:

- Minto, *The Pyramid Principle* (above). The pyramid requires that every assertion be supported — the research log is the engagement-scale instantiation of that discipline.
- Rasiel and Friga, *The McKinsey Mind* (above). The partner-audit cadence that the charter and log serve.

Reproducibility and audit-trail analogues in adjacent fields:

- Victoria Stodden *et al.*, "Enhancing reproducibility for computational methods," *Science* 354(6317), 2016, doi:10.1126/science.aah6168. Load-bearing: the "reproducibility packet" discipline — code, data, environment, methods — that the research charter + log adapt to desktop research.
- Center for Open Science, pre-registration overview: <https://www.cos.io/initiatives/prereg>. Load-bearing: committing the research plan before the research starts — the scientific-practice analog of the charter.
- Brian A. Nosek *et al.*, "The preregistration revolution," *PNAS* 115(11), 2018, doi:10.1073/pnas.1708274114. Open-access: <https://www.pnas.org/doi/10.1073/pnas.1708274114>. Supporting evidence on how pre-registration shifts the balance of confirmatory vs. exploratory work.

Governance-side framing of research provenance and AI-use disclosure:

- NIST AI RMF 1.0 (above). Load-bearing: the "govern" and "map" functions as the organisational frame for the charter.
- NIST AI RMF GenAI Profile (above). Load-bearing: explicit guidance on documenting generative-AI use, which the research log operationalises at engagement scale.
- EU AI Act (Regulation 2024/1689), Article 50 (transparency obligations), Official Journal L series: <https://eur-lex.europa.eu/eli/reg/2024/1689/oj>. Supporting reference for the AI-use disclosure norm the charter encodes.

## Forward references to other modules in this track

Where this module touches a topic depth lives in another module:

- Research questions sourced from the issue tree, plus the widen-and-prune move that the triangulation discipline here instantiates at the tool-selection layer → [`mod-102`](../mod-102-hypothesis-driven-consulting-with-ai-copilots/).
- AI-assisted thematic coding of interview corpora (where Shape B corpus-grounded prompts move from NotebookLM public corpora to live interview transcripts under consent and supervision) → [`mod-104`](../mod-104-ai-augmented-interviews-and-qualitative-synthesis/).
- Verified-numbers discipline — the per-number instantiation of Chapter 3's register, with reproducible analytical paths and sensitivity ranges carried to exhibits → [`mod-105`](../mod-105-ai-augmented-quantitative-analysis-and-modelling/).
- Deliverable craft — hostile-reviewer pre-flight that reads the research log; the "so what" layered on top of verified facts → [`mod-106`](../mod-106-ai-augmented-deliverable-craft/).
- Client-side AI policy, DPA posture, and tool-provider scope that the charter reconciles against → [`mod-108`](../mod-108-client-side-ai-policy-and-vendor-selection/).
- Honest uncertainty, demo discipline, anti-hallucination, and the engagement-team sign-off chain the charter encodes → [`mod-109`](../mod-109-honest-uncertainty-and-anti-hallucination/).
- Engagement economics implication of the verification budget set by the risk register → [`mod-110`](../mod-110-engagement-economics-and-ai-leverage/).
- Handover of the research charter and log to the client's in-house AI Transformation Lead → [`mod-111`](../mod-111-change-management-for-client-side-ai-adoption/).
