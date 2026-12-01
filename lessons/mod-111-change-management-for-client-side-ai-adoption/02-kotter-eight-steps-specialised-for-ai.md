# Chapter 2 — Kotter's 8 Steps Specialised for AI Adoption

> *Kotter's canon is the shared vocabulary of change management across every industry and every firm. Specialising it for AI adoption is not a rewrite — it is a per-step reading that makes the eight steps concrete for the specific flavour of change the client is running.*

## Motivation

John Kotter's eight-step framework for leading change is assumed reading for anyone operating at the consultant level on a change-management engagement. Kotter published the original article in *Harvard Business Review* in 1995, expanded it into *Leading Change* in 1996, and refreshed it in *Accelerate!* (2014) and the follow-on work with Dan Cohen. The eight steps have become a shared vocabulary; a change-management deliverable in 2026 will be read against them whether or not the consultant names them explicitly.

For AI adoption specifically, the eight steps do not need to be replaced — they need to be *specialised*. Each step has an AI-adoption-specific operational meaning, a set of pitfalls that recur in AI programs that do not recur in ERP or cost-takeout programs, and a published state-of-AI framing (Bain, BCG, McKinsey, Deloitte) that calibrates the baseline. This chapter walks the eight steps in order and does the specialisation. The chapters that follow (4–9) pick up the artefacts that fall out of specific steps.

## Core concepts

### A quick re-read of Kotter's eight steps

Before specialising, a compact re-statement. The consultant should be able to name the eight in the room without a deck.

1. **Create a sense of urgency.** Build the case for change at a level the organisation feels.
2. **Build a guiding coalition.** Assemble a small, cross-functional team with enough authority to lead.
3. **Form a strategic vision.** Articulate the destination in a form people can see.
4. **Enlist a volunteer army.** Get a critical mass across the organisation bought in.
5. **Enable action by removing barriers.** Clear the organisational and process obstacles.
6. **Generate short-term wins.** Produce visible evidence of progress on a six-to-eighteen-month horizon.
7. **Sustain acceleration.** Compound the wins into deeper change.
8. **Institute change.** Anchor the new ways of working in culture and systems so they persist after the program ends.

Kotter's 2014 refresh (*Accelerate!*) adds the idea of running the eight steps as a continuous, parallel "dual operating system" alongside the firm's hierarchy — which, for an AI-adoption program whose tech substrate is in motion (Chapter 7), is the more useful framing than the one-time linear walk. The AI-adoption specialisation below assumes the continuous-parallel reading.

### Step 1 — Create a sense of urgency, specialised

In classical change management, urgency is manufactured by naming a burning platform — a competitor move, a regulatory deadline, a cost crisis. In AI-adoption programs, the burning platform is usually *external*: peer firms are moving, the trade press is publishing adoption stories, the client's board is asking what the firm is doing. The urgency is real, but the risk is that it becomes *vendor-driven* rather than *firm-driven*. The consultant's job is to translate the external pressure into firm-specific stakes.

- **The firm-specific question is: where does the client's existing cost / quality / cycle-time position erode if they do not adopt?** The urgency framing should land in one of the three — a cost erosion the client cannot absorb, a quality bar peers are moving, or a cycle-time standard customers now expect. Chapter 4's workforce-impact map produces the numbers that anchor this.
- **The state-of-AI framing calibrates the external pressure.** The Bain AI research, the BCG *AI at Work* series, the McKinsey *State of AI* survey, and the Deloitte *State of Generative AI in the Enterprise* quarterly survey all publish comparable adoption-posture data. The consultant does not quote them wholesale; they pick the one or two numbers that calibrate *this* client's position against peers.
- **The pitfall is manufactured urgency.** An urgency message that over-claims will produce short-term motion that evaporates in the first disappointing quarter. The consultant's honesty discipline from `mod-109` applies: name the uncertainty bands, and let the urgency be real rather than hyped.

### Step 2 — Build a guiding coalition, specialised

A guiding coalition for AI adoption has a specific composition the consultant should push for. The Chapter 8 counterpart map is the engagement-side mirror of this coalition.

- **The sponsor.** Usually a C-suite leader — CFO, COO, CAIO, sometimes CEO for a cross-firm program. Owns the resource commitment.
- **The AI function.** CAIO (if one exists), or the head-of-AI function. Carries the technology dependency and the vendor relationships.
- **The workforce function.** CHRO plus the head of L&D. Owns the upskilling, redeployment, and communication to affected teams. Chapter 5 and Chapter 6 are the artefacts they consume.
- **The risk/legal function.** Chief Legal, Chief Compliance, sometimes Chief Risk. Owns the policy exhibit (`mod-108`), the regulatory posture, and the incident-response path.
- **The IT / data function.** CIO, CDO. Owns the pipes, the data substrate, and the tooling budget.
- **Business-unit leadership.** One or two BU presidents or heads. Owns the operational reality the program will land in. The coalition fails without them; the pattern of AI programs stalling in the BU is explicitly called out in the McKinsey, BCG, and Bain survey literature.

The pitfall for an AI-adoption coalition is a coalition that is strong on technology and weak on workforce. A CAIO-plus-CIO-plus-CDO coalition without a CHRO is going to produce a tooling rollout; a coalition without a BU leader is going to produce a central mandate the BUs quietly ignore.

### Step 3 — Form a strategic vision, specialised

Kotter's vision step asks for a picture of the destination that people can see. For AI adoption, the picture has a specific five-element shape — this shape is the explicit output of the engagement.

- **The workforce posture.** Where is the client on the spectrum from cautious (AI as assistant, human in the loop everywhere, no headcount delta assumed) to aggressive (AI as the primary producer, human as reviewer, significant headcount delta assumed)? Chapter 4's workforce-impact map locates this.
- **The role redesign principle.** What does a "redesigned" role look like in this organisation — augmented, de-skilled, up-skilled, displaced, newly-created? Chapter 5's canvas names this per role.
- **The upskilling commitment.** What does the firm promise its workforce in exchange for the change? Chapter 6 names this.
- **The risk posture.** Where on the spectrum from conservative to aggressive is the firm's appetite for AI-specific risks (hallucination into decisions, data-leak to vendor, over-reliance on single-vendor model families)? Chapter 6 names this.
- **The success-metric commitment.** What will the firm measure and report, and when? Chapter 6's measurement cadence names this.

The vision statement is a one-page artefact — often referred to inside the engagement as the "posture memo" — that the sponsor signs. It is the boundary artefact between framing (this engagement) and execution (the next three years under the AI Enablement Lead). Chapter 9's handoff treats it as the primary reference the in-house lead inherits.

### Step 4 — Enlist a volunteer army, specialised

Kotter's fourth step asks for a critical mass of the workforce engaged. In AI-adoption programs, the specialisation is on *where* to find the volunteers and what to ask of them.

- **The power-user volunteers.** A small cohort inside the workforce has already been experimenting with AI tools on their own time or quietly during work hours. Identifying them, converting them into an internal community of practice, and routing them into Chapter 6's upskilling design multiplies the program's velocity.
- **The sceptic cohort.** A segment of the workforce — often the most experienced, often the highest-performing — will be sceptical of AI adoption on well-grounded empirical reasons (the Dell'Acqua *et al.* jagged frontier evidence from Chapter 3 includes failure modes that the sceptics have correctly noticed in their own work). The consultant's job is not to convert them; it is to *listen* to them and route their specific concerns into the role-redesign canvas (Chapter 5) and the risk-appetite statement (Chapter 6). A redesign that incorporates well-grounded sceptic critique is more robust than one that doesn't.
- **The pitfall is a volunteer army of advocates only.** An adoption program whose coalition and volunteer army are both AI-enthusiastic will miss the failure modes the sceptics would have surfaced. Explicitly commissioning a sceptic review is a known-good practice; the consultant should name it.

### Step 5 — Enable action by removing barriers, specialised

Kotter's fifth step is about clearing organisational, process, and systems obstacles. For AI adoption, the barriers cluster in four places.

- **Policy barriers.** The firm's existing DPA, data-handling policy, and employee-conduct policy may forbid the use of the AI tools the program depends on. The `mod-108` policy exhibit is the artefact that unblocks this.
- **Procurement barriers.** The firm's procurement function may not have the SKUs, vendor-selection criteria, or budget line items to onboard enterprise AI tools at pace. Chapter 8's CFO/procurement counterpart conversation addresses this.
- **IT / security barriers.** The firm's SecOps function may require SOC 2 Type II, SIG, or vendor-security-assessment steps before tool rollout. These are correct controls; the consultant's job is to compress the timeline by sequencing them in parallel with other work, not to argue them away.
- **Skills barriers.** The workforce may not have the baseline prompt-craft, verification-discipline, or tool-fluency the program assumes. Chapter 6's upskilling plan addresses this.

The consultant produces a barriers inventory as a first-week deliverable. Each barrier gets a named owner on the client side, a target removal date, and a severity band. The barriers inventory is a running artefact, not a point-in-time one; the Chapter 9 handoff includes the state-as-of-end-of-engagement.

### Step 6 — Generate short-term wins, specialised

Kotter asks for visible wins on a six-to-eighteen-month horizon. For AI adoption, two kinds of wins are structurally more credible than the third.

- **Verifiable productivity wins on specific tasks.** The Dell'Acqua *et al.* literature (Chapter 3) tells the consultant *where* the wins are likely to be real — inside the AI's current capability frontier, on tasks that look like the field-experiment task set. The upskilling plan (Chapter 6) and the measurement cadence (Chapter 6) are built to make these wins observable.
- **Cycle-time wins on specific deliverables.** A deliverable that previously took ten business days to produce now takes four; the client's downstream decision moves forward six days. These wins are visible to stakeholders outside the program.
- **Headcount-reduction wins that the client claims.** These are structurally less credible as a Kotter short-term win because (a) they are difficult to attribute cleanly to the AI program vs. the ambient labour-market dynamics, (b) they introduce the ethical surface Chapter 1 named, and (c) they damage the volunteer army the program needs (Step 4). The consultant does not refuse to document a headcount delta if the client asks; the consultant does refuse to call it a "quick win."

The pitfall is celebrating a win the empirical base does not support. A quarterly all-hands that claims "AI saved us $25M this quarter" without the measurement rigour behind it is a Kotter-anti-pattern — it generates cynicism in the Step 4 volunteer army and poisons the Step 7 acceleration.

### Step 7 — Sustain acceleration, specialised

Kotter's seventh step is about compounding early wins into deeper change. For AI adoption, two acceleration mechanisms recur.

- **Expanding the role-redesign canvas across the function.** The engagement's canvas was drawn for two anchor roles (Chapter 5); the in-house AI Enablement Lead extends it across every role in the function over the next 18–36 months. Chapter 9's handoff names the extension plan.
- **Rolling the measurement cadence into the firm's operating rhythm.** The engagement's measurement cadence (Chapter 6) becomes a quarterly workforce-and-AI review the CAIO and CHRO run jointly. It is a standing meeting, with a standing agenda, on the firm's calendar.

The pitfall is acceleration that outruns capability. A program that moves from two piloted roles to twenty redesigned roles in a quarter will usually blow up the Step 5 barriers inventory (training, tooling, policy) and produce a cluster of visible failures that invalidate Step 6's wins.

### Step 8 — Institute change, specialised

Kotter's eighth step is about anchoring the change in culture and systems so it persists after the program ends. For AI adoption, the anchoring surface has three specific mechanisms.

- **Policy institutionalisation.** The AI-use policy exhibit (`mod-108`) is adopted as a firm-wide policy, not an engagement artefact. It is owned by Chief Legal or the Head of AI Governance, with a documented review cadence.
- **Role-description institutionalisation.** The role-redesign canvas (Chapter 5) becomes the official role description for the relevant roles, maintained by HR. Job postings, performance reviews, and promotion criteria all reference the redesigned role, not the pre-AI role.
- **Measurement institutionalisation.** The measurement cadence (Chapter 6) is integrated into the firm's management review stack. The AI-and-workforce quarterly review is a standing agenda item on the Operating Committee or equivalent.

The consultant's engagement ends somewhere between Step 5 and Step 7. Step 8 is explicitly the AI Enablement Lead's scope (Chapter 9). Naming this in the SOW and in the handoff is the ethical-line discipline of Chapter 1.

### A note on using the state-of-AI framing honestly

The Bain, BCG, McKinsey, and Deloitte state-of-AI publications are useful calibration data. They are also published by firms with a commercial interest in motivating AI-adoption engagements. The consultant's discipline from `mod-109` applies:

- **Cite the publication year and sample composition.** A 2024 survey of 1,363 executives across 11 industries is not the same as a 2026 survey of 3,000 executives in financial services. The consultant should know which.
- **Prefer directional claims over point estimates.** The surveys are useful for "the median large-enterprise is adopting faster than the median mid-market" claims and worse for "73.4% of firms have an AI strategy" claims.
- **Distinguish survey findings from the vendor's own interpretation.** The press release and the methodological appendix do not always say the same thing.
- **Pair the consulting-firm surveys with academic literature.** Chapter 3 is the canonical pairing — the surveys calibrate the market; the field experiments calibrate what is real.

## Example: specialising Steps 1 and 3 for the running engagement

**Step 1 — urgency** for the Commercial Finance engagement (Chapter 1's running example). The sponsoring CFO has read the McKinsey *Economic Potential of Generative AI* report, the McKinsey *State of AI* annual, and two trade-press profiles of peers who have "AI-ified" their finance function. The consultant's urgency framing is not those headlines. It is the specific cost-per-close number of the client's monthly close, the specific cycle-time of the FP&A deck, and the specific cost-per-forecast of the quarterly re-forecast — three numbers that locate the client's finance function in its peer group and in its own history. The urgency statement is: "At today's pace, Commercial Finance will deliver the FP&A deck 36 hours after peer-group median by the end of 2026 and 72 hours after by the end of 2027. The deck-vs-decision gap is the risk." This is a firm-specific, verifiable statement that does not depend on any single state-of-AI survey.

**Step 3 — strategic vision** for the same engagement. The one-page posture memo has five lines:

- *Workforce posture:* augmentation-heavy. Senior Financial Analysts and FP&A Managers operate as reviewers of AI-drafted analyses; headcount delta flat over 18 months, shape of work shifted.
- *Role redesign principle:* every analytical deliverable produced by a Senior Financial Analyst runs through the AI stack first; the human role is to verify, judge, and own.
- *Upskilling commitment:* every analyst and manager receives 24 hours of structured training in the first six months; the firm funds a monthly community-of-practice. Underperformance in verification is treated as a training issue, not a performance issue, in the first year.
- *Risk posture:* conservative on hallucinated numbers in external-facing outputs; moderate on hallucinated prose in internal-facing memos; conservative on vendor-side data leakage. The AI-use policy exhibit anchors the controls.
- *Success-metric commitment:* close cycle time, FP&A-deck cycle time, re-forecast cycle time, three verifier-defined quality measures. Reported quarterly. No headcount claim is reported until month 18.

The posture memo fits on one page, is signed by the CFO and the CAIO jointly, and is the artefact the AI Enablement Lead inherits as the root of the three-year plan. Chapters 4–9 flesh out the individual components; this memo is the anchor.

## Summary

- Kotter's eight steps are not replaced by AI adoption; they are specialised step-by-step, and the consultant's deliverables fall out of specific steps.
- Step 1 (urgency): firm-specific stakes, calibrated by state-of-AI surveys read honestly, not by trade-press headlines.
- Step 2 (coalition): must include workforce (CHRO) and BU leadership, not just AI and IT. A technology-only coalition fails.
- Step 3 (vision): a one-page posture memo with workforce posture, role-redesign principle, upskilling commitment, risk posture, and success-metric commitment. The engagement's root artefact.
- Step 4 (volunteer army): find the power users and listen to the sceptics; a volunteer army of advocates only misses failure modes.
- Step 5 (barriers): policy, procurement, IT/security, skills — a running inventory with named owners and removal dates.
- Step 6 (short-term wins): verifiable productivity and cycle-time wins are credible; headcount-reduction wins are not credible as Kotter "quick wins" and generate cynicism when claimed.
- Step 7 (acceleration): expand the role-redesign canvas and roll the measurement cadence into the firm's operating rhythm. Capability has to keep up.
- Step 8 (institute): policy, role description, measurement — anchored in HR, Legal, and the Operating Committee. Explicitly the AI Enablement Lead's scope, not the consultant's.
- State-of-AI surveys (Bain, BCG, McKinsey, Deloitte) calibrate the external picture; empirical field experiments (Chapter 3) calibrate what is real.
