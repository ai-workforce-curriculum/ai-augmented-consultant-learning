# Chapter 7 — The Engagement-Scoped AI Inventory Artifact

> *A ship-with-the-report artifact that answers, in one place: which AI tools the engagement used, what data each saw, what was logged, what the client agreed to. If an engagement cannot answer those four questions on one page, the engagement is not finished.*

## Motivation

By engagement closeout the DPA pack from Chapter 1, the tool-selection matrix from Chapter 2, and the policy exhibit from Chapters 3–5 have each landed. They answer different questions. None of them, individually, answers the question the client's sponsor and the client's Transformation Lead actually need six months after handover: *"what did you use, on what, when, and under what authority?"*

The **engagement-scoped AI inventory** is the one-page (sometimes two-page) artifact that answers that question. It ships with the final deliverable. It is the primary artifact the client's in-house AI Transformation Lead and privacy office inherit. It is the artifact a regulator or an internal audit would ask for first. On well-run engagements the inventory exists in week two and is maintained through to closeout; on poorly-run engagements it is reconstructed from Slack and calendar invites in the final week — badly.

This chapter is the shape of the inventory, what each row contains, how it is maintained, and the explicit edge of what it is not.

## Core concepts

### What the inventory is — and what it is not

The engagement-scoped AI inventory is the **engagement-scope** version of the client's enterprise AI inventory (which lives inside NIST AI RMF's Map function; see Chapter 3). It covers only the tools the engagement team used, on the engagement's data, during the engagement's lifetime. It is:

- **Per-tool.** Each tool used (or formally approved for use, even if ultimately unused) gets one row.
- **Point-in-time.** It documents the engagement period; it does not promise future posture.
- **Authoritative.** If a tool is not on the inventory, it was not sanctioned for engagement use.
- **Finite.** It fits on one or two pages. It is not a compliance tome.
- **Signed.** The engagement principal (or firm authorised signatory) co-signs; the client sponsor co-signs; the inventory carries the same force as a signed charter annex.

It is **not**:

- The client's enterprise AI inventory. That belongs to the client's AI Transformation Lead and is permanent.
- A procurement artifact. Procurement owns MSAs, DPAs, and vendor registers; the inventory references these, it does not replace them.
- A security assessment. The vendor's security posture is attested in the DPA pack and in the vendor's own trust centre; the inventory cites, it does not evaluate.
- A hand-off checklist for the next engagement. The next engagement produces its own inventory.

### The ten-field schema

Each row of the inventory carries ten fields. These ten cover the four questions (what tools, on what data, with what logging, under what authority) without either leaving gaps or inflating the artifact.

| Field | Content | Why |
|---|---|---|
| **Tool name + version** | Vendor product + specific tier (per Chapter 2's vendor-and-tier-and-stack triple). | Specificity matters — "Claude Enterprise" and "Claude via Bedrock" are different postures. |
| **Stack** | Consultant / client / hyperscaler-on-client-tenant / split. Names the SSO tenant and account owner. | Identifies whose controls apply. |
| **Engagement phase(s) used** | Scoping / research / analysis / synthesis / deliverable / workshop / handover. | Scopes when the tool was actually in play. |
| **Data classes seen** | From the Chapter 2 data-class taxonomy. Explicit; no "varies." | Determines which DPA clauses and policy obligations are load-bearing. |
| **Volume and pattern** | Order-of-magnitude of use — "approx. 50 interactive sessions over 4 weeks" / "approx. 10k API calls over 2 weeks" / "single ingestion of 200 documents." | Helps the receiving Transformation Lead understand materiality. |
| **Logging** | What was logged, where logs live, who has access, retention period. | The audit question. |
| **Authority** | Named references: DPA (version, date, signatories), signed order form, redline list disposition, client policy exception approval (if any). | Who said yes, and when, and under what. |
| **Published provider framework** | Per Chapter 6: current published deployment framework and date reviewed. | Links to the provider-side framing. |
| **Review cadence during engagement** | Who reviewed usage, how often, what was escalated. | Shows the engagement actually ran the inventory, not just produced it. |
| **Known limits + residual risks** | Explicit list of things the inventory does not cover — e.g., model-weight security depth routed to vendor briefing, red-team depth routed to `ai-risk-engineer`, unresolved redline deferred. | Honest residual-risk statement; no false completeness. |

A row with every field filled is a signed-off tool. A row with blanks is an open finding.

### The composition map alongside the per-tool rows

The ten-field rows cover *each tool individually*. The inventory includes one additional page (sometimes a diagram): the **composition map**. Which tools fed into which others; where human review sat between them; which deliverable slides / memos / exhibits / models were produced with which tool. If a client's auditor asks "how did this specific number in the deck arrive," the composition map plus the number-verification discipline from `mod-109` gives the answer.

This composition map is often the most useful artifact for a Transformation Lead inheriting the engagement — it shows the shape of the AI-augmented workflow, which tools were load-bearing on which deliverable sections, and where human review sat in the chain.

### Maintenance during the engagement

The inventory is created in week one (even as a one-row seed), updated at each phase transition, and closed out in the final week. A two-sentence maintenance rhythm:

- **At each tool onboarding** — a new row is added with fields filled to the best of the team's current knowledge; "known limits" is non-empty until the DPA pack is closed.
- **At each weekly engagement team review** — the inventory is reviewed; new rows added, closed rows closed, residual risks flagged.

Engagement teams that treat the inventory as a week-eight deliverable produce a bad week-eight deliverable. Engagement teams that treat it as a live document produce one that passes inheritance.

### Who signs the inventory

Three signatures at closeout:

1. **The engagement principal** (or the firm-side partner / authorised signatory). Represents the firm's attestation that the engagement used only the tools listed and under the authorities named.
2. **The client sponsor.** Represents the client's acknowledgement of the posture.
3. **The client's AI Transformation Lead or equivalent counterpart** (where one exists). Represents inheritance.

In client contexts without a formal Transformation Lead, the third signature routes to whoever on the client side carries the inheritance — Chief Information Security Officer, Privacy Officer, or the sponsor for a smaller shop. The signature is the handover, not a formality.

### Linkage with mod-109, mod-111, and the three projects in this track

- **`mod-109`** (honest uncertainty and demo discipline) produces the **deliverable provenance** — which human reviewer verified which slide / exhibit / paragraph / number. The AI inventory references provenance by exhibit ID.
- **`mod-111`** (change-management framing and handoff) carries the AI inventory into the hand-off conversation; it is one of the exhibits the client's Transformation Lead inherits.
- **`project-101` / `-102` / `-103`** (the three capstone projects in [`projects/`](../../projects/)) each require the AI inventory as a graded deliverable.

### Common failure modes to avoid

- **"Varies" entries.** "Data classes seen: varies." Not acceptable. Pick the highest class the tool saw, and list the specific classes if more than one.
- **Silent tools.** An engagement in which an analyst used a personal ChatGPT Plus for drafting and it never made the inventory. The inventory's **authority** field is the forcing function — a tool with no authority entry is a tool that should not have been used.
- **Composition-map-less inventories.** A per-tool list without the composition map answers *what*; it does not answer *how it composed*. The Transformation Lead needs both.
- **Inventories that overclaim.** Claiming "SOC 2 Type 2" without the trust-center citation, or "ZDR on" without the DPA clause ref. Every claim traces to the DPA pack from Chapter 1.
- **Inventories that silently exclude.** "The engagement team also used [tool] for [task]; it did not touch client data" — if it ran on an engagement-related task, it is on the inventory. The data-class field can be *public* or *firm-internal*; it cannot be omitted.

### The unused-but-approved rows

Tools that were approved for engagement use but ultimately not used still get a row. The row's volume field is "not used; approved as alternative to \[tool]." This matters for two reasons:

1. **Audit clarity.** The approval conversation happened; the inventory records it so neither party re-approves later.
2. **Pattern continuity.** The next engagement with the same client reuses the approval; the inventory leaves breadcrumbs.

## Example: a two-tool slice of the AI inventory

From the same mid-market insurance diagnostic (Chapters 1–2, 6). Showing two of the six rows to illustrate shape; a real inventory has one row per tool used.

> **Row 1 — Anthropic Claude 4-family via AWS Bedrock (client AWS tenant, `us-east-1`).**
>
> - *Stack:* Client AWS tenant; account owned by client CTO office; consultant team added as named users with SSO under client's IdP.
> - *Phase(s):* Research, analysis, synthesis.
> - *Data classes:* Firm-internal, client-general-under-NDA, client-confidential (M&A-track workstream).
> - *Volume:* Approx. 300 interactive sessions and 40k API calls over the six-week engagement, by the four-person engagement team.
> - *Logging:* Bedrock invocation logs captured in client CloudTrail; consultant Bedrock console access logged; retention 90 days per client policy; access restricted to engagement team + client's SecOps on request.
> - *Authority:* Anthropic enterprise DPA attached to Bedrock order; redline list from Chapter 1 pack (dated [date]) accepted; client AI Council exception not required (posture inside existing approved-AI inventory); signed by Client CTO + Engagement Principal.
> - *Published provider framework:* Anthropic Responsible Scaling Policy, current version — <https://www.anthropic.com/rsp>. Reviewed [date].
> - *Review cadence:* Weekly team review; two escalations to AI Council during engagement (both approved).
> - *Known limits + residual risks:* Model-weight security briefing requested from vendor and pending at engagement close; red-team depth on prompt-injection resistance deferred to a future engineering engagement with `ai-risk-engineer` or specialist advisor.
>
> **Row 2 — Perplexity Enterprise (consultant-side firm tenant).**
>
> - *Stack:* Consultant-side firm tenant; account owned by consulting firm.
> - *Phase(s):* Scoping, research.
> - *Data classes:* Public only; consultant-side firm-internal notes about queries. Explicitly never saw client data under NDA.
> - *Volume:* Approx. 100 queries over two weeks.
> - *Logging:* Firm-tenant admin logs; retention per firm policy; review not required by client.
> - *Authority:* Firm enterprise agreement with Perplexity (signed prior to engagement); client awareness of use for public-source desktop research only; no exception required because no client data was in scope.
> - *Published provider framework:* n/a (Perplexity is a specialist product, not a frontier-lab model provider); underlying models used by Perplexity are vendor-governed per Perplexity's own documentation.
> - *Review cadence:* Weekly team review.
> - *Known limits + residual risks:* Underlying-model composition in Perplexity's product is vendor-managed; consultant did not direct specific model routing; provenance of Perplexity-sourced facts is verified against primary sources per `mod-103` triangulation discipline before any deliverable use.

Two of six rows. The remaining four (Microsoft Copilot for M365 on client tenant, NotebookLM Enterprise on client tenant, Claude Code on consultant local dev workstation for internal engagement tooling, and an approved-but-unused row for a specialist translation API) follow the same ten-field shape. The composition map that accompanies these rows shows which deliverable sections consumed which tool and where human review sat between.

## Summary

- The engagement-scoped AI inventory is the ship-with-the-report artifact that answers, in one place, what tools the engagement used, on what data, with what logging, under what authority.
- Ten-field schema per tool row — tool+version, stack, phases, data classes, volume/pattern, logging, authority, provider framework, review cadence, known limits.
- One accompanying composition map shows how tools fed into each other and where human review sat.
- Three signatures at closeout — engagement principal, client sponsor, client's AI Transformation Lead (or equivalent inheritor).
- Maintained live from week one; closed in the final week. Week-eight-only inventories fail inheritance.
- Links upward into `mod-111`'s hand-off conversation and downward into `mod-109`'s provenance discipline.
- Next step — Chapter 8 is the explicit deferral rubric for what goes to `ai-risk-engineer` and `senior-ai-governance-architect` so the consultant doesn't over-scope into their work.
