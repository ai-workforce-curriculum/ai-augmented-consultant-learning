# Exercise 03 — 30-Day Engagement Entry Plan

**Estimated effort:** 2 hours.

## Objective

Adapt the five-track 30-day entry plan from Chapter 5 to a specific engagement and walk it day-by-day. The deliverable is a two-to-three-page plan that names, for a real or representative engagement, the concrete work on each of the five tracks (client context intake, data-handling / DPA review, AI-tool approval, team ritual set-up, first deliverable chart), the day-by-day calendar for the first 30 days, and the five failure-mode watches with the mitigations you will install. The artifact should be legible to the engagement principal / partner on your firm side and to the engagement sponsor at the client — this is the kind of plan you pin to the engagement wiki on day one.

## Prerequisites

- Chapters 1, 3, 4, and 5 of this module.
- A specific engagement context: ideally your own; alternatively a representative hypothetical built from one of the three project outlines in [`projects/`](../../../projects/).
- Exercise 01 recommended so that the engagement's role-ladder and deferral contract are already explicit.
- Exercise 02 recommended so that the engagement's phase-by-phase AI-augmentation layer is already drafted.
- Access to the AI tools your firm has already approved (even if the approvals are not yet engagement-specific) and the DPAs of the vendors you will rely on — Anthropic, OpenAI, Google, Microsoft, Perplexity at minimum.

## Steps

1. **State the engagement.** One short paragraph: client, sector, question, deliverable shape, duration, team composition (names and levels or roles), sponsor's title. Note which of the three `projects/` shapes it resembles. State the first client-steering-committee date and the final-deliverable date.
2. **Fill in Track 1 — client context intake.** Name:
   - The public materials you will read (specific documents, not categories — "the FY26 annual report, the Q3 earnings call transcript, the CEO's July keynote, the latest two analyst notes").
   - The internal materials you have been given access to.
   - The stakeholder map you will produce by day 7 (roles and names; mark where you are guessing).
   - The three-to-five shadow interviews you will run in week two (whom, in what order, with what goal).
   - The target of day 10: the one-paragraph description of the client you will be able to deliver to a peer in ten minutes.
3. **Fill in Track 2 — data-handling policy and DPA review.** Name:
   - The data classes the engagement will touch (public / internal-low / internal-high / regulated).
   - The specific DPAs you will read (version-stamp them — "Anthropic enterprise DPA current version as of day 1", similar for OpenAI, Google Cloud, Microsoft Azure OpenAI, Perplexity enterprise).
   - The DPA clauses most likely to require redline for this client (training-on-data, retention windows, sub-processors, data residency, SOC 2 scope, incident-notification SLA).
   - The engagement AI-use policy exhibit's intended v0.1 scope — one or two pages pinned as Appendix A to the charter.
   - The approval chain: firm principal → firm counsel → (where required) client counsel; named reviewers; target date for v0.1 sign-off.
4. **Fill in Track 3 — AI-tool approval.** Name:
   - The specific AI tools the engagement will use, by category (general-purpose assistant, research-assistant stack, coding assistant if a prototype is in scope, transcription tool if interviews allow it).
   - The tier for each tool (personal / firm-SSO enterprise / client-tenanted).
   - The firm-side approval process and the engagement-level approval you will file.
   - The provisioning plan: who sets up what workspace, with what access, by what date.
   - The one-page tool runbook you will ship to the team by day 15.
5. **Fill in Track 4 — team ritual set-up.** Name:
   - The morning ritual time, duration, and AI-augmented specialisation (what the AI contributes at the start of the meeting).
   - The end-of-day sanity-check structure (the three-item format from Chapter 5, or a variation you justify).
   - The Friday partner update format and the AI-leverage one-liner you will include.
   - The per-phase AI co-pilot rituals (research triangulation, analysis verification, synthesis storyline alternatives, deliverable hostile-reviewer pass).
   - The provenance-tagging habit for every artifact.
6. **Fill in Track 5 — first deliverable chart.** Name:
   - The smallest, most testable first exhibit for this engagement (not the final deck; the day-15 proof-of-cadence artifact).
   - The data sources it rests on.
   - The AI-leverage points in its construction (which tool for which sub-step).
   - The verification steps that will prove each number traces to a raw source.
   - The sponsor pre-wire plan — who, when, what question you ask the sponsor to validate before the steering committee sees the exhibit.
7. **Lay out the day-by-day calendar.** A table with one row per day from day 1 to day 30 and columns for *primary activity* and *parallel work*. Use Chapter 5's example calendar as a scaffold; adapt dates and activities to the real engagement. Include at least one check-point per week where the team reconvenes against the plan.
8. **Capture the five failure-mode watches.** For each of the five failure modes named at the end of Chapter 5 — "handle AI-use posture later," "firm tool list is good enough," "do kickoff pre-read with Claude," "don't need rituals on a six-week engagement," "first exhibit can be the real one" — write one sentence on how you will detect the failure mode on this engagement and one sentence on the mitigation you have installed.
9. **Assemble the artifact.** Two-to-three pages. One paragraph on engagement state; five short sections for the five tracks; the day-by-day calendar as a table; the five failure-mode watches as a two-column list. Add a change-log entry (v0.1, today's date, your name).

## Starter guidance

- The plan is a contract with your team and your future self, not a firm-wide methodology. Keep it specific, engagement-specific, dated.
- Use the Chapter 5 calendar as a scaffold, not a template. Real engagements compress week one's work into days 1–3 or stretch it to days 1–10; adjust generously.
- For Track 2, do not over-engineer. The engagement AI-use policy exhibit is one to two pages. If your draft is three, you are describing the firm's AI policy rather than translating it for the engagement.
- For Track 3, confirm every approval in writing. A verbal "yes, we're fine with that" from a partner is not an approval; a dated, named-reviewer ticket in the firm's system is.
- For Track 4, remember the Rasiel ritual shape stays canonical. AI is a participant, not the chair. The morning meeting's agenda is the hypothesis, not "what did the model say overnight."
- For Track 5, pick the first exhibit's scope so that it fails fast if the engagement's working thesis is wrong. "The sector's AI-adoption curve for this client's peer set" is a candidate if the engagement is a diagnostic; "the client's own AI-system inventory summary" is a candidate for a governance-advisory sprint.
- For independent / fractional practice consultants, the "firm principal / partner" role collapses into you. Adjust Track 2's approval chain and Track 4's Friday partner update accordingly — but do *not* skip either. The discipline is the same; the roles are compressed.

## Acceptance criteria

The plan is complete when:

- The engagement is stated with client, sector, question, deliverable, duration, team, sponsor, kickoff and final-deliverable dates.
- All five tracks are filled in with the specific content the exercise requires — specific materials, DPAs, tools, rituals, first-exhibit scope.
- The day-by-day calendar covers days 1 through 30 with at least one activity per day.
- The five failure-mode watches each have a one-sentence detection and a one-sentence mitigation.
- The artifact fits in two-to-three pages (plus the calendar table) and is legible to both firm-side and client-side readers.
- The change-log entry is present with today's date.

## Stretch goals

- Walk the plan past the engagement principal / partner and capture any correction. In particular, ask: *where am I over-planning (and should drop) and where am I under-planning (and should expand)?*
- Walk the plan past the engagement sponsor at the client (or the client-side primary contact). Capture any adjustment to Tracks 1 and 2 (context intake and data-handling posture).
- Extend Track 4 with a **ritual-drift audit** you will run at days 15 and 30: a short self-check on whether the morning ritual is still hypothesis-led or has drifted to AI-summary-led. The drift audit is `mod-109`'s depth read; a first draft here is fine.
- Extend Track 5 with the **sponsor pre-wire script** you will use — the three questions you will ask the sponsor in the pre-wire so that the first steering committee is a ratification, not a surprise. This is `mod-102`'s and `mod-106`'s depth read; a first draft here is fine.
- Pair with a peer consultant and swap 30-day plans for a reciprocal review. Capture one correction you did not see on your own and one surprise about how the peer approached a track differently.
