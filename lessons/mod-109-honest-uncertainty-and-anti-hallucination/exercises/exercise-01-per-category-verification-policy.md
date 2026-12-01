# Exercise 01 — Per-Category Verification Policy

**Estimated effort:** 2 hours.

## Objective

Author the **engagement-team verification policy** for a specific engagement — the one-page working document that names, for every claim category, the required source type, the required reviewer, the required evidence of verification, and the escalation path if verification fails. The policy is the operational contract that Chapters 1–2 and Chapter 5 reference when the engagement is running under time pressure. A verification matrix that lives in Chapter 2 is reading; a verification policy for *your* engagement is the artifact the team actually works from.

The point of authoring the policy — rather than adopting Chapter 2's matrix verbatim — is that each engagement has a different mix of categories, a different sign-off culture, a different partner tolerance, and a different downstream consumer. The matrix is the template; the policy is the specialised version that the engagement team will honour at 10 pm on a Wednesday.

## Prerequisites

- Chapters 1 and 2 of this module; Chapter 5 for the sign-off chain surface the policy connects to.
- A specific engagement context: either (a) a real engagement you are on or starting, (b) a recently finished engagement with enough recall to be specific, or (c) one of the three project outlines in [`projects/`](../../../projects/) — project-101 (strategy diagnostic), project-102 (governance advisory sprint), or project-103 (transformation roadmap).
- Your firm's existing verification or quality policy, if one exists — the engagement policy you author should compose with, not contradict, the firm-level one.
- Access to your engagement's AI inventory (`mod-108` Chapter 7); the policy references which tools produce which kinds of claims.

## Steps

1. **Anchor the engagement.** In one paragraph, state the engagement (real or representative), the deliverable types in scope (steering-committee deck, exec memo, board page, workshop pre-read, policy exhibit, etc.), the engagement's team (by role and name or placeholder), and the three to five downstream consumers of the deliverables (sponsor, board, regulator, internal audit, in-house AI Enablement Lead). The verification bar rises with the most stringent consumer; the policy has to meet their bar.
2. **List the claim categories the engagement will actually produce.** Start from Chapter 2's seven categories; add engagement-specific ones if they apply (for a PE diligence: target-company management claims; for a governance advisory: regulator-enforcement-action citations; for an industry study: survey-sample-derived claims). Drop any category the engagement will not produce (a pure facilitation engagement may not produce future projections).
3. **Specify required source type per category.** For each category, state the specific primary-source definition the engagement will honour, with examples drawn from your engagement's actual research surface. "Primary source for recent-numbers claims on this engagement means the regulator filing, the audited annual report, or the IBISWorld / Euromonitor / Statista report with its report ID resolvable to the publication" is specific enough; "a reputable primary source" is not.
4. **Specify required reviewer per category.** For each category, name the roles (not necessarily the individuals yet) that must verify. Apply Chapter 2's meta-rules: second reviewer is a different human; top-three categories (recent numbers, direct quotes, regulatory and legal text) go to partner sign-off before external exposure. If your engagement has a role Chapter 2 did not anticipate (a client-side SME embedded in the team; a cross-engagement second-reader loaned by the firm's methods-and-tools group), include them.
5. **Specify required evidence of verification per category.** For each category, state what gets recorded in the ledger (Chapter 5) — linked primary source, screenshot or PDF excerpt, timestamp, article number, methodology summary, delta note if multiple sources disagree. The evidence field is what makes the policy auditable later; vagueness here collapses the policy's utility.
6. **Name the T0 / T1 / T2 / T3 tiering decision upfront.** Which categories default to T0 (fail-closed) on this engagement? Which to T1 (standard)? Which to T2 (light)? Which to T3 (labelled-speculative)? Depending on the engagement, a category Chapter 2 flagged T0 may be T1 here (because the client's downstream consumer cannot catch the error) or T1 may be T0 (because the consumer absolutely can). Justify in one line per category.
7. **Name the escalation path on failed verification.** When a primary source cannot be found, or two sources materially disagree, or a verification fails on the deadline day — what happens? The policy should name the sequence: analyst flags; consultant decides within N hours; if escalation is required, principal is looped in; if the claim cannot be verified by the deliverable freeze, the claim is cut and the storyline re-worked. Vagueness here produces "we'll figure it out" culture, which lets claims slip past the ledger.
8. **Compose the one-page policy artifact.** The policy is a table (claim category × required source / reviewer / evidence / tier / escalation) plus a half-page of engagement-specific notes (the three to five rules that fall outside the table — client-side NDAs that forbid naming a quoted interviewee, specific DPAs that forbid routing certain data to certain vendors, and so on). The one-page constraint matters — the team reads the policy on a running engagement; if it does not fit one page, nobody reads it.
9. **Walk the policy against three real claims.** Pick three claims from the engagement's existing or expected deliverable (or from one of the project outlines' representative claims) that fall into three different categories. For each, trace the policy: source, reviewer, evidence, tier, escalation path. Does the policy run? Does it produce a working ledger row? If the walk hits a gap in the policy, revise the policy.

## Starter guidance

- If you are using one of the project outlines (project-101 / project-102 / project-103), scan the project README first and pull two or three representative deliverables to anchor the policy against. The policy you author is the deliverable rubric for the project.
- Resist copying the Chapter 2 matrix verbatim. The exercise is in the *specialisation* — what does "primary source" mean for a diligence engagement where the target is a private company? what does "direct quote" mean on an engagement where every interview is on background?
- For escalation, name real names or placeholder roles (`[engagement partner]`, `[client-side AI-governance counterpart]`), not vague ones. A policy with named owners runs; a policy with "someone" does not.
- If the engagement has a client-side verification policy (some regulated clients do), the engagement policy should compose with it. Where the client policy is stricter, the client wins; where the engagement policy is stricter, the engagement wins. Call out any conflict and route to legal.
- The partner-signoff rules can carry exceptions — for instance, a specific category may be delegated to the engagement principal rather than to the partner. Call the exceptions out explicitly rather than leaving them to interpretation.
- Draft in markdown; the artifact will likely live in the engagement workspace or wiki and travel with the AI inventory.

## Acceptance criteria

The policy is complete when:

- The engagement is anchored in one paragraph with deliverable types, team roles, and downstream consumers named.
- Every claim category the engagement will actually produce appears in the policy table with required source type, required reviewer, required evidence of verification, tier, and escalation.
- "Primary source" has a category-specific operational definition the team can act on without further clarification.
- Partner sign-off rules are stated explicitly for top-three categories and any engagement-specific additions.
- The escalation path on failed verification is named step by step, with roles named.
- The policy fits on one page (table plus notes) and is readable without prior training.
- Three real-or-representative claims have been walked through the policy; each produces a working ledger row and any policy gap found in the walk has been patched.
- The policy composes with any firm-level quality policy and any client-side verification policy, with conflicts explicitly flagged.

## Stretch goals

- Walk the policy past an actual engagement team member — an analyst, the engagement principal, the firm's methods-and-tools partner, or your client's AI-governance counterpart — and capture the one correction you did not see on your own.
- Add a **retrospective-trigger** to the policy: a lightweight after-action that runs when a claim is flagged post-handover (by a client reader, by firm QA, by the in-house AI Enablement Lead). The trigger specifies who re-opens the ledger row, what is recorded, and what gets changed in the next engagement's policy. This is `mod-111`'s handover-artifact surface.
- For an engagement anchored on project-102 (governance advisory sprint), extend the policy to cover claims that quote or paraphrase regulatory text and enforcement actions specifically. The regulatory-text category at engagement scope collides with legal-opinion authority; your policy should route around that cleanly.
- For an engagement with a cross-engagement second-reader available (methods-and-tools firm partner, or a reverse-exchange with a peer engagement), add their role to the policy with explicit scoping — which categories they second-read on, how they are briefed, how their findings are logged.
- Author a 10-minute on-boarding version of the policy for a mid-engagement analyst reinforcement. If the policy cannot be on-boarded in ten minutes, it will not run under pressure.
