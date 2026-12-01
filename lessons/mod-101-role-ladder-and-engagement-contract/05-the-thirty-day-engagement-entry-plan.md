# Chapter 5 — The 30-Day Engagement Entry Plan

> *Day 1 to day 30. The engagement is scoped, the DPA is read, the tools are approved, the team ritual is live, and the first client exhibit is drafted. Miss any of those five and the engagement starts bleeding at week six.*

## Motivation

Chapters 1 to 4 drew the frame. This chapter is the entry walk — what you actually do on days one, two, three, through thirty of a new engagement so the frame holds.

The 30-day entry plan exists because the first month is where mistakes compound invisibly. A charter that leaves AI-use ambiguity in week one becomes a disclosure dispute with the client in week six. A DPA not read in week one becomes a redline back-and-forth that holds up partner review in week eight. A tool approval the firm never actually issued becomes a shadow-IT discovery in week ten. A ritual cadence that was never codified becomes a team of four pulling in four directions by month two. A first exhibit that was not pre-wired becomes a steering committee that rejects the whole engagement thesis in week five.

Every consulting firm has some version of a 30-day entry playbook for a new engagement. What this track adds is the AI-augmented specifics: AI tool approval under the client's data-handling posture, the AI-use policy exhibit as a scoping artifact, the engagement AI co-pilot ritual in the morning cadence, and the first client-facing deliverable produced with co-pilot leverage and verified end-to-end.

This chapter outlines a five-track entry plan. Exercise 03 asks you to adapt it to a real engagement.

## Core concepts: the five tracks of entry work

The five tracks run in parallel from day one. Each track has a day-by-day shape that overlaps the others; treating them sequentially is the single most common failure mode of a new-engagement entry.

### Track 1 — Client context intake

**Target: by day 10, you can explain the client's business, AI posture, decision-right structure, and prior-work landscape to a peer in ten minutes.**

Days 1–3:

- Read the public materials. 10-K / annual report, latest investor presentations, the CEO's last three analyst-call transcripts, the sector's state-of-AI reading, and any analyst coverage of the client. Use NotebookLM over the corpus for fast lookup; verify the summaries by opening the primary texts.
- Read the internal materials the client has already shared — any prior consulting deliverables, the engagement RFP or sponsor brief, org charts, prior AI policy or governance documents, prior AI pilots write-ups.
- Draft the stakeholder map. Sponsor; steering committee; decision-makers; influencers; blockers; adjacent executives whose cooperation matters. One line per person on role, decision-right, prior relationship to the firm, and (if known) their AI posture.

Days 4–7:

- Run the kickoff meeting. The deliverable of kickoff is not a charter signed in triplicate — it is a shared understanding of the question, the sponsor, the cadence, the AI-use posture, and the deliverable shape.
- Capture the raw kickoff notes with a transcription tool your firm has already approved for this class of meeting (see Track 3 — AI-tool approval — below). If no tool is approved, take notes by hand and mark the gap.
- Walk the team through a morning-briefing deck of what you learned. Where your understanding is weak or guessed, say so. Set up follow-ups for each gap.

Days 8–10:

- Do the first three to five "shadow" interviews with mid-level client contacts (manager, director) who will be in the engagement day-to-day. These are *not* the executive interviews that produce findings; these are context interviews. The goal is to not be surprised in week four by a political dynamic or a workflow pattern you could have known about in week one.
- Draft the SCQA for the engagement question in one page. The first draft is yours; AI co-pilots can propose three alternative framings, you pick the honest one. Walk it to the sponsor for a sanity check at the end of day 10.

**Jagged-frontier tell to watch:** NotebookLM summaries of public filings read fluently and are usually directionally right, but miss load-bearing nuance (a buried footnote on a restructuring, a specific accounting policy change, the actual words the CEO used about AI in the last call). Verify everything you plan to quote.

### Track 2 — Data-handling policy and DPA review

**Target: by day 10, the engagement's AI-use data-handling posture is explicit, documented, approved by firm counsel and (where required) client counsel, and legible to the team.**

Days 1–2:

- Identify the data the engagement will touch. Public (fine). Client-internal low-sensitivity (fine with tool approval). Client-internal high-sensitivity (requires explicit posture). Regulated — PII, PHI, PCI, sector-regulated (financial, healthcare, defence, public-sector) — requires explicit legal sign-off.
- Pull the client's existing data-handling / AI-use policy if one exists. Read it. If the client is heavily regulated or has a mature CISO function, there is almost always a policy document; your engagement's posture cannot contradict it.

Days 3–5:

- Pull the DPAs of the AI tools you plan to use. Minimum stack to read: Anthropic enterprise DPA, OpenAI enterprise privacy, Google Cloud DPA (for Gemini / Vertex / NotebookLM), Microsoft Azure OpenAI terms, Perplexity enterprise. Read the clauses that matter — training-on-data posture, retention windows, sub-processors list, data residency, SOC 2 scope, incident-notification SLAs. Note the ones with a redline flag for this client.
- Draft the engagement AI-use policy exhibit — a one-to-two-page artifact the engagement charter attaches as Appendix A. It names:
  - Which AI tools the engagement will use.
  - Which data classes may be processed in which tool.
  - Which tool is approved for which meeting type (transcription vs. ideation vs. drafting vs. live facilitation).
  - The retention / opt-out posture of each tool relative to this client's policy.
  - Any gaps that need firm counsel or client counsel review before engagement start.
- Flag to the engagement principal any clause that requires a redline with the vendor. The redline process is firm legal's; your job is to raise the flag, not to run the negotiation.

Days 6–10:

- Walk the engagement AI-use policy exhibit through: (a) firm-side engagement principal / partner, (b) firm counsel, (c) where required by sector or client policy, client counsel. Do not start AI-leveraged work on client data until the exhibit is approved.
- Capture the version as `v0.1 YYYY-MM-DD @you, kickoff`. The change log is live from day one. `mod-108` details the full policy-exhibit discipline.

**Jagged-frontier tell to watch:** A DPA that reads "fine" because the model summarised it as "fine" is almost always worth a second read. Training-on-data posture, retention windows, and sub-processor lists are three places where "fine" varies materially between editions of the same vendor's DPA. If the engagement rests on a specific clause, open the source.

### Track 3 — AI-tool approval

**Target: by day 15, the engagement's AI-tool stack is formally approved by the firm (and where required, by the client), provisioned with appropriate authentication, and the team knows which tool to use for which task.**

Days 1–3:

- Inventory the AI tools the engagement will realistically rely on. Minimum typical list: one general-purpose assistant (Claude / ChatGPT / Gemini); one AI research assistant stack (Perplexity Deep Research, Gemini Deep Research, Claude Research, NotebookLM); one AI coding assistant if the engagement includes a prototype (Cursor / Claude Code / Copilot); one transcription tool for interviews (where consent and policy allow).
- Map each tool to a tier — personal account, firm-SSO enterprise account, client-tenanted enterprise account — and identify the correct tier for each class of engagement work.

Days 4–10:

- File the approval requests through the firm's established process. The approval exists at the firm level and often at the engagement level; do not assume blanket approval. Each approval ticket should name: the tool, the tier, the data classes in scope, the end date of approval (usually the engagement's end date), the approver on record.
- Provision the team. Every team member has a documented approved-tool list; no shadow IT; no personal accounts for engagement data. If a tool a team member is used to is not on the list, it is not on the engagement.
- Set up the engagement workspace in each approved tool: a project / workspace / folder with the engagement's name, access limited to the team, data-retention aligned to engagement-end-date deletion where the tool supports it.

Days 11–15:

- Do a dry-run end-to-end: use the approved stack to draft a representative artifact (one slide, one memo paragraph, one research summary) in the engagement context. Confirm it works. Confirm the handoff pattern — where drafts live, how review happens, how the provenance is tagged.
- Document the one-page "tool runbook" for the team: for task X, use tool Y at tier Z, following procedure W. This is the AI-augmented analogue to the classical engagement runbook; `mod-108` and `mod-106` expand it.

**Jagged-frontier tell to watch:** A "tool is approved" assumption that nobody double-checked. Firm AI-tool approvals are revised often; a tier that was approved for last engagement's data posture is not automatically approved for this engagement's posture. Confirm in writing.

### Track 4 — Team ritual setup

**Target: by day 10, the engagement team has an explicit ritual cadence that integrates AI co-pilots as participants, not as replacements for judgement.**

Days 1–3:

- Set the morning ritual. Rasiel-style morning hypothesis review, 30 minutes, every weekday. The AI-augmented specialisation: the team arrives with a short overnight summary of (a) findings from the last day, (b) research-queue results from the AI research assistants (`mod-103`), (c) any counter-hypothesis the team or the AI surfaced. The meeting debates and decides; the AI output is an input, not a conclusion.
- Set the end-of-day sanity check. 15 minutes. Each team member names one thing they are more confident of today, one thing they are less confident of, and one AI-produced artifact they would not want in the next client version without more verification. The last item is the jagged-frontier surfacing ritual.
- Set the Friday partner update. Rasiel-canonical pre-wire of the principal / partner. The AI-augmented addition: a one-line statement of what AI leverage changed about this week's delivery — "we got through two more interviews because transcription + NotebookLM saved 10 hours" or "the sizing model was AI-drafted and we re-verified; confidence is stable."

Days 4–10:

- Set the AI co-pilot ritual inside each phase. For research: triangulation runs between Perplexity, Gemini, Claude Research every morning on the open research questions; a 30-minute read-through at midday before anything enters the engagement's research log. For analysis: AI-generated model drafts reviewed with a human reviewer before any number enters a deck. For synthesis: three AI-drafted storyline alternatives per Monday, the team picks one by Tuesday noon. (`mod-102`, `mod-103`, `mod-105`, `mod-106` detail the per-phase rituals.)
- Set the provenance-tagging ritual. Every artifact — slide, exhibit, number, paragraph, citation — carries a note of (a) AI contribution, (b) human verifier, (c) source. The ritual is a 10-minute per-artifact habit; it prevents the client-facing disclosure dispute in week six.

**Jagged-frontier tell to watch:** A team that has adopted AI co-pilots so deeply the morning ritual becomes "what did Claude say?" instead of "what is our hypothesis?" The ritual's purpose is the hypothesis; the AI is a participant, not the chair. Rasiel's canonical shape stays.

### Track 5 — First deliverable chart

**Target: by day 15, the first client-facing exhibit (chart, slide, memo page) is drafted, verified, and ready for sponsor pre-wire.**

Days 1–7:

- Identify the first client-facing exhibit. It is the smallest, most testable artifact that proves (or disproves) a load-bearing part of the engagement thesis. For a strategy diagnostic, it is often the "shape of the current state" exhibit — the market size, the workflow baseline, the AI-adoption curve for the client's sector — that everything downstream rests on. For a governance-advisory sprint, it is often the AI-system inventory summary. For a transformation roadmap, it is often the workforce-impact shape.
- Scope the exhibit. Data sources named. Primary-source verification points named. AI-leverage points named. Reviewer named. Target version-date named.

Days 8–15:

- Build the exhibit. The build is the first real test of the engagement's AI co-pilot ritual — does the team's dry-run runbook actually produce an exhibit, at quality, inside budget?
- Verify end-to-end. Every number traces to a raw source via a reproducible analytical path. (`mod-105`.) Every claim carries a primary-source citation that was actually opened and read. (`mod-103`.) The language and structure answer to Minto's governing-thought test. (`mod-106`.)
- Pre-wire the exhibit with the sponsor. The point of the pre-wire is not to get approval; it is to surface, in private, any load-bearing disagreement before the steering committee sees the exhibit. The sponsor's surprise in a pre-wire is a feature; their surprise in the steering is a failure.
- Capture lessons from the first exhibit into the engagement runbook. What AI leverage actually helped, what AI leverage was a mirage, what verification was cheap vs. expensive — all feed the next four weeks.

**Jagged-frontier tell to watch:** A first exhibit that "looks great" because AI drafted it polished and nobody verified the numbers end-to-end. The polished exhibit is Dell'Acqua's inside-the-frontier output; the verification is what pulls it onto the right side when a number is off. `mod-109` is the full depth read; the first-exhibit discipline here is the live rehearsal.

## A representative 30-day calendar

A possible calendar for a six-week strategy diagnostic (shape of `project-101`) at a Fortune-500 client. Adjust generously to your engagement.

| Day | Primary activity | Parallel work |
|---|---|---|
| 1 | Kickoff with sponsor; shared-doc setup | Begin reading public materials |
| 2 | Public-materials read; stakeholder map v0.1 | AI-tool approval requests filed |
| 3 | Internal-materials read; prior-work landscape | Data-classes map drafted; DPA read begins |
| 4 | First three context interviews | Engagement AI-use policy exhibit v0.1 drafted |
| 5 | Context interviews continued | Morning ritual trial-run with team |
| 6 | SCQA for engagement question v0.1 | Tool-approval check-in |
| 7 | SCQA refined; stakeholder map v0.2 | DPA review completed; redlines flagged |
| 8 | First partner check-in on framing | AI-use policy exhibit through firm counsel |
| 9 | First steering-committee prep | Tool provisioning complete |
| 10 | Steering committee #1 (kickoff ratification) | End-of-day sanity-check cadence live |
| 11 | First-exhibit scoping | Research co-pilot morning triangulation live |
| 12 | First-exhibit build begins | First Friday partner update |
| 13 | First-exhibit build | |
| 14 | First-exhibit verification | AI-use policy exhibit through client counsel (if required) |
| 15 | First-exhibit pre-wire with sponsor | Tool-runbook v1.0 shipped to team |
| 16–20 | Core research & analysis phase | Each day: morning hypothesis review, end-of-day sanity check |
| 21–25 | Continued analysis; preliminary synthesis | Interview synthesis matrix starts |
| 26–28 | Synthesis against findings | Draft storyline alternatives |
| 29 | First full draft deck | Hostile-reviewer AI pre-flight pass |
| 30 | Partner review of draft deck | Week-four wash-up with team |

By day 30, the engagement is fully instantiated: question is scoped, posture is explicit, team runs an AI-augmented ritual, one exhibit has been through pre-wire with the sponsor, and a first-draft deck has been through internal partner review. The remaining weeks are execution and the handover artifacts of `mod-111`.

## Where it typically goes wrong

Five failure modes to watch for in the first 30 days:

- **"We'll handle AI-use posture later."** It gets handled in week six as a dispute; handle it in week one as scoping.
- **"The firm tool list is good enough."** The firm list is a starting point; the engagement-level data classes may push you to a different tier or a different tool. Verify.
- **"We can do the kickoff pre-read with Claude."** Fine. Verify the summary against the primary sources before anyone quotes from it.
- **"We don't need rituals on a six-week engagement."** By week four, you do; by week five, it's too late to install them.
- **"First exhibit can be the real one in week three."** It cannot. The first exhibit's purpose is to debug the engagement's operating cadence under AI leverage before the stakes are high. Treat day-15 as rehearsal.

Each of these failure modes is cheap to prevent on day one and expensive to resolve from week six. The 30-day plan is, functionally, the prevention step.

## Summary

- The 30-day engagement entry plan runs five parallel tracks: client-context intake, data-handling posture, AI-tool approval, team ritual setup, and first-deliverable chart.
- By day 10 you can explain the client's business, decision rights, and AI posture. The engagement's AI-use data-handling posture is approved.
- By day 15 the tool stack is approved and provisioned, the team runbook is live, and the first client-facing exhibit is drafted and pre-wired with the sponsor.
- By day 30 the engagement is executing on a documented AI-augmented ritual cadence, the first full draft deck has been through partner review internally, and the remaining weeks are execution plus `mod-111`-shape handover.
- Dell'Acqua's jagged-frontier evidence is most visible in week one (tool-approval mirages) and week three (first-exhibit over-polish). Watch both.
- Exercise 03 asks you to adapt this plan to a representative engagement; `project-101` walks the full lifecycle.
