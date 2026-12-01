# Exercise 03 — Client-Facing AI-Use-Policy Exhibit

**Estimated effort:** 4 hours.

## Objective

Translate the NIST AI RMF spine (Chapter 3), the applicable EU AI Act articles (Chapter 4), the OWASP LLM Top 10 categories (Chapter 5), and the client's own existing policy context into a **three-to-six-page client-facing AI-use-policy exhibit** for a specific engagement. The exhibit is the artifact the client's in-house AI Transformation Lead (or equivalent inheritor) would then execute against.

The exercise is deliberately a *translation* exercise, not a drafting-from-scratch one. Your inputs are public standards and the client's existing documents; your output is a compact exhibit in client voice that cites the sources, names ownership, and states evidence requirements. A reader should be able to tell, for every clause, which standard it comes from and who at the client owns it.

## Prerequisites

- Chapters 3, 4, and 5 of this module (NIST AI RMF 1.0 + AI 600-1; EU AI Act Articles 4, 9, 10, 14, 15, 50, 72, 73; OWASP LLM Top 10; Microsoft RAI; Google AI Principles).
- Chapters 1–2 (DPA reading, tool-selection matrix) — the exhibit cites the tool-selection matrix and the DPA pack rather than re-authoring them.
- A specific engagement context — reuse the one from Exercises 01–02 if possible, to build a coherent set of artifacts. Be concrete about: client's sector, geographic footprint (EU / US / UK / APAC / global), applicable regulations (AI Act applicability, GDPR, sector-specific — HIPAA / DORA / NIS2 / MDR / FFIEC / FERPA / etc.), existing policies the client already has (information classification, acceptable-use, privacy, incident response), existing GRC machinery (ISO 27001 ISMS? ISO 42001 on the roadmap? GRC tool in use?).
- Two hours of focused drafting; sixty minutes for self-review; thirty minutes to compress to the length limit.

## Steps

1. **Fix the engagement context in one page.** Client, sector, footprint, deliverable, and the specific AI-use question the exhibit answers (e.g., "define the enterprise-level AI-use policy the client's AI Transformation Lead will execute against over the next twelve months"). Include a one-paragraph statement of what the exhibit does *not* do (route to counsel for interpretation; depth to `senior-ai-governance-architect` for control-library architecture; depth to `ai-risk-engineer` for engineered risk).
2. **Classify the three deployment postures the exhibit covers.** Per Chapter 3 — tool use, embedded AI in client-facing products, internal AI systems. For each, one sentence on whether the client has deployments in that posture today or plans to within the exhibit's horizon. Clauses below are tagged to the posture(s) they apply to.
3. **Scope the EU AI Act applicability.** Three short sentences answering: does the client fall under the Regulation's scope (provider / deployer, EU market, output used in Union)? Are any of their deployments candidates for high-risk classification under Annex III? Note explicitly that the classification call routes to counsel.
4. **Draft the Govern column** (per Chapter 3 shape). Three to five short paragraphs, each tagged to a NIST AI RMF 1.0 category and (where applicable) an ISO 42001 clause. Cover: ownership and accountability (named role or committee); policy inheritance (existing client policies the exhibit builds on); risk tolerance; AI-literacy programme per EU AI Act Article 4; vendor-and-tool approval governance (cites the Exercise 02 matrix). Each paragraph closes with an *evidence* line.
5. **Draft the Map column.** Two to four short paragraphs. Cover: engagement-scope AI inventory (cites Chapter 7 / Exercise 04) and enterprise AI inventory (NIST Map; ISO 42001 clause 6 impact assessment); use-case classification; stakeholder mapping for each in-scope deployment. Each paragraph closes with an *evidence* line.
6. **Draft the Measure column.** Three to five short paragraphs. Cover: pre-deployment TEVV against EU AI Act Articles 10 and 15, citing OWASP LLM01–10 where relevant; ongoing monitoring; evaluation criteria specific to the deployment postures in scope; the explicit deferral of depth to `ai-eval-engineer` / `ai-risk-engineer`. Each paragraph closes with an *evidence* line.
7. **Draft the Manage column.** Three to five short paragraphs. Cover: incident categorisation and response (EU AI Act Article 73; OWASP LLM alignment); post-market monitoring (Article 72); user disclosure (Article 50) by deployment posture; human oversight (Article 14) for high-risk deployments; change management. Each paragraph closes with an *evidence* line.
8. **Add the "out of scope / routes to" section.** Explicit list — depth routes to `ai-risk-engineer` and `senior-ai-governance-architect`; interpretation routes to counsel; procurement, SecOps, privacy office, internal audit named counterparts. One paragraph; naming is specific wherever possible.
9. **Write the executive summary.** One paragraph at the top of the exhibit. Three sentences — what this exhibit is, which standards it cites, what the Transformation Lead inherits. The exec summary is the only part a busy sponsor will read; make it accurate.
10. **Self-review.** Three passes:
    - **Citation pass.** Every clause has at least one source citation (NIST function + category, EU AI Act article, OWASP LLM ID, ISO 42001 clause, or client's own policy ID).
    - **Voice pass.** Every clause is in client voice ("the client's AI Council reviews..."), not consultant voice ("we recommend...").
    - **Length pass.** Target three to six pages total. If longer, compress; the exhibit is advisor-level, not architect-level.

## Starter guidance

- The exhibit cites; it does not re-explain. If the clause needs more than one sentence to state and one evidence line to support, you are drifting into tutorial writing. Compress.
- Reuse the client's own vocabulary where possible. If the client already has an "Acceptable Use Policy," the exhibit says "this exhibit extends the Acceptable Use Policy"; if they call their risk committee the "Technology Risk Steering Group," the exhibit names that group.
- Where the client has no obvious owner for a clause (e.g., no named AI Council today), the exhibit names the owner-to-be and flags the gap. This is a `mod-111` thread — the gap is part of the change-management conversation.
- The Measure column is where consultants most commonly over-reach. Resist writing the test battery; write the policy requirement that a test battery exists and is maintained. Engineering-side depth is routed, by name, to the peer who owns it.
- Where the client is multinational, the EU AI Act clauses may apply to only some of their deployments. State this explicitly and do not blanket-apply.
- If your engagement context has no in-scope high-risk systems, the exhibit's Article 9 / 10 / 14 / 15 clauses can be short — one paragraph stating "no in-scope high-risk systems at this exhibit's effective date; the clause applies if the classification changes." Honesty beats volume.

## Acceptance criteria

The exhibit is complete when:

- The one-page context paragraph names client, sector, footprint, deliverable, the specific question the exhibit answers, and the explicit out-of-scope paragraph.
- The three deployment postures are classified for the client (present / planned / out-of-scope) and clauses below are tagged to the appropriate posture(s).
- EU AI Act applicability is stated in three sentences with the classification call explicitly routed to counsel.
- Govern, Map, Measure, and Manage columns are each present with the paragraph counts specified above.
- Every clause carries at least one source citation (NIST function/category, EU AI Act article, OWASP LLM ID, ISO 42001 clause, or client policy ID).
- Every clause closes with an *evidence* line stating what an auditor would look for.
- The out-of-scope / routing paragraph names `ai-risk-engineer`, `senior-ai-governance-architect`, counsel, procurement, SecOps, privacy office, and internal audit, with client-side counterparts named where known.
- The executive summary fits in one paragraph of three sentences and conveys inheritance.
- Total length is three to six pages.
- A reader who has never seen the engagement can orient — client, posture, standards, owners, inheritance — in under five minutes.

## Stretch goals

- **Cross-walk the exhibit to ISO 42001 clauses 4–10.** A four-column annex that maps every exhibit clause to the ISO 42001 clause it satisfies. This is what the client's compliance function will want for their ISO 42001 implementation plan.
- **Draft the one-page "year-one execution outline"** the AI Transformation Lead would build against. Which clauses are priority Q1 (foundational governance, inventory, AI-literacy programme); which are Q2–Q4 (TEVV runbooks, post-market monitoring, incident playbooks); which carry longer-run commitments (control-library architecture — routed to `senior-ai-governance-architect`). Explicit that this is `mod-111` depth and the outline is a first draft.
- **Draft the three-paragraph "what good evidence looks like" appendix.** For each column (Govern / Map / Measure / Manage), one paragraph describing the specific artifacts an auditor or AI Council would review (policy documents, inventory entries, assessment records, meeting minutes, training records, incident logs, review-cadence evidence). Clients routinely under-invest in this layer; the appendix is cheap to add and high-value.
- **Walk the exhibit past a peer or an AIGP-certified governance partner.** Capture the one correction you did not see. The usual correction is in the Measure column — consultants tend to over-specify.
- **Do the 15-minute "incident scenario pass."** Pick one plausible incident type from the OWASP LLM Top 10 (e.g., LLM02 sensitive-information disclosure from an internal RAG system) and trace: which exhibit clause names the control? Which column covers detection? Which covers response under Article 73? If any step has no clause, add it. This pass catches the gap between "we have policy" and "we have policy that actually operates under incident conditions."
