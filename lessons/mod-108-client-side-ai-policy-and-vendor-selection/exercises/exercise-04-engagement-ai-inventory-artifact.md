# Exercise 04 — Engagement AI Inventory Artifact

**Estimated effort:** 4 hours.

## Objective

Produce the ship-with-the-report **engagement-scoped AI inventory** for a specific engagement: the one-to-two-page artifact that answers, in one place, which AI tools the engagement used, on what data, with what logging, under what authority. The output is the artifact the client's in-house AI Transformation Lead inherits at closeout and that an internal audit or regulator would ask for first.

The exercise synthesises the work of Exercises 01–03 into a single hand-off document. If Exercises 01–03 produced the raw material — DPAs, tool-selection matrix, policy exhibit — this exercise produces the summary the client actually inherits.

## Prerequisites

- Chapter 7 of this module (the ten-field schema, the composition map, maintenance rhythm, signatures, common failure modes).
- Chapters 1, 2, and 6 for the DPA, tool-selection, and provider-framework vocabulary that fills the inventory's fields.
- The outputs of Exercises 01, 02, and 03 for the same engagement context — the inventory is cheaper to write when it is referencing those artifacts rather than re-authoring content.
- The same engagement context used in Exercises 01–03 (ideal) or a well-specified hypothetical (acceptable) from [`projects/`](../../../projects/).
- Two hours of drafting; sixty minutes for the composition map; thirty minutes for self-review; thirty minutes for the "known limits" pass and the deferral section.

## Steps

1. **Fix the engagement context in one short paragraph.** Client, charter, duration, team composition, period the inventory covers. State the point-in-time explicitly ("this inventory covers the engagement period \[start–end]; it is not a forward commitment"). Three or four sentences; the context lives in the policy exhibit — here it is just orientation.
2. **Enumerate every AI tool the engagement used.** Include tools used across all phases (scoping, research, analysis, synthesis, deliverable drafting, workshop, handover). Include tools used by the firm-side team *and* by the client-side team if they participated in engagement work. Include the specific tier and the stack per the Chapter 2 vendor-and-tier-and-stack triple format. Include approved-but-unused tools as separate rows per Chapter 7.
3. **Fill the ten-field row for each tool.** Per Chapter 7:
    - Tool name + version
    - Stack (consultant / client / hyperscaler-on-client-tenant / split); account owner; SSO tenant
    - Engagement phase(s) used
    - Data classes seen (explicit; no "varies")
    - Volume and pattern (order-of-magnitude)
    - Logging (what, where, retention, access)
    - Authority (DPA + order form + redline disposition + policy-exception reference, each with date and signatory)
    - Published provider framework (per Chapter 6; `n/a` is acceptable for non-frontier-lab tools with one-line reason)
    - Review cadence during engagement (who, how often, what escalations)
    - Known limits + residual risks (be specific; routes depth to `ai-risk-engineer`, `senior-ai-governance-architect`, vendor security briefing, etc.)
4. **Draw the composition map.** One diagram or a compact table showing which tools fed into which others, where human review sat in the chain, and which deliverable sections (deck, memo, model, workshop output) consumed which tool. If diagramming is not practical, a seven-column table (section → primary tools used → secondary tools → human reviewer named → review artifact → data classes touched → audit trail reference) is acceptable.
5. **Write the "what this inventory does not cover" paragraph.** One paragraph. State explicitly: (a) this inventory covers engagement-period use only; (b) controls, mitigations, and engineered-risk depth route to `ai-risk-engineer`; (c) enterprise-wide AI inventory extension and control-library architecture route to `senior-ai-governance-architect`; (d) counsel and procurement own their respective lanes. Name the specific client-side counterparts where known.
6. **Collect the signatures block.** Three signatures per Chapter 7 — engagement principal (or firm-authorised signatory), client sponsor, client's AI Transformation Lead (or named inheritor where no formal Transformation Lead exists). Add names, roles, dates.
7. **Self-review against the common failure modes.** Per Chapter 7: no "varies" entries; no silent tools (every tool used is on the inventory or explicitly excluded); the composition map is present; no overclaims ("ZDR on" has a DPA citation); no silent exclusions (every tool used in engagement work is present).
8. **Compress to one or two pages** (plus the composition map which may spill to a third page if diagrammed). If the inventory is longer, you are over-scoping or over-explaining; trim.

## Starter guidance

- Start by pulling data from your Exercise 02 tool-selection matrix — the matrix already names tools, tiers, and stacks. The inventory extends with volume, logging, authority citations, and known limits.
- Pull DPA references from your Exercise 01 pack. The *authority* field is where the DPA + redline disposition + order-form citation lives; keep it tight.
- For the volume field, order-of-magnitude is fine — "~50 interactive sessions" rather than a precise count. The inventory is not a usage telemetry report.
- For the logging field, name the log destination specifically (client CloudTrail; vendor admin console; firm's SSO audit log). Vague entries fail audit.
- For the known-limits field, bias toward explicit honesty. "Model-weight security briefing requested from vendor and pending at engagement close" is better than silence; silence looks like a false "nothing to worry about."
- If a tool is approved-but-unused, keep the row. The row is the record of the approval conversation.
- Keep the composition map legible. If it is unreadable, a client's internal audit will not use it.
- Write for the inheritor. The Transformation Lead needs to be able to look at a specific number in the deck, find the deliverable-section row in the composition map, find the primary tool, find the tool's inventory row, find the authority — in under three minutes. Test this path on your own inventory before signing off.

## Acceptance criteria

The inventory is complete when:

- Every AI tool used during the engagement (across all phases and both teams) has a row; approved-but-unused tools are included as separate rows.
- Every row has all ten fields filled; no "varies" entries; no silent omissions.
- Vendor-and-tier-and-stack triples (not just vendor names) are used in the tool-name field.
- Authority citations reference the DPA + order form + redline list + exception approval (where any) by document, date, and signatory.
- Published-provider-framework fields cite the current version and a review date; `n/a` entries carry a one-line reason.
- Logging fields name destination, retention, and access concretely.
- Known-limits fields are explicit about what is deferred and to whom.
- The composition map (diagram or compact table) traces from deliverable section → tool → human reviewer → audit trail reference.
- The "what this inventory does not cover" paragraph names the four routing lanes (engineered-risk depth, governance architecture, counsel, procurement) with client-side counterparts where known.
- The signatures block has three named signatories (engagement principal, client sponsor, Transformation Lead or named inheritor) with roles and date lines.
- The inventory fits in one to three pages (one or two for the rows plus one for the composition map if diagrammed).
- A fresh reader can trace a specific deliverable artifact back to its primary tool, authority, and logging destination in under three minutes.

## Stretch goals

- **Run the "forensic drill."** Pick one specific number, chart, or paragraph from the engagement's final deliverable. Starting from the deliverable, trace: which tool contributed to it; who the human reviewer was (per `mod-109` provenance discipline); which DPA / authority applied; where the interaction log lives; what `known limits` applied. Document the trace. If any step is blocked, the inventory has a gap — fix it.
- **Produce the Transformation-Lead walk-through script.** One page. "Here is what you are inheriting: six tool rows, one composition map, three signed authorities, two residual risks routed to \[named next steps]. Here is what happens next: your team re-reviews the policy exhibit against your enterprise control library (routed to `senior-ai-governance-architect`); your engineering team commissions the pre-deployment TEVV against OWASP LLM01–10 for the three customer-facing deployments (routed to `ai-risk-engineer`); your privacy office confirms the DPA redline dispositions." This is the script for the Chapter 7 handover meeting that `mod-111` covers.
- **Extend the inventory with a "future-state delta."** One page naming the deltas between the engagement-period inventory and what the client's enterprise-level inventory would need to add (other BU tools, other vendors, retail / commercial / wealth lines at a bank, HR Copilot deployments, etc.). This is explicitly `senior-ai-governance-architect` scope; your delta is the scoping input, not the delta itself.
- **Identify three audit-ready improvements** the inventory would need to meet full ISO 42001 clause 7/8 documentation standards. Rank by effort vs. value. Hand the ranking to the Transformation Lead; it is cheap and high-leverage.
- **Walk the inventory past a peer who reviewed Exercises 01–03** and capture the one inconsistency across the four artifacts you did not catch. Four artifacts (DPA pack, tool matrix, policy exhibit, AI inventory) that drift from each other by week eight is a common failure mode; the walk-through is how to catch it.
