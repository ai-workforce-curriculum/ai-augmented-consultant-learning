# Chapter 6 — Provider-Side Deployment-Tier Framings: Anthropic RSP, OpenAI Preparedness Framework, DeepMind FSF

> *You do not need to run a frontier-lab safety programme. You do need to read three published documents cold, so that when a client asks "why is this model tier gated the way it is?" you can answer without calling the vendor.*

## Motivation

By 2025–2026 the major frontier-model labs publish self-imposed deployment-safety frameworks that gate progressively more capable models behind progressively stronger safeguards. These are internal governance commitments, not regulations. They matter to a client-facing consultant for three practical reasons:

1. **Vendor-tier choice rationale.** When the consultant tells a client "we are running Claude 4-family via Bedrock with zero retention and these guardrails," the client's AI Council will reasonably ask *why those guardrails*. The answer is in Anthropic's **Responsible Scaling Policy (RSP)**, OpenAI's **Preparedness Framework (PF)**, and Google DeepMind's **Frontier Safety Framework (FSF)**. A consultant who can walk the client through the relevant lab's framework turns a vendor conversation into a governance conversation.
2. **Model-dependent deliverables.** Where the engagement scopes a prototype or a model-dependent deliverable, the lab's own deployment commitments flow through to the capabilities the prototype can rely on and the guardrails already in place. The consultant frames this; the engineering peer (`applied-ai-engineer`, `agentic-ai-engineer`) builds against it.
3. **Reading the room on capability headlines.** When the client reads a capability headline — "model X solves PhD problems" — the lab's framework is where the public discussion of what that capability unlocks (and what safeguards apply) actually lives. It is the bridge between capability-benchmark marketing and client policy.

These three frameworks are not equivalent. They are not aligned. Each lab structures its own commitments differently. The consultant's job is to be able to read each cold, not to synthesise them into a single meta-framework.

## Core concepts

### What "deployment-tier framing" means

Each lab's published framework sets:

- **Capability thresholds** — level-based thresholds of model capability (or, for OpenAI PF, specific category tracks) that trigger different internal safeguards.
- **Safeguards** — the minimum set of security, deployment, access-control, and monitoring commitments the lab will apply before deploying a model above each threshold.
- **Evaluation protocol** — how the lab evaluates models against the thresholds, including the role of external red-teams and third-party reviewers.
- **Governance and iteration** — how the framework itself is revised, by whom, and on what cadence.

The frameworks are voluntary and lab-defined. Each has been revised; expect further revisions. The consultant cites "the current published version as of [date]" rather than a specific capability-level identifier (e.g., "ASL-3" or "High") that may change between the engagement charter and the final deliverable.

### Anthropic — Responsible Scaling Policy (RSP)

Anthropic's RSP introduces **AI Safety Levels (ASLs)** — a tiered classification of model capability, modelled loosely on biosafety-level thinking, that attaches commitments on deployment and security measures to each level. At a higher ASL, Anthropic's commitments span:

- **Evaluations before deployment** — capability evaluations in specified risk categories (including CBRN uplift, autonomous-replication precursors, and cyber-offense precursors), with pre-committed conditions under which deployment pauses.
- **Deployment safeguards** — access controls, use-case restrictions, deployment-side detection, model-weight protection commitments, and documented transparency.
- **Governance and external review** — the Responsible Scaling Officer role, board-level governance of the policy, and specific external red-team and government engagement commitments.

The RSP has been through public revisions; Anthropic publishes the current version and prior versions at <https://www.anthropic.com/rsp>. The level-30 consultant reads the current version before citing it in a client deliverable. <!-- needs-research: ASL thresholds, named evaluation partners, and specific commitments are updated in each revision of the RSP; confirm current ASL designations and commitments from the live RSP page before citing in a client-facing exhibit. -->

What the client cares about:

- **Why their Claude-based deployment inherits specific safeguards.** The RSP is the backing document.
- **What disclosures the lab has made about capability evaluations.** Clients in regulated sectors cite this when their own compliance function asks about model safety.
- **How the lab updates the framework.** Clients plan vendor review on the same cadence.

### OpenAI — Preparedness Framework

OpenAI's **Preparedness Framework** (introduced 2023; subsequently revised) tracks models on specific **risk categories** — including cybersecurity, CBRN (chemical, biological, radiological, nuclear), persuasion, and model autonomy — and classifies each category into tiered risk levels (e.g., Low / Medium / High / Critical). Deployment and further-development decisions are gated against these levels. The framework names the **Safety Advisory Group** / preparedness team structure and the escalation path to leadership and the board.

Primary source: <https://openai.com/safety/preparedness/> and the published framework document. <!-- needs-research: OpenAI has revised the Preparedness Framework; risk categories, exact threshold names, and governance roles may have been updated. Confirm against OpenAI's current published framework before citing. -->

What differs from the Anthropic RSP from a consultant-reading perspective:

- OpenAI's framework is organised by **risk category** with internal grades per category, rather than by a single ASL-style capability tier.
- The language is deployment-and-development-gated rather than ASL-biosafety-analogous.
- The Safety Advisory Group plays a role analogous to Anthropic's Responsible Scaling Officer / board oversight, with its own escalation pathway.

### Google DeepMind — Frontier Safety Framework

Google DeepMind's **Frontier Safety Framework (FSF)** introduces **critical capability levels (CCLs)** across capability tracks (autonomy, cybersecurity, bio, ML R&D, among others) and commits to applying **specified mitigations** when a model approaches or crosses a CCL. The framework names **early-warning evaluations** at defined cadences and identifies safety-case review as the mechanism for gating further development or deployment.

Primary source: <https://deepmind.google/discover/blog/introducing-the-frontier-safety-framework/> and the published FSF document. <!-- needs-research: the FSF's capability tracks, exact CCL designations, and committed mitigations are updated in each revision; confirm against the current published version before citing. -->

What differs structurally:

- CCLs are organised by capability track and defined as *when a model approaches the level*, not only when it crosses it — the mitigations begin before the threshold.
- The FSF explicitly invokes the **safety-case** methodology (argument-and-evidence structure, familiar in aviation and nuclear safety) as a governance mechanism.
- Mitigations distinguish **model-weight security** controls from **deployment-side** controls as separate work streams.

### A consultant's reading of the three

For a L30 consultant: the frameworks are vendor-published documents that **explain** why a vendor's current deployment posture looks the way it does. They are **not** regulatory artifacts; the consultant does not treat them as enforceable or as a substitute for the client's own governance. What the consultant should be able to do:

1. **Name the three documents, their publishers, and the version/date currently in effect.** Primary links in [`resources.md`](resources.md).
2. **Walk a client through the applicable framework for the vendor the engagement is using,** at a one-paragraph summary level, citing the framework's own section headings. The consultant does not paraphrase deep technical content; the consultant orients.
3. **Translate a framework commitment into what it means for the client's deployment.** For example: "The vendor applies model-weight security commitment Y, which means the weights for the model you are consuming are hosted in a specific environment; your SecOps team can request a vendor security briefing under your DPA for details."
4. **Know what is not in these frameworks.** Model-release timing, business roadmap, feature-level capability details, and most quantitative evaluation results are not in the frameworks. Those come from vendor product documentation and relationship conversations, not the safety frameworks.
5. **Explicitly avoid synthesising them into a meta-framework.** The labs differ on purpose; a consulting "comparison chart" treats them as equivalent when they are not. Instead, the exhibit cites each framework individually alongside the vendor it belongs to.

### Where provider-side framings appear in the engagement artifacts

Two places:

- **The AI inventory (Chapter 7).** Under each vendor row: "Published deployment framework: [framework name, current version link]. Last reviewed: [date]." This sits in the "what the client agreed to" column.
- **The AI-use-policy exhibit (Chapters 3–5).** In the Govern and Manage columns, one line per vendor: "Vendor X operates under [RSP / Preparedness Framework / FSF, version Y]. The client's AI Council reviews vendor-framework updates on each publication."

Neither artifact copies framework content. Both cite and link. The point is to make the framework part of the exhibit's record so the client inherits an auditable trail of what they relied on, not to teach the client the framework.

### What to do when a client asks "is the vendor really doing this?"

Twice-a-year interview question from an engagement sponsor: "Is Anthropic / OpenAI / Google really following their own framework?" The level-30 consultant's honest answer is:

- These frameworks are **voluntary self-commitments**. They are not externally enforced; the labs can revise them.
- There is **public-interest reporting** from lab transparency pages, system cards, and third-party red-team partners (e.g., US AI Safety Institute, UK AI Security Institute) that triangulates against the frameworks. The consultant cites these; the consultant does not opine on sufficiency.
- Deeper evaluation of frontier-lab safety commitments is not level-30 work. It is **AI governance architect** (`senior-ai-governance-architect`, L50) and **AI risk engineer** (`ai-risk-engineer`, L25) scope, and in regulated client contexts it is counsel + CAIO scope.
- The hand-off script: *"The vendor's current published commitments are X. The current publicly reported external evaluation is Y. Whether that is sufficient for your deployment is a client-governance decision — I can route you to a specialist advisor and to counsel for depth."*

That is the honest answer. Clients notice when it is given honestly rather than paraphrased.

## Example: the vendor row in the AI inventory, with framework citation

One row of the AI inventory for the mid-market insurance diagnostic (Chapter 2 / Chapter 7 cross-reference):

> **Vendor:** Anthropic (Claude 4-family, consumed via AWS Bedrock on client's AWS tenant, `us-east-1`).
> **Tier:** API via Bedrock with zero-data-retention on request, EU residency n/a (US-tenant client), customer-owned encryption keys.
> **DPA:** Anthropic enterprise DPA attached to the client's Bedrock-mediated order form; redline list (Chapter 1 pack) accepted on [date]; signed by [role].
> **Published deployment framework:** Anthropic Responsible Scaling Policy, version [vX], published [date] — <https://www.anthropic.com/rsp>. Reviewed by AI Council on [date]; next scheduled review on next published revision.
> **What the client agreed to:** No training on client data; ZDR for the covered API endpoints; audit logging at the Bedrock tenant level; sub-processor list per Bedrock DPA; incident notification per the signed DPA.
> **What this row does not cover:** Model-weight security commitments (route to vendor security briefing); capability-evaluation depth (route to `ai-risk-engineer` peer or specialist advisor); long-run framework-revision commitments (route to the AI Council's vendor-watch schedule).

One row; one paragraph; one explicit "this row does not cover" line that routes the deep questions appropriately.

## Summary

- The three provider-side frameworks — Anthropic RSP, OpenAI Preparedness Framework, DeepMind FSF — are voluntary, lab-published commitments; they are not regulations.
- Each is structured differently (ASL tiers; risk-category grades; CCLs across tracks). Read each cold in its own terms; do not merge them into a meta-framework.
- The consultant uses these framings in two places on an engagement: the AI inventory (Chapter 7) and the policy exhibit's Govern / Manage columns (Chapter 3).
- Depth on evaluating whether a lab's commitments are sufficient defers to `ai-risk-engineer` (L25) and `senior-ai-governance-architect` (L50), and to counsel in regulated contexts.
- The honest hand-off script for client questions about framework sufficiency: cite current commitments, cite current external-review signals, and route interpretation.
- Next step — Chapter 7 is the engagement-scoped AI inventory artifact that ties DPAs (Ch. 1), tool-selection (Ch. 2), policy citations (Ch. 3–5), and provider frameworks (this chapter) into one page the client inherits.
