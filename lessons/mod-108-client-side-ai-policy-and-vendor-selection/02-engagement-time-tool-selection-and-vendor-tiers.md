# Chapter 2 — Engagement-Time Tool Selection and Vendor Tiers

> *The DPA tells you what is allowed; the data-handling posture tells you what is sensible; the engagement tells you what is needed. Tool selection is where those three meet.*

## Motivation

Once the DPA pack from Chapter 1 is in hand, the next question is operational: *for this specific engagement, which AI tools do we actually use, on which data, at which tier, and whose stack are they on — ours or the client's?*

The answer is not a vendor shortlist copied from the last engagement. Every engagement moves four variables at once: the data classes in play, the client's data-handling posture, the legal regimes the client is read against, and the shape of the deliverable. A due-diligence engagement for a PE deal with blinded data over a NDA has a different stack than a public-sector transformation with Schrems-II constraints, which is different again from a healthcare pilot requiring a BAA. Treating all three the same way is where consultants get the policy question wrong in week one and then have to re-plumb in week four.

This chapter is the matrix the consultant builds on every engagement, what fills each cell, and the composition rule where the consultant's own AI stack meets the client's.

## Core concepts

### The four variables in engagement-time selection

1. **Data classes in play.** What kinds of data will the engagement touch? Typical classes to name explicitly: public data, firm-internal (non-client) data, client-general data under NDA, client-confidential data (strategy, deal, M&A), personal data of client employees, personal data of the client's customers, special-category / sensitive personal data (health, biometric, children, financial), regulated or classified data (ePHI, CJIS, ITAR, government classified). Name them; do not glue them into one "client data" bucket.
2. **Client data-handling posture.** What rules does the client *already* operate against? Published AI-use policy, approved-vendor list, data-classification scheme (public / internal / confidential / restricted), existing SSO / tenancy / DLP controls, regulatory regime (HIPAA, GLBA, FFIEC, FERPA, FedRAMP, EU GDPR, UK DPA, Singapore PDPA, LGPD, DPDP, state privacy laws). Treat this as a given; do not propose policy inside the engagement that supersedes it.
3. **Legal regimes the engagement is read against.** Where do the client and data subjects sit? Where does the output go? Public sector and regulated work typically adds: Schrems-II constraints on EU-origin personal data in US, FedRAMP equivalence for US public sector, Canadian / Australian / Indian / Brazilian cross-border rules. The consultant does not opine on these; the consultant maps the engagement onto them so legal can opine.
4. **Deliverable shape.** What are you actually producing — memo, deck, model, workshop pre-read, workshop output, prototype, policy exhibit? Each has a different tool fit. A build-shaped engagement that ships a prototype pulls in coding assistants and APIs; a pure diagnostic does not.

### The vendor-tier taxonomy

At engagement scope, a "tool" is not a vendor — it is a vendor-and-tier pair. Different tiers of the same product carry different DPAs, retention defaults, residency options, and training-on-data postures. The common tier bands, in rough order of enterprise-readiness:

| Tier band | Typical pattern | What it carries | Fit at engagement scope |
|---|---|---|---|
| **Free / consumer** | ChatGPT Free, Claude free (consumer `claude.ai`), Gemini (consumer), Copilot consumer, Meta AI | Consumer privacy posture; training-on-data defaults vary; no enterprise DPA; limited or no tenant isolation; limited admin controls | Public data only; never on client data; useful for drafting questions and format experiments on anonymised examples. |
| **Pro / Plus / Team (SMB)** | ChatGPT Plus / Team, Claude Pro, Gemini Advanced, Perplexity Pro, Copilot Pro, NotebookLM Plus | SMB tier; some training-off defaults; limited DPA; patchy enterprise controls | Firm-internal non-client work; drafting on anonymised client examples where NDA permits; typically **not** the tier for client data. |
| **Enterprise / Business** | ChatGPT Enterprise, Claude Enterprise, Copilot for Microsoft 365, Perplexity Enterprise, NotebookLM Enterprise, Gemini for Workspace, GitHub Copilot Business/Enterprise | Signed enterprise DPA; training-on-data off by default; SSO / SCIM; admin audit; tenant isolation; often SOC 2 Type 2 scope includes the product | The default tier for client-data engagements with a properly executed DPA and the Chapter 1 redline list closed. |
| **API / developer** | Anthropic API (direct), OpenAI API, Gemini API, Perplexity API, specialist APIs | Programmatic access with its own DPA; may or may not train on data by default by tier; ZDR is often available on request | For engineering-shape engagements that build a prototype or pipeline; engagement team usually commissions `applied-ai-engineer` (L30) sideways to operate this. |
| **Hyperscaler-hosted model API** | Azure OpenAI Service, AWS Bedrock, GCP Vertex AI (incl. Claude, Gemini, Llama, Mistral) | Hyperscaler DPA + region pinning + private networking; model runs in the hyperscaler's tenant; some models support zero-retention; FedRAMP + HIPAA on specific regions | The preferred tier when the client is already on that hyperscaler; inherits the client's existing hyperscaler-level controls. |
| **BAA-covered / regulated** | Azure OpenAI with BAA; GCP Vertex with BAA; specific vendor BAAs for HIPAA covered-entity use | Explicit BAA named for the covered-entity relationship; ePHI handling defined | Healthcare / covered-entity engagements only; confirm the specific product and region are in-scope on the BAA. |
| **Government / sovereign** | OpenAI for Government / FedRAMP-high offerings, Azure Government, GCP Assured Workloads, FedRAMP-High variants | Government-cloud residency; CJIS / IL5 / FedRAMP-High attestations on specific services | Public-sector engagements only; typically on the client's existing government-cloud tenant. |

Not every vendor offers every tier. The useful habit: for each tool you plan to use, write the vendor-and-tier string explicitly (e.g., "Anthropic Claude via AWS Bedrock in `us-east-1` with ZDR, on client's AWS tenant"), not just "Claude." <!-- needs-research: specific tier names and BAA availability shift quarter to quarter; refresh from each vendor's enterprise privacy / security page before fielding this matrix on a live engagement. -->

### Composing the consultant's stack with the client's stack

Two stacks meet on every engagement — yours (the firm's or the independent-practice consultant's approved AI tools) and theirs (the client's approved vendors, licences, and tenancies). Neither strictly contains the other. There are four typical compositions:

1. **Client-side stack only.** All AI work happens inside the client's tenants and licences; the consultant operates as a named user on the client's Enterprise tier. Best fit when the client already has approved tooling, tenancy, and DLP. The consultant inherits the client's residency, retention, and sub-processor posture by construction. Common in regulated work (healthcare, public sector, financial services).
2. **Consultant-side stack only (anonymised inputs).** The consultant's own tooling (firm-approved Enterprise tier of Claude / ChatGPT / Perplexity etc.) is used, but only on anonymised or firm-internal reframing of the client's content. The consultant's own DPAs apply; client content is never pasted in. Common in early-scoping desktop research and competitive sweeps before client data is in the engagement.
3. **Split stack — tool-by-tool allocation.** Some tools run on the client's tenant (drafting, policy, client-document grounding); others run on the consultant's tenant (desktop research, public-source triangulation, the consultant's note capture). Each tool is annotated with which stack it runs on. This is the common steady state on multi-week engagements.
4. **Pass-through via API orchestration.** Infrequent at level 30 — more common on build-shape engagements where an `applied-ai-engineer` peer builds a prototype — but worth recognising. The consultant's or client's orchestration layer calls into vendor APIs; the DPA that governs is the API-tier DPA for whichever vendor the orchestration routes to.

The composition is a design decision made in week one, written down, and not quietly drifted from. Drift — an analyst who paste client data into their personal ChatGPT Plus because it is faster — is the single most common cause of a policy incident on an engagement.

### The tool-selection matrix (per engagement)

The matrix is the artifact the consultant produces to answer "which tools, which tiers, on what data" for a specific engagement. A typical one-page shape:

Rows (data classes): *public*, *firm-internal*, *client-general-under-NDA*, *client-confidential*, *personal-data-of-employees*, *personal-data-of-customers*, *special-category*, *regulated-ePHI-or-equivalent*.

Columns (candidate tools × tier × stack): e.g., *Claude Enterprise (consultant-side)*, *Claude via Bedrock (client AWS)*, *ChatGPT Enterprise (client)*, *Copilot M365 (client)*, *NotebookLM Enterprise (client)*, *Perplexity Enterprise (consultant-side)*, *Cursor (consultant-side on local repo)*.

Cell values: *allowed*, *allowed-with-anonymisation*, *allowed-only-with-BAA / FedRAMP / ZDR*, *not-allowed*. Every "allowed" cell is annotated with one line of rationale citing the DPA clause, the attestation, or the client policy that makes it allowed. Every "not-allowed" cell gets a one-line reason.

A separate page carries the **composition map**: which tool runs on which stack (consultant / client / hyperscaler), who owns the account, who audits usage, who has admin, what SSO tenant it sits in. This is the artifact that composes with the engagement AI inventory in Chapter 7.

### The decisions this matrix forces into daylight

Fielding the matrix surfaces questions the engagement team otherwise avoids:

- *What class of data is the client's board deck?* — probably confidential, sometimes with embedded personal data and sometimes special-category (succession planning, compensation).
- *What class is a public earnings transcript on the client's competitor?* — public; but adding the client's internal annotation in a NotebookLM corpus changes the class of the corpus.
- *What class is the engagement's interview transcripts?* — special-category if interviewees' consents did not explicitly permit AI-assisted processing. See `mod-104` on consent-aware transcription.
- *What class is engagement-team Slack / email about the client?* — firm-internal, typically covered by the firm's own AI tooling policy, not the client's DPA.
- *What class is the deliverable itself while in draft?* — client-confidential; final output posted into which stack for review is a real choice.

Each of these decisions is cheap to make in week one and expensive to re-litigate in week six.

### The "when in doubt, up a tier" rule

At engagement scope the default rule is: *if the data class could be anything above public, use the enterprise tier; if it could be anything above client-general-under-NDA, use a tier with explicit ZDR and residency pinning; if it touches special-category or regulated data, use a BAA or FedRAMP-equivalent tier only.* Trading down to a cheaper tier to save a few dollars in a week-eight burn report is not a trade-off level-30 consultants make. The cost of a policy incident is ten orders of magnitude the cost of the tier difference.

### What this chapter is *not* doing

This chapter is not vendor comparison on model quality, speed, cost per token, or feature parity. Those are quarterly operational questions and sit in `mod-110` (engagement economics) and in the operating-cadence conversations between the firm's practice leaders and the vendors. A model-quality preference does not defeat a data-handling constraint; tool selection is data-handling first, capability second. Capability matters only inside the set of tools that clear the policy bar.

## Example: the tool-selection matrix for a split-stack engagement

The same mid-market insurance diagnostic from Chapter 1's example. Four tools, three stacks, two data postures to respect — the client's (HIPAA posture inherited from the broader group, SOC 2 Type 2 ambient control environment, approved-vendor list with Microsoft and Google) and the firm's (approved Enterprise tier for Anthropic, Perplexity, and a few others).

The consultant's one-page matrix:

- *Public data* — all four tools allowed on either stack.
- *Firm-internal data about the engagement team* — Claude Enterprise (consultant-side) and Copilot M365 (client tenant; but only when the firm team has been granted guest access with DLP applied). Perplexity Enterprise for desktop research is on the consultant-side stack; it never sees client data.
- *Client-general data under NDA* — Claude via the client's AWS Bedrock tenant (not consultant-side direct); Copilot M365 (client tenant); NotebookLM Enterprise (client tenant) for grounding to client-provided corpora. Perplexity Enterprise is **not** on client data; the matrix cell says "not allowed — route to Bedrock/Claude on client tenant."
- *Client-confidential strategy / M&A data* — Claude via client Bedrock only; Copilot M365 only with the client's confidential-data DLP labels. Everything else "not allowed."
- *Personal data of employees* — in scope only via client Bedrock / Copilot with DLP + zero-retention; the engagement scope is deliberately limited to aggregated / de-identified data per the engagement charter.
- *ePHI* — not in scope on this engagement; the matrix cell is "n/a; engagement does not touch covered-entity data per charter."

The composition map: Claude Enterprise (consultant-side firm tenant) for the consultant's own research and reasoning on public / firm-internal data; Claude via Bedrock (client AWS, `us-east-1`) for any task touching client data; Copilot M365 and NotebookLM Enterprise on the client tenant; Perplexity Enterprise (consultant-side) for public-source desktop research only.

The matrix and composition map together are the exhibit that lands with the engagement charter, the DPA pack from Chapter 1, and (in week eight) the AI inventory from Chapter 7.

## Summary

- Tool selection is data-handling-first: name the data classes, then the client's posture, then the applicable legal regimes, then the deliverable shape. Capability preferences come inside that set.
- A "tool" at engagement scope is a vendor-and-tier-and-stack triple, not a vendor name.
- The tier taxonomy — Free / Pro / Enterprise / API / Hyperscaler-hosted / BAA-covered / Government — is where the DPA posture actually sits.
- Four composition patterns (client-only / consultant-only-anonymised / split / API-orchestrated) cover the realistic range of engagements. Choose one in week one, write it down, and don't drift.
- The deliverable is a two-page matrix: data-class × tool-tier-stack cells, with rationale, plus a composition map showing which tool runs where.
- Default rule: when in doubt, up a tier. Tier cost is immaterial against policy-incident cost.
- Next step — Chapters 3–5 translate the standards side (NIST AI RMF, EU AI Act, OWASP LLM Top 10, Microsoft RAI Standard, Google AI Principles) into the client-facing policy exhibit that composes with this matrix.
