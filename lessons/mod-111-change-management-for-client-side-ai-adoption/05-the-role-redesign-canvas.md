# Chapter 5 — The Role-Redesign Canvas

> *The canvas is where the workforce-impact map becomes something a person can live inside. One page per role; four quadrants; explicit verification discipline; the client's HR function reads it as the new job description.*

## Motivation

The workforce-impact map from Chapter 4 is diagnostic. The role-redesign canvas is prescriptive. It is the artefact that answers the question the affected worker is actually asking when they hear "AI is changing my role": *what, concretely, am I doing differently on Monday?*

A canvas that is honest about what AI produces, what the human owns, and how the two combine is usable. A canvas that pastes AI language onto the old job description is slide-ware. This chapter defines the artefact and the discipline that produces a canvas of the first kind.

## Core concepts

### What the canvas is

The role-redesign canvas is a one-page-per-role artefact with four quadrants plus a header and a footer. The quadrants, read clockwise from the top-left:

- **Human-owned work.** The tasks the human still owns end-to-end. These come from Chapter 4's outside-the-frontier classifications and from tasks where judgement, relational work, or firm-specific tacit knowledge are the point. The quadrant is a bulleted list with per-task weekly time estimate.
- **AI-produced, human-verified work.** The tasks AI produces a draft on and the human reviews, judges, edits, and owns the final version. These come from Chapter 4's augmented classifications with high confidence. The quadrant names the specific AI tool, the specific verification discipline, and the expected verifier-time per task.
- **AI-produced, lightweight-review work.** The tasks AI produces reliably enough that the human review is lightweight — a glance for obvious error, not a line-by-line verification. These come from Chapter 4's substituted classifications. This quadrant is small in 2026 and should remain small; most "substituted" claims deserve the Chapter 4 confidence-band discipline before they move here.
- **Pilot / experiment work.** The tasks where the Chapter 4 classification is medium-or-low confidence, or where the frontier is likely to move within the engagement horizon. The quadrant is a short list with a named pilot, a named owner, and a success criterion.

Above the quadrants, the **header** names the role, the pre-redesign role summary, the post-redesign role summary (one sentence each), the client-side role owner (typically the function head), and the HR-side owner who will carry the role into the official job description.

Below the quadrants, the **footer** names the verification discipline (the specific review steps), the escalation path (what happens when the AI-produced output fails verification repeatedly), and the measurement commitments that feed Chapter 6's cadence.

The canvas is one page. It is deliberately laid out as a canvas (quadrants, visible structure) rather than as a bulleted document, because the audience — the role holder, the function head, HR, the AI Enablement Lead — reads it as a picture of the role, not as a policy document.

### What makes a canvas usable vs. slide-ware

Four properties separate the two.

- **Each quadrant has time estimates that sum to ~100% of a workweek.** If the pre-redesign workweek was 40 hours and the four quadrants add to 40 hours (or 35 hours plus 5 explicit hours of slack), the canvas is operational. If the quadrants are bulleted lists without time estimates, the role holder cannot plan their week against it.
- **The AI-produced quadrants name the specific tool and the specific verification step.** "Analyst uses AI to produce the monthly reconciliation" is not usable; "Analyst uses the firm's Claude Enterprise instance, the Oracle Fusion retrieval connector, and the finance-team-maintained reconciliation prompt library; verification step is the two-source cross-check against the GL extract per the finance-verification checklist" is usable.
- **The human-owned quadrant is non-trivial.** A role whose human-owned quadrant is empty or trivial is not a redesigned role; it is a role being eliminated, which is a different artefact and a different client decision (Chapter 1's ethical line). A credible canvas has 20–60% of the workweek in the human-owned quadrant for 2026-era roles.
- **The pilot quadrant is explicit about its uncertainty.** Each pilot has a named hypothesis, a named owner, a specific duration, and a specific criterion for promotion to one of the other three quadrants or retirement.

### The canvas is drawn with the role holders in the room

The most common failure mode for a role-redesign canvas is that it is drawn in a conference room by consultants and the HR function, with no role holders present. The canvas produced that way misses the tacit-knowledge content of the role, misses the parts of the role that are invisible to the function head, and lands at the role holder's desk as something done *to* them. The published change-management canon (Prosci / ADKAR, Bridges transitions, Edmondson on psychological safety) all point to the same conclusion: changes that affect the shape of work land better when the affected worker has visible authorship.

Practical consequence for the consultant:

- **Interview three to five role holders per role.** Per `mod-104`'s qualitative discipline. The interviews surface the invisible tasks, the real pain points, and the unspoken tacit knowledge.
- **Workshop the first-draft canvas with role holders.** Per `mod-107`'s workshop design. Two to three hours is usually enough.
- **Name the role holders in the canvas acknowledgments.** Not a cosmetic gesture — it makes the authorship visible.

The consultant does not substitute role-holder authorship for the function head's or HR's sign-off (those are still required). But the canvas without the role holders is thinner and more likely to miss.

### The verification discipline per quadrant

The AI-produced quadrants each carry a specific verification discipline. The discipline lands in one of four shapes, from heaviest to lightest.

- **Two-source verification.** The AI-produced output is cross-checked against a second independent source. This is the standard for substituted-classification tasks that touch external-facing numbers (financial disclosures, regulatory filings, customer-facing commitments). The verification time is roughly 30–50% of the saved-production time, which is a real cost; the Chapter 6 measurement cadence tracks it.
- **Spec-based verification.** The AI-produced output is checked against a specific spec or template (e.g., "every line in the reconciliation must tie to a GL account; every account must balance to prior-period plus activity"). This is the standard for structured-output tasks. Verification time is roughly 15–30% of the saved-production time.
- **Sampling verification.** For high-volume, low-stakes output, the verifier samples a fraction of the output rather than checking every item. This is the standard for high-volume analytical output where the cost of per-item verification exceeds the value. Sampling thresholds are named in the canvas and are a Chapter 6 risk-appetite decision.
- **Judgment-only verification.** The verifier reads the output and makes a holistic judgment, without a specific check-step. This is the lightest discipline and is appropriate only for low-risk output where the worker's judgment itself is the verification. Most AI-produced content should NOT use this discipline in 2026; it is appropriate for internal-draft prose and little else.

The canvas names which discipline applies to which task. A canvas without named discipline is not operational; the role holder will converge on either over-verification (cancelling out the productivity gain) or under-verification (producing the incidents that destroy the program).

### The escalation path

The footer of the canvas names the escalation path: what happens when AI-produced output fails verification repeatedly. The path has three steps.

- **Local calibration.** First several failures — the function's AI champion (per Chapter 2's volunteer-army step) adjusts the prompt library, the retrieval connectors, or the verification checklist. The function resolves it internally.
- **Engineering-side escalation.** Persistent failures across workers — the issue routes to the firm's AI engineering function or to `ai-risk-engineer` depth if the firm has that role in-house. Guardrails, evaluation-harness updates, or model-switch decisions happen here.
- **Program-level escalation.** Patterns that imply the task category has been misclassified on the Chapter 4 map — the issue routes to the AI Enablement Lead (Chapter 9) for a map revision, a pilot, or a retreat on the canvas commitment.

The escalation path in the canvas is a short block. The detailed incident-response process is a separate artefact, usually inherited from the `mod-108` policy exhibit.

### How the canvas evolves

A role-redesign canvas is not a point-in-time artefact. The three-year outlook from Chapter 4 anticipates movement, and the pilot quadrant is explicitly where that movement is experimented with. The engagement produces the first version; the AI Enablement Lead (Chapter 9) maintains it. The canvas is versioned, and the version history tracks what moved from pilot into one of the other quadrants and when.

The expected evolution over 24–36 months, for a 2026-era professional role:

- **The pilot quadrant shrinks and then regrows.** Specific pilots graduate into commitments; new pilots are opened as the frontier moves.
- **The AI-produced-with-lightweight-review quadrant grows modestly.** Specific task categories that have moved from medium to high confidence at Chapter 4's classification shift here.
- **The human-owned quadrant does not shrink to zero.** The published literature (Chapter 3) and the deployment-framework reading (Chapter 7) do not support a prediction that the human-owned quadrant disappears on a three-year horizon for 2026-era professional roles. Canvasses that assume disappearance are miscalibrated.

The consultant writes the first canvas honestly. The AI Enablement Lead carries the maintenance.

### The canvas as the new job description

The canvas is the input HR uses to write the new job description, the performance review criteria, and the recruiting posting. The sequence is:

- **The canvas is co-signed** by the function head, HR, and the sponsoring executive at engagement end.
- **HR drafts the new job description** from the canvas during the handoff period. The consultant reviews but does not author the HR document (HR owns the formal document).
- **The performance review criteria update.** Performance against the human-owned quadrant, and the verifier-defined quality on the AI-produced quadrants, are the primary review criteria. "Prompt volume" and similar surface metrics are not primary review criteria.
- **The recruiting posting updates.** New postings for the redesigned role reference the post-redesign summary. Existing role holders are grandfathered until the upskilling path (Chapter 6) closes the gap.

The canvas is the bridge between the engagement artefact and the client's ongoing HR operations.

## Example: a role-redesign canvas for the Senior Financial Analyst role

Header:

- *Role:* Senior Financial Analyst, Commercial Finance.
- *Pre-redesign summary:* Produces monthly reconciliations, standard-template analysis, and ad-hoc business-partner analysis; builds the FP&A deck; reviews junior analyst work. ~40 hours/week.
- *Post-redesign summary:* Owns judgment and verification on AI-produced reconciliations, standard analyses, and deck drafts; retains end-to-end ownership of ad-hoc novel synthesis and business-partner relationships; reviews junior analyst work with a shared-verifier discipline. ~40 hours/week.
- *Role owner:* Head of Commercial Finance.
- *HR owner:* Director of Compensation & Benefits, FP&A talent.

Quadrant 1 — Human-owned (estimated 16 hours/week):

- Ad-hoc novel synthesis for business partner (10 h).
- Stakeholder communication: business-partner meetings, cross-functional working sessions (4 h).
- Training and professional development (2 h).

Quadrant 2 — AI-produced, human-verified (estimated 16 hours/week):

- Monthly reconciliation using the firm's AI stack — specifically Claude Enterprise plus the Oracle Fusion retrieval connector, with the finance-team-maintained reconciliation prompt library. Verification: two-source cross-check against GL extract. (6 h).
- Standard-template monthly analysis. Verification: spec-based against the function's analysis template library. (5 h).
- FP&A-deck first draft. Verification: spec-based against the FP&A pack template; two-source on all cited numbers. (3 h).
- Review of junior-analyst AI-assisted work. Verification: spec-based against the junior-analyst checklist. (2 h).

Quadrant 3 — AI-produced, lightweight review (estimated 4 hours/week):

- Email drafting (business-partner-facing, routine); prep notes for recurring meetings; summarisation of standing reports. Verification: judgment-only. (4 h).

Quadrant 4 — Pilot / experiment (estimated 4 hours/week):

- Pilot: AI-produced business-partner ad-hoc analysis, with heavy human verification. Owner: role holder plus AI champion. Duration: two quarters. Criterion for promotion: verifier-defined quality at or above current human-only baseline on three consecutive cycles. (3 h)
- Pilot: AI-assisted close-cycle co-ordination across close partners. Owner: Close & Consolidations Lead. Duration: one quarter. Criterion: measurable cycle-time reduction on monthly close. (1 h)

Footer:

- *Verification discipline:* defined per-quadrant above; the specific checklists are maintained by the Commercial Finance AI champion and reviewed quarterly.
- *Escalation path:* local calibration → firm AI engineering function → AI Enablement Lead for Chapter 4 map revision.
- *Measurement commitments:* close cycle time (daily), FP&A-deck cycle time (monthly), verifier-defined quality on reconciliations (monthly), business-partner NPS (quarterly), hours in each quadrant (weekly self-report, sampled quarterly).
- *Acknowledgments:* Three Senior Financial Analyst role holders workshopped the first draft; function head, HR, and sponsoring CFO signed the final version.

The canvas fits on one page. It is signed; it is versioned; the AI Enablement Lead inherits it (Chapter 9). The matching canvas for the FP&A Manager role is co-produced in the same engagement; the Chapter 4 map's seven roles each receive a canvas, with the two anchor roles (Senior Financial Analyst, FP&A Manager) produced in-engagement and the remaining five queued for the Lead's first-year workplan.

## Summary

- The role-redesign canvas is a one-page-per-role artefact with four quadrants (human-owned; AI-produced + human-verified; AI-produced + lightweight review; pilot) plus a header and a footer.
- It is usable only if quadrant time estimates sum to ~100% of the workweek, specific AI tools and verification steps are named, the human-owned quadrant is non-trivial, and the pilot quadrant is explicit about its uncertainty.
- Role holders are in the room when the canvas is drafted; the canvas names them in acknowledgments. Function head, HR, and sponsoring executive sign the final version.
- Verification discipline lands in one of four shapes: two-source, spec-based, sampling, judgment-only. Most AI-produced content in 2026 uses the first three, not the fourth.
- The footer carries the escalation path (local calibration → engineering → Enablement Lead) and the measurement commitments that feed Chapter 6.
- The canvas is versioned. The pilot quadrant graduates specific pilots; the human-owned quadrant does not shrink to zero on a three-year horizon for 2026-era professional roles.
- HR consumes the canvas to produce the new job description, performance-review criteria, and recruiting postings; the canvas is the bridge between engagement artefact and ongoing HR operations.
