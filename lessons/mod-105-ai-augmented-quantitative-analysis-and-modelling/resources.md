# Resources — mod-105: AI-Augmented Quantitative Analysis, Modelling, and Market Sizing

Primary sources for the five chapters. Grouped by chapter. Every reference is a public, canonical source; where a specific chapter / clause / finding is load-bearing, it is called out. Legal and regulatory references are canonical pointers — in a real engagement, the client's legal team is the authority on the applicable regime.

## Shared across all chapters

- Barbara Minto, *The Pyramid Principle: Logic in Writing and Thinking*. Pearson edition: <https://www.pearson.com/en-gb/subject-catalog/p/pyramid-principle-the-logic-in-writing-and-thinking/P200000005086/9780273710516>. Load-bearing: every number on a slide is traceable; the pyramid support that the Chapter-2 workpaper chain instantiates.
- Ethan M. Rasiel and Paul N. Friga, *The McKinsey Mind*. McGraw-Hill: <https://www.mheducation.com/highered/product/mckinsey-mind-rasiel-friga/9780071374293.html>. Load-bearing: hypothesis-service cadence that the quant workstream serves; the partner-review walk-back discipline that Chapter 2 formalises.
- Victor Cheng, *Case Interview Secrets*. Innovation Press: <https://www.caseinterview.com/case-interview-secrets>. Supporting: standard sizing and driver-tree shapes carried into the AI-commissioning patterns.
- Andrew Likierman, "The Elements of Good Judgment," *Harvard Business Review*, Jan–Feb 2020: <https://hbr.org/2020/01/the-elements-of-good-judgment>. Load-bearing: the "delivery" element — judgement observable in how you present what you know and what you do not know — is the ethical core of Chapter 4's uncertainty discipline.
- Fabrizio Dell'Acqua *et al.*, "Navigating the Jagged Technological Frontier: Field Experimental Evidence of the Effects of AI on Knowledge Worker Productivity and Quality," Harvard Business School Working Paper 24-013 (2023). HBS: <https://www.hbs.edu/faculty/Pages/item.aspx?num=64700>. SSRN: <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4573321>. Load-bearing: AI-using consultants were specifically more confident on outputs, including on tasks where the model was wrong; evidence for why "AI proposes, consultant verifies" is the operating mode across all chapters and for why Chapter 4's uncertainty discipline matters more under AI leverage.

## Chapter 1 — Commissioning AI-drafted quantitative analysis

Classical quantitative-consulting canon (assumed baseline — see [`PREREQUISITES.md`](../../PREREQUISITES.md)):

- Ethan M. Rasiel, *The McKinsey Way*. McGraw-Hill: <https://www.mheducation.com/highered/product/mckinsey-way-rasiel/9780070534483.html>. Load-bearing: the structured decomposition pattern that Shape P1 operates on.
- Marc Cosentino, *Case in Point*, 10th ed. Burgee Press: <https://caseinpoint.com/case-in-point-complete-case-interview-preparation/>. Supporting: the sizing move and the back-of-envelope discipline the Shape P1 / P2 sequence specialises.
- Stephen G. Powell and Kenneth R. Baker, *Management Science: The Art of Modeling with Spreadsheets*, 5th ed. Wiley: <https://www.wiley.com/en-us/Management+Science%3A+The+Art+of+Modeling+with+Spreadsheets%2C+5th+Edition-p-9781119298366>. Load-bearing: craft of model-building — the "structure first, numbers second" discipline the Chapter maps onto AI commissioning.
- Thomas E. Copeland, J. Fred Weston, and Kuldeep Shastri, *Financial Theory and Corporate Policy*, 4th ed. Pearson: <https://www.pearson.com/en-us/subject-catalog/p/financial-theory-and-corporate-policy/P200000005975/9780321127211>. Supporting: foundational financial-modelling vocabulary.

AI-tool primary documentation (vendors rename features; check these at the start of every engagement):

- Anthropic, *Build with Claude — Prompt Engineering Overview*: <https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview>. Load-bearing: the four-part prompt shape (role / context / task / constraints) used across Shapes P1–P4.
- Anthropic, *Build with Claude — Code Execution*: <https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/code-execution-tool>. Supporting: in-chat code execution that lets Shape P2 run arithmetic the consultant can inspect.
- OpenAI, *Prompting Best Practices*: <https://platform.openai.com/docs/guides/prompt-engineering>. Supporting: "ask for N candidates" and "do not pre-structure" moves that Shape P1 uses.
- OpenAI, *Advanced Data Analysis (previously Code Interpreter)* in ChatGPT: <https://help.openai.com/en/articles/8437071-data-analysis-with-chatgpt>. Supporting: Python-execution surface for Shape P2.
- Google, *Prompting Guide (Gemini API)*: <https://ai.google.dev/gemini-api/docs/prompting-strategies>. Supporting: Gemini-specific prompt-shape guidance.
- Google, *Gemini Code Execution*: <https://ai.google.dev/gemini-api/docs/code-execution>. Supporting: in-chat code execution for Shape P2.
- Microsoft, *Copilot in Excel*: <https://support.microsoft.com/en-us/copilot-excel>. Supporting: spreadsheet-native AI commissioning surface.
- Google, *Gemini in Sheets*: <https://workspace.google.com/solutions/ai/>. Supporting: spreadsheet-native AI commissioning surface.

Cross-module anchors used in this chapter:

- [`mod-101/02`](../mod-101-role-ladder-and-engagement-contract/02-the-operating-contract-classical-canon-plus-ai-augmented-specifics.md) — engagement charter one-liner that anchors the business question.
- [`mod-102/01`](../mod-102-hypothesis-driven-consulting-with-ai-copilots/01-issue-trees-and-driver-trees-with-ai-generated-candidate-branches.md) — issue trees and driver trees that quant workstreams serve.
- [`mod-102/03`](../mod-102-hypothesis-driven-consulting-with-ai-copilots/03-hypothesis-pre-wiring-with-expected-signal-lists.md) — hypothesis pre-wiring that Chapter-4 scenarios instantiate.
- [`mod-102/04`](../mod-102-hypothesis-driven-consulting-with-ai-copilots/04-the-model-as-sceptic-disconfirming-evidence-and-counter-hypothesis-prompting.md) — the model-as-sceptic pattern specialised in Shape P3.
- [`mod-103/01`](../mod-103-ai-augmented-research-and-competitive-intelligence/01-commissioning-the-ai-research-assistant-stack.md) — Shape B carries to grounded source read-back in the verification loop.

## Chapter 2 — The number-verification discipline

Classical audit / evidence canon (ancestry):

- PCAOB Auditing Standard AS 1105, *Audit Evidence*: <https://pcaobus.org/oversight/standards/auditing-standards/details/AS1105>. Load-bearing (as ancestry): the sufficiency-and-appropriateness framing for evidence that consulting verification inherits at a lower formality.
- Institute of Internal Auditors, *International Professional Practices Framework (IPPF)* standards: <https://www.theiia.org/en/standards/>. Supporting: reperformance as a verification technique.
- FASB *Conceptual Framework for Financial Reporting* — Statement of Financial Accounting Concepts No. 8, Chapter 3 on *Qualitative Characteristics of Useful Financial Information* (including verifiability): <https://www.fasb.org/page/showpdf?path=Concepts_Statement_8_FINAL.pdf>. <!-- needs-research: confirm stable canonical URL at FASB after any portal migration --> Supporting: verifiability as a qualitative characteristic.

AI-specific hallucination / confabulation taxonomy:

- Ziwei Ji *et al.*, "Survey of Hallucination in Natural Language Generation," *ACM Computing Surveys* 55(12), 2023, doi:10.1145/3571730. arXiv: <https://arxiv.org/abs/2202.03629>. Load-bearing: hallucination categories that the Chapter-2 AI-specific quant-failure taxonomy specialises.
- Stephanie Lin, Jacob Hilton, Owain Evans, "TruthfulQA," *ACL 2022*: <https://aclanthology.org/2022.acl-long.229/>. arXiv: <https://arxiv.org/abs/2109.07958>. Supporting: evidence that fluency is not factuality — specialised here to numbers.
- Mrinank Sharma *et al.*, "Towards Understanding Sycophancy in Language Models," Anthropic, 2023, arXiv:2310.13548: <https://arxiv.org/abs/2310.13548>. Supporting: sycophancy as a reason not to accept self-reported "I verified this".

Cross-module anchors used in this chapter:

- [`mod-103/02`](../mod-103-ai-augmented-research-and-competitive-intelligence/02-source-triangulation-and-the-verification-loop.md) — the verification invariant specialised here to numbers.
- [`mod-103/03`](../mod-103-ai-augmented-research-and-competitive-intelligence/03-the-ai-confabulation-risk-register.md) — the per-category confabulation depth register that sets the verification budget for quant workstreams.
- [`mod-103/05`](../mod-103-ai-augmented-research-and-competitive-intelligence/05-the-research-charter-and-the-research-log.md) — the research-log shape that the workpaper column schema parallels.

## Chapter 3 — The consulting analysis patterns

Pattern-specific canonical references (assumed baseline — see [`PREREQUISITES.md`](../../PREREQUISITES.md)):

- Victor Cheng (above) and Marc Cosentino (above). Load-bearing: Pattern 1 sizing, Pattern 4 breakeven.
- John S. Hammond, Ralph L. Keeney, and Howard Raiffa, *Smart Choices: A Practical Guide to Making Better Decisions*. Harvard Business Review Press: <https://store.hbr.org/product/smart-choices-a-practical-guide-to-making-better-decisions/4134>. Supporting: structured-decision framing for Pattern 6 (NPV with scenario bands).
- Tim Koller, Marc Goedhart, and David Wessels, *Valuation: Measuring and Managing the Value of Companies* (University Edition), 7th ed. Wiley: <https://www.wiley.com/en-us/Valuation%3A+Measuring+and+Managing+the+Value+of+Companies%2C+University+Edition%2C+7th+Edition-p-9781119611868>. Load-bearing: Pattern 6 DCF discipline and the terminal-value / WACC framing.
- Aswath Damodaran, *Investment Valuation: Tools and Techniques for Determining the Value of Any Asset*, 3rd ed. Wiley: <https://www.wiley.com/en-us/Investment+Valuation%3A+Tools+and+Techniques+for+Determining+the+Value+of+Any+Asset%2C+3rd+Edition-p-9781118011522>. Supporting: scenario / Monte Carlo / decision-tree treatments of valuation under uncertainty; terminal-value calibration.
- Robert C. Higgins, *Analysis for Financial Management*, 13th ed. McGraw-Hill: <https://www.mheducation.com/highered/product/analysis-for-financial-management-higgins/M9781260772364.html>. Supporting: driver-tree P&L vocabulary (Pattern 2) and the gross / contribution / operating margin distinctions that Pattern 4 depends on.
- Michael E. Porter, *Competitive Strategy*. Free Press: <https://www.simonandschuster.com/books/Competitive-Strategy/Michael-E-Porter/9780684841489>. Supporting: the industry-economics framing that Pattern 3 waterfall categorisation inherits.

Specific AI-tool support for these patterns:

- Anthropic, *Build with Claude — Tool Use* (incl. code execution): <https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/overview>. Supporting: patterns P2–P6 arithmetic layer.
- OpenAI, *ChatGPT with Advanced Data Analysis* (above). Supporting: in-chat Python for Patterns 1, 4, 6.

Cross-module anchors used in this chapter:

- [`mod-102/01`](../mod-102-hypothesis-driven-consulting-with-ai-copilots/01-issue-trees-and-driver-trees-with-ai-generated-candidate-branches.md) — the tree-decomposition move that Patterns 1 and 2 instantiate at the numeric layer.
- [`mod-103/03`](../mod-103-ai-augmented-research-and-competitive-intelligence/03-the-ai-confabulation-risk-register.md) — sector-specific confabulation risks per pattern.

## Chapter 4 — Honest uncertainty bands in quantitative exhibits

Uncertainty-in-decision canon:

- Andrew Likierman (above). Load-bearing: the "delivery" element of judgement — judgement observable in how you present what you know and what you do not know.
- Daniel Kahneman, *Thinking, Fast and Slow*. Farrar, Straus and Giroux: <https://us.macmillan.com/books/9780374533557/thinkingfastandslow>. Supporting: overconfidence and the planning fallacy — the cognitive reason point-estimates feel sharper than they deserve.
- Philip E. Tetlock and Dan Gardner, *Superforecasting: The Art and Science of Prediction*. Crown: <https://www.penguinrandomhouse.com/books/227815/superforecasting-by-philip-e-tetlock-and-dan-gardner/>. Supporting: calibrated-probability vocabulary that the confidence qualifier draws on.
- Aswath Damodaran, "Probabilistic Approaches: Scenario Analysis, Decision Trees and Simulations": <https://pages.stern.nyu.edu/~adamodar/pdfiles/papers/probabilistic.pdf>. <!-- needs-research: confirm stable canonical URL at NYU Stern after any portal migration --> Load-bearing: the taxonomy of sensitivity vs. scenario vs. Monte Carlo that Chapter 4 specialises.
- Spyros Makridakis, "The Forthcoming Artificial Intelligence (AI) Revolution: Its Impact on Society and Firms," *Futures* 90, 2017: <https://doi.org/10.1016/j.futures.2017.03.006>. Supporting: AI-era implications for forecasting and uncertainty communication.

Exhibit craft (also referenced across the consultant track):

- Edward R. Tufte, *The Visual Display of Quantitative Information*, 2nd ed. Graphics Press: <https://www.edwardtufte.com/tufte/books_vdqi>. Load-bearing: data-ink discipline on the uncertainty exhibit.
- Cole Nussbaumer Knaflic, *Storytelling with Data*. Wiley: <https://www.storytellingwithdata.com/books>. Load-bearing: headline-is-the-point discipline that the band-as-headline move specialises for uncertainty.
- Stephen Few, *Information Dashboard Design*, 2nd ed. Analytics Press: <https://www.perceptualedge.com/library.php>. Supporting: band and range visualisations.
- William S. Cleveland, *The Elements of Graphing Data*. Hobart Press: <https://www.stat.purdue.edu/~wsc/>. Supporting: perceptual accuracy of chart forms used for scenario bands.

Cross-module anchors used in this chapter:

- [`mod-102/03`](../mod-102-hypothesis-driven-consulting-with-ai-copilots/03-hypothesis-pre-wiring-with-expected-signal-lists.md) — hypothesis pre-wiring that the scenario stories instantiate.
- [`mod-106`](../mod-106-ai-augmented-deliverable-craft/) — the hostile-reviewer pre-flight that this chapter's Shape-P3-on-the-exhibit step anticipates at the quant layer.
- [`mod-109`](../mod-109-honest-uncertainty-and-anti-hallucination/) — the engagement-team sign-off chain and demo-discipline that this chapter's band exhibits feed into.

## Chapter 5 — Build-vs-commission and delegation

Role-ladder anchoring:

- [`mod-101/01`](../mod-101-role-ladder-and-engagement-contract/01-level-30-scope-and-the-ladder-around-you.md) — the level-30 scope and the ladder around; this chapter is the quant-shape instantiation.
- `ai-augmented-analyst` learning track at level 20 — the home for IC-level analytical craft, AI-assisted notebooks, SQL / dbt / Python depth, reproducibility pipelines. <!-- needs-research: once the ai-augmented-analyst track's modules are authored, replace with specific chapters where the notebook-agent, SQL-depth, and reproducibility disciplines live. -->
- `ai-assisted-software-engineer` learning track at level 20 (AI Engineering family) — the home for AI-assisted engineering (Cursor / Claude Code / Copilot) at IC level. <!-- needs-research: once the ai-assisted-software-engineer track's modules are authored, replace with specific chapters relevant to engagement-time prototype commissioning. -->
- `applied-ai-engineer` learning track at level 30 (AI Engineering family) — the home for AI-application-layer IC work: RAG, agents, eval, production deployment. <!-- needs-research: once the applied-ai-engineer track's modules are authored, replace with specific chapters relevant to engagement-time AI-system commissioning. -->

Consulting-firm operating patterns (ancestry for the commission-and-review discipline):

- David H. Maister, *Managing the Professional Service Firm*. Free Press: <https://www.simonandschuster.com/books/Managing-The-Professional-Service-Firm/David-H-Maister/9780684834313>. Load-bearing: the leverage model (finders / minders / grinders) and the economics of commissioning down.
- David H. Maister, Charles H. Green, and Robert M. Galford, *The Trusted Advisor*. Free Press: <https://www.simonandschuster.com/books/The-Trusted-Advisor/David-H-Maister/9780743212342>. Supporting: the adviser posture that the consultant retains across delegations.

AI-coding IC-level references (for the engineer-commission sections):

- Anthropic, *Claude Code* overview: <https://docs.anthropic.com/en/docs/claude-code/overview>. Supporting: the AI-assisted-engineering surface the Chapter-5 engineer commissions typically use.
- Cursor, *Cursor Docs*: <https://docs.cursor.com/>. Supporting: AI-assisted IDE surface for engineer commissions.
- GitHub, *Copilot in GitHub*: <https://docs.github.com/en/copilot>. Supporting: AI-assisted engineering surface.

Cross-module anchors used in this chapter:

- [`mod-110`](../mod-110-engagement-economics-and-ai-leverage/) — the engagement-economics depth read on the delegation-economics implications this chapter sets up.
- [`mod-108`](../mod-108-client-side-ai-policy-and-vendor-selection/) — the vendor-and-data-handling posture that gates which engineer commissions can run on client data at all.

## Forward references to other modules in this track

Where this module touches a topic whose depth lives elsewhere:

- Issue trees, hypotheses, and model-as-sceptic patterns the quant workstream serves → [`mod-102`](../mod-102-hypothesis-driven-consulting-with-ai-copilots/).
- Source triangulation, verification loop, confabulation risk register that the Chapter-2 workpaper specialises → [`mod-103`](../mod-103-ai-augmented-research-and-competitive-intelligence/).
- Interview-surfaced quantitative hints that land here as hypotheses to size → [`mod-104`](../mod-104-ai-augmented-interviews-and-qualitative-synthesis/).
- Exhibit craft and hostile-reviewer pre-flight that consumes the quant exhibits → [`mod-106`](../mod-106-ai-augmented-deliverable-craft/).
- Client-side AI policy, vendor DPAs, approved-tool list that gates where a model can be drafted → [`mod-108`](../mod-108-client-side-ai-policy-and-vendor-selection/).
- Honest-uncertainty discipline across the engagement team, demo-discipline, sign-off chain → [`mod-109`](../mod-109-honest-uncertainty-and-anti-hallucination/).
- Engagement economics and delegation economics on the Chapter-5 handoff calls → [`mod-110`](../mod-110-engagement-economics-and-ai-leverage/).
- Change management and handover of the modelling-and-verification discipline to the client's in-house AI Transformation Lead → [`mod-111`](../mod-111-change-management-for-client-side-ai-adoption/).
