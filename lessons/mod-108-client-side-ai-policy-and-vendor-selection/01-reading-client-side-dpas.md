# Chapter 1 — Reading Client-Side DPAs: The Clauses That Matter and Where to Raise Redlines

> *A DPA is a contract between a data controller (the client) and a data processor (the AI vendor). You read it to find the clauses that make a policy exhibit either defensible or a lie. You do not author legal opinion — you route that to counsel.*

## Motivation

On most engagements the first time the word "DPA" appears, it is in an email thread between the client's procurement contact, the firm's engagement principal, and an AI vendor's enterprise sales team. The question in the room is some variant of *"can we use \<tool\> on \<engagement data\>?"* The answer is not a feeling. It is in the signed order form, the referenced Data Processing Addendum, the vendor's privacy and enterprise privacy pages, and the trust-center attestations (SOC 2 Type 2, ISO 27001, ISO 27701, HIPAA BAA availability).

The level-30 consultant is not the lawyer in that thread. The consultant is the person who reads the DPA closely enough to say "section X allows our engagement use case; section Y does not; here are the four redline candidates our legal partners should opine on before we sign." That is a small, repeatable piece of work. This chapter is the clause-by-clause rubric for doing it, and the explicit limit of what the consultant signs their own name to.

Consulting-firm partners and client sponsors treat consultants who read DPAs well as a force multiplier on legal — because most of the questions legal would otherwise have to triage were already triaged. Consultants who skip this step and gesture at "vendor compliance" get caught in weeks four or six when the client's privacy office escalates.

## Core concepts

### What a DPA is — and what it is not

A **Data Processing Addendum (DPA)** is a contractual annex that attaches to a Master Services Agreement, order form, or enterprise terms, and governs the processing of personal data under GDPR Article 28 (and parallel regimes — UK GDPR, CCPA/CPRA, LGPD, DPDP, Singapore PDPA, Canada's PIPEDA). The DPA is where the controller–processor relationship is coded: the vendor's obligations when processing personal data on the client's behalf, the sub-processor stack, the standard contractual clauses (SCCs) or equivalent transfer mechanism for cross-border flows, breach-notification windows, and the deletion / return-of-data commitment at termination.

A DPA is **not**:

- **The master contract.** Liability caps, IP ownership, warranties, and fee terms sit in the MSA or order form, not the DPA. A DPA that looks clean can still attach to an MSA with a $10 liability cap.
- **The privacy policy.** The consumer-facing privacy policy governs the vendor's own use of its users' data (free users, logged-in users of consumer products). The DPA governs processing of customer data under the enterprise agreement. Clauses in one often contradict assumed defaults in the other.
- **The acceptable-use policy (AUP) or usage policy.** The AUP governs what content and queries the client may send through the service. A DPA-clean deployment can still trip an AUP clause (prohibited content categories, dual-use export restrictions, high-risk use cases).
- **An attestation.** SOC 2 Type 2, ISO 27001, HIPAA BAA, and FedRAMP are evidence that *some part* of the vendor's operation meets *some* control framework, scoped to *specific* products. Each has a scope-of-report section — read it; a SOC 2 that covers only one product line is not evidence for the product you are actually about to use.

The consultant's job is to collect all five documents (MSA/order form, DPA, privacy policy, AUP, trust-center attestations) and flag inconsistencies across them before legal signs.

### The seven clauses that matter on an AI-vendor DPA

A DPA for an AI-vendor contract has the same spine as any other SaaS DPA, plus three AI-specific clauses that most engagements read for first. Scan for these seven; each should have an explicit, named answer. Silence is a redline.

| # | Clause | What to look for | Why it matters at engagement scope |
|---|---|---|---|
| 1 | **Training on customer data** | Does the vendor use customer prompts, outputs, uploaded files, retrieval corpora, or fine-tune artifacts to train or improve models? Is it opt-in, opt-out, or contractually off by default on this tier? Can opt-out be *silent-default-on* on free / consumer tiers? | Most clients will not accept a "trained on our data" default. Several enterprise tiers say "we do not train on your data" in the DPA or enterprise privacy page. Confirm this is in the signed contract, not only on a marketing page. |
| 2 | **Retention** | How long are inputs, outputs, logs, and abuse-detection copies retained? Is there a zero-data-retention (ZDR) option? Does retention differ by tier or endpoint (web UI vs. API; batch vs. real-time)? | Retention windows set the blast radius of a prompt that accidentally contained PII or a trade secret. ZDR is available on some enterprise and API tiers and typically has to be requested in writing. |
| 3 | **Residency** | Where is the data processed and at rest? EU-only, US, APAC, multi-region? Can a customer pin a region? Is there a separate residency for inference, logging, and abuse-detection copies? | Clients in regulated sectors (public sector, healthcare, financial services) and EU data subjects have binding residency requirements. A model-hosted-in-US promise is incompatible with Schrems-II-constrained public-sector work until an adequacy decision or SCC-plus-TIA is in place. |
| 4 | **Sub-processors** | Who else sees the data — hyperscaler for compute, CDN, moderation / safety classifier provider, downstream human-review vendor? Is the sub-processor list published? Is there advance-notice + right-to-object before new sub-processors are added? | The sub-processor list is the real network of parties handling the data. One of them is the hyperscaler running the inference; another is sometimes a human-moderation vendor. GDPR Art. 28 requires written authorisation for sub-processors. |
| 5 | **Security scope — SOC 2 / ISO 27001 / HIPAA BAA / FedRAMP** | What attestations does the vendor hold, on which products, at what level (SOC 2 Type 1 vs. Type 2; FedRAMP Moderate vs. High), and is a BAA available for HIPAA use cases on this tier? | A BAA is not implicit. Several vendors offer BAAs only on specific enterprise or cloud-hosted tiers. A healthcare engagement needs the BAA named in the signed addendum. |
| 6 | **Breach notification** | How many hours / days from vendor discovery to customer notification? Is "discovery" defined? Is there a named security contact? | GDPR requires the controller to notify the supervisory authority within 72 hours; the controller cannot meet that if the processor takes seven days to notify. |
| 7 | **Deletion / return of data at termination** | How long after termination is data purged? What is excluded (anonymised logs, aggregated metrics, back-ups on legal hold)? Is there a signed certificate of destruction on request? | Clients ask for this at off-boarding. The answer is often "90 days except back-ups which roll off on their own cycle" — fine, but it has to be stated. |

### Three AI-specific clauses layered on top

Beyond the seven classical clauses, read for three AI-specific ones. These are where the generic SaaS DPA frame breaks down and where redlines land most often.

- **Opt-out of model training / improvement — and the precise meaning of "improvement."** "We do not train on your data" is sometimes narrower than clients assume. It may permit *abuse-detection model* training, *safety classifier* training, *human-in-the-loop review*, or *retention for 30 days for policy enforcement*. Each is a different exposure. The consultant's job is to read what "training" excludes, not only what it includes.

- **Output IP and indemnity for IP infringement in model output.** Some enterprise tiers now carry a copyright indemnification promise for generated output; most do not on free or consumer tiers. The scope of indemnity — who is indemnified, what caps apply, what pre-conditions (filters on, no deliberate infringement) — is a clause to bring to legal, not to paraphrase in a deliverable.

- **Use-case restrictions ("high-risk use" clauses) and AUP.** The vendor's AUP typically prohibits categories (weapons, mass surveillance, political manipulation, high-risk clinical decision support without oversight). Some enterprise agreements explicitly limit "automated decision-making with legal or similarly significant effects" — language that lines up with GDPR Article 22 and EU AI Act "high-risk" classification. If the engagement's envisioned use case is on that boundary, raise it in writing before signature.

### The five documents you actually read

In practice the consultant does not read one file. The reading pack for a single vendor is:

1. **The signed order form or MSA** — fee schedule, contracted tier, term, named entity.
2. **The DPA** — the clauses above.
3. **The enterprise privacy page or policy** — vendor's marketing-page summary of DPA posture; useful cross-check for inconsistencies.
4. **The acceptable-use / usage policy** — content and use-case prohibitions.
5. **The trust-center attestation list and scope-of-report statements** — SOC 2 Type 2 report (behind NDA), ISO certs, FedRAMP listing, HIPAA BAA availability.

Collecting and cross-checking these five is itself the deliverable of the "DPA reading" work. When the five tell a consistent story, the consultant writes a one-paragraph summary ("Vendor X enterprise tier, ZDR on, EU residency, sub-processors A/B/C, SOC 2 Type 2 scope includes product Y, BAA available on request — see redline list below"). When they do not, every inconsistency is a redline.

### Vendors to be able to read cold

Six vendor families recur across almost every engagement. The consultant is expected to orient in each DPA inside an hour, not from scratch.

- **Anthropic** — Claude, Claude Code, Claude Enterprise, API via Anthropic, API via AWS Bedrock, API via GCP Vertex, API via Azure.
- **OpenAI** — ChatGPT (Free, Plus, Business, Enterprise, Edu), ChatGPT for Government, OpenAI API, Azure OpenAI Service.
- **Google** — Gemini (consumer), Gemini for Workspace, Gemini for Google Cloud, Vertex AI (Gemini + partner models including Anthropic, Meta, Mistral), NotebookLM (consumer, Plus, Enterprise), Google Cloud DPA.
- **Microsoft** — Copilot (consumer, Pro), Copilot for Microsoft 365, Copilot Studio, Azure OpenAI Service, GitHub Copilot (Business, Enterprise).
- **Meta** — Llama family via direct licence and via partner platforms (AWS Bedrock, GCP Vertex, Hugging Face); Meta AI consumer product is a distinct posture and generally not used at engagement scope.
- **Specialist providers** — Perplexity (Standard, Pro, Enterprise, Enterprise Pro), Cursor, Cohere, Mistral, xAI, Hugging Face Inference endpoints, retrieval-only providers, model-routing / orchestration vendors (e.g. OpenRouter-style aggregators), note-taking / meeting-recording assistants.

The vendor-side primary links for each family are catalogued in [`resources.md`](resources.md). Treat them as the source of truth; a marketing paraphrase is not. <!-- needs-research: confirm specific product-family names and tier labels at next review; vendors routinely rename tiers (e.g., "ChatGPT Team" / "ChatGPT Business") between quarterly cycles and the names here should be refreshed from vendor pages before cite. -->

### Where to raise a redline — and where to route legal opinion

A **redline** is a proposed change to contract language the client's legal partners can accept, counter, or reject. The consultant proposes redlines; the consultant does not finalise them, does not opine on their enforceability, and does not negotiate the final language with the vendor's counsel.

Typical redline candidates on an AI-vendor DPA — each is a *proposal*, not a decision:

- "Insert zero-data-retention for all inputs and outputs on this tier; delete the 30-day retention default for abuse detection."
- "Pin processing and at-rest residency to EU (Frankfurt / Dublin / Paris) and name the hyperscaler sub-processors by region."
- "Specify breach-notification within 24 hours of vendor discovery; define discovery."
- "Add explicit prohibition on use of customer data for model training, improvement, fine-tuning, safety-classifier training, or evaluation."
- "Require advance written notice of new sub-processors with a 30-day right to object."
- "Attach HIPAA BAA for the named covered-entity use case; identify ePHI-permitted endpoints."
- "Limit automated decision-making with legal or similarly significant effects per GDPR Art. 22 and EU AI Act Art. 14 oversight requirements."

Where the consultant **does not** go:

- Enforceability under a specific jurisdiction's law — route to counsel.
- Negotiating counter-language against the vendor's counsel — route to counsel.
- Opining on whether SCCs plus a transfer impact assessment cure a Schrems-II gap — route to counsel.
- Reading the SOC 2 Type 2 report's management letter and exceptions — route to the client's security office and counsel.
- Signing the DPA — route to the authorised signatory at the client and/or the engagement principal at the firm.

Hand-off language the consultant should use in writing: *"This is a redline candidate for your review, not a legal opinion. We have flagged the clause, the proposed change, and the reason; the enforceability and final language is yours."* That sentence protects the consultant, the firm, and the client.

## Example: the three-page DPA reading pack on an engagement

A mid-market insurance client sponsors an eight-week AI-augmented strategy diagnostic. The engagement will use Anthropic Claude (via the client's enterprise tier) for research assistance, Microsoft Copilot for Microsoft 365 (already licensed by the client) for internal collaboration drafting, Perplexity Pro (consultant-side) for desktop research, and NotebookLM Enterprise (client-side pilot) for client-document grounding.

The consultant produces a **three-page DPA reading pack** on week one:

- **Page 1 — the five-document inventory per vendor.** For each of the four vendors: the MSA/order form status (signed? which tier?), the DPA (linked), the privacy policy (linked), the AUP (linked), and the trust-center attestations with scope-of-report. Two of the four are already signed by the client; the other two (Perplexity, Anthropic) go through procurement on week one.
- **Page 2 — the clause scan.** A 4×7 matrix: four vendors × seven classical clauses, plus three AI-specific clauses. Cells are "yes / no / silent / see note." Every "silent" cell is a redline candidate.
- **Page 3 — the redline list and routing.** Up to six redline candidates, each a one-paragraph statement of *clause, proposed change, reason, who opines*. The pack closes with the explicit sentence routing enforceability to the client's legal partners — the consultant has flagged, not decided.

The pack lands in front of the engagement principal, the client sponsor, and the client's privacy/legal contact on day three. Week two, legal returns a signed-off list; procurement closes the remaining two order forms with the redlines accepted or rejected by the vendor. By week three, the engagement team has clean authority to run their AI stack on the engagement data. On week six, the same pack is one exhibit in the AI inventory artifact (Chapter 7); on week eight, it is appended to the client deliverable so the client's AI Transformation Lead can inherit it.

The pack took one consultant one day. It saves the engagement from re-opening the vendor question in week five.

## Summary

- A DPA is a controller–processor contract; it is not the MSA, the privacy policy, the AUP, or an attestation. Read all five.
- Seven classical clauses matter on any SaaS DPA: training-on-data, retention, residency, sub-processors, security attestation scope, breach notification, deletion/return.
- Three AI-specific clauses layer on top: precise meaning of "improvement," output-IP indemnity, use-case restrictions on high-risk use.
- Six vendor families (Anthropic, OpenAI, Google, Microsoft, Meta, specialist providers) recur; orient in each in under an hour from primary vendor pages.
- A redline is a proposal to the client's legal partners; the consultant flags, legal opines, procurement closes, an authorised signatory signs.
- The deliverable of the DPA reading work is a three-page pack (five-document inventory, clause scan, redline list) delivered on week one.
- Next step — Chapter 2 turns the signed DPA posture into a tool-selection matrix per engagement.
