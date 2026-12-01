# Exercise 03 — AI-Disclosure Script for One Engagement

**Estimated effort:** 2 hours.

## Objective

Author the **three-moment AI-disclosure script** for a named engagement — kickoff, mid-engagement material-change, and handover — in the engagement team's own voice, specific enough to arm the client's governance partner and bounded enough not to over-claim capability or under-claim consultant authorship. The script is the operational output of Chapter 4; by the end of the exercise, the engagement has the exact words it will use at each moment, aligned to its AI inventory, its DPA posture, and its sign-off ledger.

A disclosure that the engagement actually uses — not one that sits in a legal appendix — is the artifact. The script is reviewed by the engagement partner and shared with the client's AI-governance counterpart in advance, so the first disclosure is a conversation, not a surprise.

## Prerequisites

- Chapter 4 of this module; Chapter 5 for the ledger and `mod-108` Chapters 1 and 7 for the DPA and AI-inventory surface the script references.
- A specific engagement context: a real engagement, a recently finished engagement, or a representative one anchored on project-101 / project-102 / project-103.
- The engagement's AI inventory (`mod-108` Chapter 7) or a plausible draft of it — the script refers to the inventory for specifics on vendors, tiers, data classes, and workflows.
- The client's AI-use policy if it exists; the client's DPA with the vendors if the firm's agreement is not sufficient; any contractual language in the engagement MSA or SOW that references AI use.
- A named engagement sponsor and a named client-side AI-governance counterpart (or role placeholder if the counterpart does not yet exist — the gap is a finding).

## Steps

1. **Anchor the engagement and the counterparts.** In one paragraph, name the engagement, the firm-side engagement team (principal, consultant, analyst — by role and first name or placeholder), and the three client-side counterparts the disclosure touches: the engagement sponsor (who the consultant works with day to day), the AI-governance counterpart (who the disclosure is actually for), and one or two others (legal / compliance / procurement / SecOps) who will read it downstream.
2. **Enumerate the five disclosure specifics.** From Chapter 4: tools in the loop, data each tool sees, labour split by phase, verification discipline, where errors land first. For your engagement, fill in each specific with the actual values — this is the content of the kickoff slide / memo, before you draft the prose. Keep it in a table for clarity; the prose is derived from the table.
3. **Draft the kickoff disclosure.** Length target: a half-slide or a one-paragraph memo section, plus an appendix pointer. The prose must be in first-person engagement-team voice (not firm-wide marketing voice), must name specific vendors and tiers, must name specific data classes, must say what AI will *not* do on the engagement, and must name the AI-governance counterpart and the ledger-sharing cadence. Use the Chapter 4 example as a reference, not as a template to copy — the engagement's specifics are the point.
4. **Draft the mid-engagement disclosure template.** Length target: a short email or Slack message plus the single-paragraph change-note. The template has placeholders for the specific change (new tool, new data class, vendor-side incident), the reason, the risk, the mitigation, and the ledger row. Author two concrete instantiations of the template — one for a routine change (a vendor-side model-version update), one for a serious change (an unexpected data-class flow to a vendor that was not previously approved). The team practises both shapes.
5. **Draft the handover disclosure.** Length target: a short memo (half to one page) appended to the engagement bundle, signed by the engagement principal and the engagement consultant. The memo names the final AI inventory, points to the ledger, and offers a one-paragraph honest assessment of where AI helped on the engagement, where it did not, and what the in-house AI Enablement Lead inheriting the artifacts should know.
6. **Walk each disclosure against the six client questions.** From Chapter 4's "handling client questions" section: (i) does the vendor train on our data? (ii) who signed off on this chart? (iii) can you redo this without AI? (iv) is the number right? (v) what happens if the model is updated during the engagement? (vi) [engagement-specific] whichever question your specific client's governance partner is most likely to ask. For each disclosure, confirm you can answer each question without opening a new document. Where you cannot, revise the disclosure.
7. **Catch the over-claim and under-claim tells.** Apply Chapter 4's two six-item checklists to your drafts. Any "our AI identified …" or "AI-generated the sizing" (over-claim) or "no AI was used" or "all content human-authored" (under-claim) phrase gets rewritten. Log the catches — the pattern often repeats across engagements and catching it once trains the next one.
8. **Review with the engagement principal and (where possible) the client-side AI-governance counterpart.** For a real engagement, send the draft to both and capture their edits. For a representative engagement, walk the draft past a peer on another engagement and capture the one phrasing change they suggest. The point is to produce a disclosure that has been read by someone other than the author before the engagement runs it.
9. **Author the disclosure's maintenance note.** One short paragraph at the bottom of the script document: who owns the script, who updates it on material change, where the current version lives, who signs off on updates. The maintenance note is what makes the script survive the engagement.

## Starter guidance

- **The voice is the hardest part.** Firm-marketing voice creeps in because the engagement team has read firm-marketing copy. Rewrite from scratch in the consultant's own working voice; do not edit a marketing draft.
- **The "what AI will not do" sentence is load-bearing.** In many engagements the specific things AI will not do are what the client's governance partner needs to hear to approve the engagement. Worth drafting this sentence first.
- **If the client has an existing AI-use policy**, the disclosure should reference it by name and align to its terms. Do not re-author what the client has already said; comply with it and mark the compliance.
- **For project-102 (governance advisory sprint)**, the disclosure is especially specific because the client is governance-sophisticated and will test the disclosure. The script should be ready to survive a Chapter 4 question volley before the first steering committee.
- **The handover memo's honest-assessment paragraph is the most trust-building part.** A memo that names a caught error from the engagement — "during research we initially cited an IBISWorld figure that turned out to be the prior year; caught in pre-flight, corrected before reaching this report, ledger row 42" — signals that the engagement team ran a working discipline, which is what the in-house AI Enablement Lead wants to see.
- **Keep the appendix pointer specific.** "See Appendix A" is a pointer only if Appendix A contains the AI inventory, DPA summary, and ledger-sharing cadence. The appendix is the detailed layer; the main-body disclosure is the operational one.

## Acceptance criteria

The script is complete when:

- The engagement, firm-side team, and client-side counterparts (including the AI-governance counterpart) are anchored in one paragraph; any missing-counterpart gap is flagged.
- The five disclosure specifics are populated with the engagement's actual values before the prose is drafted.
- A kickoff disclosure (half-slide or one-paragraph memo section) is drafted in first-person engagement-team voice, with specific vendors, tiers, data classes, a "what AI will not do" sentence, the AI-governance counterpart named, and the ledger-sharing cadence named.
- A mid-engagement disclosure template is drafted with two concrete instantiations (routine change and serious change).
- A handover disclosure memo (half to one page) is drafted with the final inventory, ledger pointer, and a one-paragraph honest assessment.
- Each disclosure has been walked against the six client questions and revised where any question could not be answered from the disclosure alone.
- The Chapter 4 over-claim and under-claim tells have been applied and any instances rewritten.
- Someone other than the author (engagement principal, client-side counterpart, or a peer) has read and commented on the draft.
- A maintenance note names owner, update trigger, current-version location, and update sign-off.

## Stretch goals

- Author a **sponsor-facing versus governance-facing** split of the kickoff disclosure. The sponsor hears the operational framing; the governance partner hears the more detailed version with DPA clauses and ledger references. Both come from the same inventory; the voices differ.
- Produce a 90-second **spoken version** of the kickoff disclosure for the moment the engagement partner opens the first steering committee. Spoken versions reveal AI-slop and over-claim tells that the written version hides.
- For project-101 (strategy diagnostic): the client sponsor is often a CFO or Chief Strategy Officer, and the governance surface is thin. Specialise the disclosure for the sponsor's language — ROI and risk, not controls and articles — while keeping the governance-partner appendix detailed.
- For project-102 (governance advisory sprint): the client is governance-sophisticated. Add a **regulatory-crosswalk** section to the disclosure that maps the engagement's AI use against EU AI Act Articles 50 and 14 and NIST AI RMF Govern function sub-categories, so the governance partner can plug the disclosure directly into their existing control library.
- For project-103 (transformation roadmap): the handover disclosure is particularly load-bearing because the in-house AI Enablement Lead is the primary consumer. Extend the handover memo to a 2-page version with a running-AI-posture section the Lead can use as a baseline from day one.
- Capture the disclosure's **failure mode**: what would have to be true for this disclosure to be dishonest in six months? A new vendor is quietly added; a data class flows to a vendor without being logged; the ledger stops being maintained. Write a one-paragraph "how we would notice" note for each.
