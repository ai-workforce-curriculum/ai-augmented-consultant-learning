# Chapter 5 — The Research Charter and the Research Log

> *The question is not "did you do the research?" It is "can a partner, a client, or a regulator reconstruct how this claim reached the deck?"*

## Motivation

The first four chapters built the practice — commission a plural stack, triangulate, verify to primary sources, allocate verification depth by category, widen and prune the landscape. The practice is only as durable as the audit trail it leaves. Six weeks into the engagement, when the partner asks on a Tuesday afternoon why the deck says *"Retailer A reported ~200-300 bps reduction"* rather than *"industry sees 5-8% uplift"*, the honest answer has to be more than a memory. The honest answer is in two artifacts: the **research charter** that was written at the start of the phase, and the **research log** that was maintained through it.

This chapter is the discipline for producing those two artifacts. They are not theoretical — they are workpapers the engagement partner signs off on, the client's internal review team may ask to see, and in some engagements (governance-advisory, regulator-facing, high-stakes M&A) an external auditor or counsel may request. The sign-off chain in [`mod-109`](../../mod-109-honest-uncertainty-and-anti-hallucination/) formalises who signed what; the charter and log formalise what they signed off *against*.

## Core concepts

### Why the charter precedes the research

The research charter is written *before* the desktop phase opens. It is a one-to-two-page document that answers five questions:

1. **What research is in scope for this phase, and what is not?** A list of research questions mapped to the branches of the issue tree ([`mod-102/01`](../../mod-102-hypothesis-driven-consulting-with-ai-copilots/01-issue-trees-and-driver-trees-with-ai-generated-candidate-branches.md)). Questions the engagement will *not* answer in desktop research (routed to interviews / client data room / out of scope entirely) are named explicitly.
2. **What is the acceptable source profile for each category of claim?** The confabulation risk register ([Chapter 3](03-the-ai-confabulation-risk-register.md)) in one page, specialised for this engagement.
3. **Which AI tools will be used, under which data-handling posture?** Named tools (Perplexity Deep Research, Gemini Deep Research, Claude Research, NotebookLM, bespoke RAG) with the subscription tier, the training-on-data stance, and the retention posture. Where client-confidential data is involved, this reconciles against the DPA depth read in [`mod-108`](../../mod-108-client-side-ai-policy-and-vendor-selection/).
4. **What is the triangulation and verification policy?** The invariants from Chapters 1-3 restated in one paragraph: at least two independent tools; no AI-generated fact in a deliverable unverified against a primary source; exhibit footnotes name the primary source; verification depth per the risk register.
5. **Who signs off on what, and when?** The engagement-team sign-off chain restated for this phase: consultant verifies each claim at the per-category depth; manager / engagement-manager-equivalent reviews the research log before the deliverable draft; partner reviews the deliverable with spot-audit of selected log entries.

The charter is not elaborate; it is explicit. A partner who signs off on the charter at phase kickoff has signed off on *the rules* before the research starts, which is a better place to agree on them than after a steering-committee challenge.

### The charter template

A skeleton (populate for the engagement; keep the sections, adapt the content):

```
# Research Charter - {engagement name} - {phase name} - {date}

## Scope
In scope this phase:
- {research question 1, tied to issue-tree branch}
- {research question 2, ...}

Out of scope this phase (routed to):
- {question routed to interviews -> mod-104 lifecycle}
- {question routed to client data room -> NotebookLM / bespoke RAG}
- {question explicitly out of engagement scope, with rationale}

## Confabulation risk register (summary)
See attached one-pager; categories in play and verification depth:
| Category | Depth | Min source tier | Notes |
...

## AI tooling posture
Tool | Tier / Plan | Train-on-data | Retention | Fit-for-this-engagement notes
Perplexity Deep Research | {} | {} | {} | {}
Gemini Deep Research | {} | {} | {} | {}
Claude Research | {} | {} | {} | {}
NotebookLM | {} | {} | {} | {}
Bespoke RAG (if any) | {index version, hosting} | {} | {} | {}

Reconciled with the client's DPA posture per mod-108; redlines (if any)
noted in the engagement DPA log.

## Triangulation and verification policy
- Every claim is produced through at least two independent tools
  (different provider or different retrieval stack) per Chapter 1.
- Every AI-generated fact that will appear in a client-facing
  artifact is verified against a primary source via the five-step
  loop (Chapter 2) at the depth specified by category (Chapter 3).
- Exhibit footnotes cite primary sources (tier 1), not AI tools.
- AI-generated paraphrases are retained in the research log as
  provenance, not cited in deliverables.

## Sign-off chain
- Consultant: per-claim verification at category depth, logged.
- Manager / EM: research-log review before draft, written sign-off.
- Partner: deliverable review with spot-audit of {N} log entries.

## Risks & carve-outs
- {Known constraints: tool access, data-residency, time}
- {Flags where honest-uncertainty exhibits will be needed}
```

The charter is version-controlled alongside the engagement workpaper and is referenced in the deliverable's appendix when the engagement so requires.

### The research log — what it captures and why

The research log is a running record of every meaningful research *action* taken during the phase. It is *not* a summary of what was found; it is a provenance trail for *how*. The partner's audit question is "how did this claim reach the deck?" — the log answers it in one minute by naming the chain: prompt → tool run → AI report → primary-source read → verification disposition → deck sentence.

A reasonable log schema (adapt to the engagement's tools; some teams keep this in a spreadsheet, some in a markdown file per claim, some in a RAG-friendly directory):

```
Entry ID: 2026-11-14-003
Claim being established: "Retailer A reported markdown reductions
  from AI forecasting in FY2024."
Tied to issue-tree branch: Demand forecasting > peer deployment evidence
Risk category: Peer-retailer disclosed figure (full loop required)

Tool run 1:
  Tool: Perplexity Deep Research
  Model / version (if surfaced): {version string}
  Date-time: 2026-11-14 10:12 UTC
  Prompt file: prompts/retailer-a-markdown-shape-A.md
  Raw output file: runs/perplexity-2026-11-14-001.md
  Key AI-asserted claim: "3.2 pp reduction over 12 months; IR page URL"

Tool run 2 (independent):
  Tool: Gemini Deep Research
  Model / version: {version string}
  Date-time: 2026-11-14 10:47 UTC
  Prompt file: prompts/retailer-a-markdown-shape-A.md (same prompt)
  Raw output file: runs/gemini-2026-11-14-001.md
  Key AI-asserted claim: "Over 300 bps attributed to AI forecasting;
    Reuters summary URL"

Triangulation result:
  Agreement on existence of a disclosed reduction; disagreement on
  scope (retailer-wide vs. category-scoped) and figure (3.2 pp vs.
  200-300 bps). Flag for primary-source verification.

Verification:
  Primary source: Retailer A, Q3 2024 earnings call transcript,
    CFO prepared remarks, 2024-MM-DD, p. NN, {stable URL}.
  Verbatim excerpt: "Our AI-assisted forecasting pilot in the
    North American grocery category contributed roughly 200 to 300
    basis points of reduction in excess markdowns over the prior
    year, within that category."
  Discrepancies with AI reports:
    - Both AI reports overstated scope (retailer-wide vs category);
    - Perplexity's figure (3.2 pp) was outside the stated range;
    - Perplexity's cited URL did not contain the claim text.

Disposition:
  AI paraphrases discarded.
  Claim as it will appear in the deck: "In North American grocery,
    Retailer A reported markdown reductions of ~200-300 bps
    attributable to AI-assisted forecasting in FY2024."
  Exhibit footnote: Retailer A Q3 2024 earnings call transcript,
    CFO remarks, {date}, {stable URL}.

Sign-off:
  Consultant verified: {initials, date}
  Manager / EM reviewed: {initials, date}
```

The log entry fits on a single screen. It is tedious for the first week of an engagement and saves hours by the fourth, because the partner pre-read, the client's legal-review queries, and the re-drafting after steering-committee feedback all draw from it.

### Where the log lives

Three configurations work in practice; pick one that matches the engagement's data-handling posture:

- **Flat markdown files per claim, in the engagement workpaper repo.** One `claims/{YYYY-MM-DD}-{slug}.md` per claim, each a copy of the schema above. Pros: diffable, greppable, resilient. Cons: discovery is manual.
- **Spreadsheet (Excel / Sheets) with one claim per row.** Works well if the engagement team is comfortable in spreadsheet. The raw output and primary-source files are linked; the row carries the audit metadata. Pros: filterable, sortable. Cons: long free-text fields are awkward.
- **Lightweight tool-backed log (Notion / Confluence / internal firm tool).** Fine if the engagement data policy permits. Same schema, nicer navigation.

What does not work: no log at all, or only a mental model of "I checked everything." The absence of the log is not a time saving; it is a transfer of risk from the moment of the research to the moment of the partner review.

### Prompts as versioned artifacts, outputs as frozen artifacts

Two specific moves support the log's audit purpose:

- **Prompts live in a `prompts/` directory in the workpaper, versioned.** If the engagement re-runs the sweep after a stakeholder interview surfaces new terms, you want to know which prompt produced which output. Prompts are workpapers, not one-off messages.
- **Raw AI outputs are saved verbatim, with no edits.** If you need to annotate, do it in a *copy* with clear notation. A partner spot-audit must see what the model *actually* produced, not a tidied-up version. This is also how you spot in retrospect that a tool went through a regression or a prompt change — the pattern is only visible in the raw outputs.

The disk cost is negligible; the audit cost of losing this is large.

### The partner spot-audit, and why log quality matters

A well-run engagement partner does not re-verify every claim. They *spot-audit* — pick three to five claims at random from the deliverable, ask the engagement team to show the log entries, and judge from those entries whether the discipline held across the body of work.

A spot-audit that finds:

- Clear prompts, two independent tool runs, a primary-source transcription, and a disposition for each of the sampled claims → the partner signs off on the discipline, extends trust to the rest.
- Missing log entries for one of the sampled claims, or log entries where the primary source is "per Perplexity" → the partner demands a re-verification pass across the deck. The engagement timeline goes sideways.

The log's quality is engagement risk management. A ten-minute entry at the moment of research is a one-minute question at partner pre-read; the same entry absent at partner pre-read is a full day re-verifying the deck.

### Red flags a well-kept log surfaces

Beyond the audit function, the log is a diagnostic instrument on the research itself. Patterns you can spot from reviewing the log mid-phase:

- **Repeated fabricated URLs from a specific tool for a specific claim category.** Signal that the tool-category pair is unreliable this quarter; tighten the register and the triangulation partner for that category.
- **Triangulated agreement rate below ~50% on a category.** Signal that the category is genuinely hard (not well-established) or that your prompts are drifting. Either way, re-shape the prompts and consider escalation.
- **Verification taking much longer than budgeted for a category.** Signal that the register's depth is too high for the stakes, or that the category is harder than scoped. Partner conversation.
- **No log entries for a branch of the issue tree the deliverable is about to address.** Signal that an entire topic has gone un-researched and will be improvised in the deliverable — the exact failure mode the discipline exists to prevent.

The mid-phase log review (a 20-30 minute glance by the manager / EM) catches these before they become partner-review surprises.

### The "how did this claim reach the deck" answer

The purpose of all of this — charter, log, prompts, outputs, verification transcriptions, disposition — is to answer one question in one minute, for any claim in the deliverable:

*"Open the log at entry ID {X}. Here is the prompt I used; here are the two tool runs; here is the primary source I read and the verbatim text; here is the discrepancy I found with the AI reports; here is the sentence I wrote with the primary-source footnote. Here are the sign-offs. Would you like to see the primary source?"*

That answer is what an honest engagement delivers. The charter and the log are what let the consultant give it on a Tuesday afternoon without a scramble.

### The deliverable-handover inheritance

When this engagement ends and hands off — to another phase, to a different team, to the client's in-house AI Transformation Lead ([`mod-111`](../../mod-111-change-management-for-client-side-ai-adoption/)) — the charter and log travel with the deliverable. The client's in-house team, auditing the AI-use posture a year later, should be able to look up any claim in the engagement deck and reconstruct its chain. This is the engagement's contribution to the client's own honest-AI practice.

## Example: the retailer's charter and log, end-of-phase

By the end of the retailer's desk-research phase, the artifact state is:

- **Charter** (1.5 pages): 12 scoped research questions tied to the retained issue tree. 5 out-of-scope questions routed to interviews. Risk register with 8 categories, explicit depth per category, minimum source tier. AI tooling table with Perplexity Pro, Gemini Advanced (Workspace with scope note), Claude (Enterprise on client account), NotebookLM (free tier for a bounded set of public filings and the client's provided public filings; no client-confidential ingestion given DPA constraints). Triangulation and verification policy restated. Sign-off chain: consultant → EM mid-phase → partner at deliverable pre-read with 5-entry spot-audit.
- **Prompts directory** (`prompts/`): ~15 versioned prompts — three Shape A templates (peer-retailer disclosures, regulator statistics, peer-reviewed research), one Shape B template (NotebookLM corpus questions), three Shape C templates (direct, adjacent, analogue sweeps), plus engagement-specific variants.
- **Raw outputs directory** (`runs/`): ~60 raw files across Perplexity and Gemini runs, each timestamped.
- **Claims directory** (`claims/`): ~45 claim entries following the schema above. 30 reached the deck in some form; 10 were discarded after verification; 5 were escalated to interview.
- **Partner pre-read spot-audit**: 5 claims sampled at random. 4/5 had primary-source transcriptions matching deck sentences exactly. The 5th had a tier-3 analyst-firm citation where the register required tier-1; flagged, verified in the next 40 minutes, deck sentence tightened, log updated. Partner signed off.

The deliverable ships with the exhibit footnotes resolving to primary sources, the governing thought carried through, the honest-uncertainty ranges preserved. The charter and log go into the engagement archive, available to the client's internal review team on request.

The research did not *produce* the deliverable. The deliverable rested on the research, and the research rested on the discipline — commissioned, triangulated, verified, logged, signed-off.

## Summary

- The research charter is written *before* the desktop phase opens. It names in-scope and out-of-scope questions, the confabulation risk register for the engagement, the AI tooling posture (with DPA reconciliation), the triangulation and verification policy, and the sign-off chain. The partner signs off on the charter; this is agreement on the rules before the research starts.
- The research log is a running provenance trail. One entry per claim, capturing the prompt, the two independent tool runs, the triangulation result, the primary-source verification with verbatim excerpt, the disposition, and the sign-off.
- Prompts live in a versioned `prompts/` directory; raw AI outputs are saved verbatim in `runs/`; claim entries live in `claims/` or an equivalent schema-driven store.
- The partner spot-audits a small sample of log entries at pre-read. The log's quality is engagement risk management — minutes at the moment of research, saved days at review.
- The log is also a diagnostic instrument mid-phase: patterns of fabricated URLs, low triangulation agreement, verification over budget, or whole issue-tree branches with no entries all surface in the log review.
- The audit answer to "how did this claim reach the deck?" is a one-minute walk of the log entry: prompt → tool runs → primary source → disposition → footnote → sign-offs.
- The charter and log travel with the deliverable at handover. The client's own AI-use review a year later reconstructs any claim from the engagement's chain.
- Together with Chapters 1-4, this closes the module's operating rule: **commission a plural AI research-assistant stack, triangulate across two independent tools, verify to primary sources per a category-specific depth, carry citations to the exhibit footnote, and leave an audit trail the engagement partner can walk in one minute.**
