# Chapter 2 — The Honest Role for AI in the Room

> *The model can expand ideas, surface analogues, and challenge. It cannot read the room, cannot own decisions, and cannot replace facilitation craft. Any role you give it in the live workshop beyond those three is a role you will regret.*

## Motivation

Chapter 1 named the lifecycle and named, in passing, the two invariants: *the AI is not the facilitator* and *the room decides*. This chapter is the depth read on both. It is the shortest chapter in the module, by design, because the content is a *scope* — a specific, named set of things the AI does in the room and, as important, a specific named set of things the AI does not do. Scope is best written short.

The motivation for writing scope at all — rather than letting consultants figure it out from the lifecycle — is that the pressure to let AI do more in the live phase is real and growing. Vendor demos show the model "running the workshop". Participants arrive having seen the demos and sometimes ask why the AI is not doing more. Pressure from firm leadership to "operationalise AI leverage in client-facing settings" converts, in rooms where the facilitator has not pre-drawn the scope line, into AI being asked to do things it cannot do credibly. Those events burn engagements.

This chapter draws the line. It does so in three parts: what the model can genuinely do in the room (three things, and only three), what the model cannot do and the specific failure modes if it is forced to try, and the facilitation craft the model does not replace — because the craft is still the job.

## Core concepts

### What the AI can do in the room: three things, in detail

**1. Expand ideas on demand.**

A participant floats an idea. The facilitator, on the second screen, asks the model to expand it: *name the three strongest adjacent framings, the two obvious weaknesses, and one historical analogue.* The model returns a 200-word brief in under 30 seconds. The facilitator reads it, decides whether anything in it should land in the room, and keeps going.

The expansion is *for the facilitator's thinking*. It is not read into the room. It sometimes produces a question the facilitator then asks the group ("have we considered X?"). It sometimes produces nothing used. Either way the facilitator is better-prepared than without it, which is the entire purpose.

The failure mode: reading the model's expansion into the room verbatim. The model's prose is model-shaped, not facilitator-shaped, not firm-shaped, and not responsive to the specific group's vocabulary. Participants can tell. Reading model prose into the room announces that the facilitator is being supported by AI — which is not in itself a problem (see Chapter 5 on disclosure) — but more importantly announces that the facilitator's own thinking is thin. That reads as weakness and it is sometimes an accurate read.

**2. Surface analogues from history and other industries.**

The group is choosing between two options. The facilitator, sensing the choice is harder than the group is treating it, asks the model: *pull three analogues from other industries where a similar choice was made and name the three-year outcome.* The model returns three analogues with reasonable grounding: a healthcare system's centralise-vs-federate decision from 2019, a bank's build-vs-buy decision from 2017, a retailer's platform-consolidation decision from 2020.

The facilitator reads them. One is useful: the healthcare analogue is close enough to the current situation that the three-year outcome (federation stalled; regulatory pressure forced centralisation at year two) is worth surfacing. The facilitator introduces it to the group with attribution: *"there's an analogue I want to flag — a healthcare system faced a similar centralise/federate choice in 2019; what happened is X; here's why I think it matters for us."*

The analogue serves the group's thinking. It does not decide for the group. The failure mode: treating the analogue as predictive. The three-year outcome of a 2019 healthcare decision is *not evidence* about a 2026 industrials AI-operating-model decision. It is a prompt. Treat it as a prompt; let the room decide what weight to give it.

A specific risk worth naming: the model will cheerfully hallucinate the analogue. The 2019 healthcare case may not be a real case; the three-year outcome may be invented. The mod-109 hallucination discipline and the mod-103 confabulation register apply directly — any analogue the facilitator *lands in the room* needs to be a case the facilitator either personally knows or has verified. Analogues used only to inform the facilitator's thinking can tolerate more uncertainty; analogues spoken into the room cannot.

**3. Challenge a claim on the facilitator's request.**

The group is converging on a position. The facilitator, suspicious that convergence is happening too quickly, asks the model: *you are a hostile sceptic; argue the strongest case against the position the group just reached, in five lines.* The model returns the counter-case. The facilitator reads it, decides whether any of the five lines is worth putting to the room, and if so does so in the facilitator's own voice: *"before we lock this in, let me push back once — \[facilitator's rephrasing of the strongest line\]."*

The challenge served the group. The facilitator asked the question the group needed asking; the model generated the specific angle fast enough to be live. The failure mode: treating the model's counter-case as the counter-case. The model generates a plausible counter-case; it is not always the *right* counter-case for the group. Especially when the group's convergence is happening because of specific political history or specific stakeholder pressures that the model does not know about.

The three uses — expand, analogue, challenge — share a shape: *the facilitator asks; the model responds; the facilitator filters; the room receives (or does not).* The facilitator is always between the model and the room. That is the scope.

### What the AI cannot do in the room: five specific failure modes

**1. Read the room.**

The model cannot see the room. Even with a camera feed and a vision-capable model, the model cannot read what a human facilitator reads: *the CFO's jaw tightening when the word "centralise" is said; the COO's eyes drifting to the window; the Head of HR nodding along but not speaking; the fact that the CIO and the Chief Legal are sitting across from each other after they fell out over a vendor-contract clause last quarter.* These are the inputs facilitation runs on, and the model does not have them.

Even if a future vision-capable model were deployed on a workshop video feed, the signal/noise would be worse than a human facilitator, and the consent-and-disclosure cost (Chapter 5) would be very high. The scope line stands: **the model does not read the room**.

**2. Own decisions.**

A decision in a workshop has standing because *the people in the room decided it*. If the AI generated the decision and the room ratified it, the decision has the standing of a presentation that was agreed to, not of a shared commitment reached. The difference shows up in week 12 when the implementation runs into trouble and participants' willingness to carry the cost of the decision is the only thing between the engagement and failure.

The failure mode is subtle because it looks like efficiency. "The model drafted the sponsor-selection recommendation; the group ratified it in five minutes; we moved on." That looks efficient. Three months later, when the sponsor needs to defend the choice to a dissenting board member, there is no defence — because the sponsor did not *make* the choice. They agreed to it. That is weaker.

**3. Facilitate.**

Facilitation is a craft with a name. It includes: calling on the quiet person at the right moment; parking a side-topic without silencing the person who raised it; noticing when the group has lost the thread and restating the frame; managing the pace of the agenda against the energy in the room; deciding when to break; deciding when to end a conversation early because it has reached its useful conclusion. The model cannot do any of these because the model cannot read the room (failure mode 1).

A model that attempts to facilitate — "based on the discussion so far, the group should consider X" spoken into the room — will land flat, read as officious, and make the room less safe for the next participant who was about to say something risky. The failure is immediate and recoverable but costly to brand.

**4. Carry tact.**

Workshops include moments where a participant says something that is factually wrong, or politically risky, or that implicitly threatens another participant. The facilitator carries the tact to handle these: to validate the person, correct the fact, or de-escalate the threat, without damaging the relationship. The model carries no tact. Asked for tact, the model generates text that sounds like tact — that is, well-formed polite sentences. The model does not know who the person is, what their standing in the room is, what their prior history with the facilitator is, or what the political cost of correcting them publicly would be.

An AI output that attempts tact in a live context is dangerous because it is confident, plausible, and generic. Read verbatim into the room it will sometimes land fine and sometimes make a situation worse. The scope line: **tact is facilitation craft, not AI output**.

**5. Replace the facilitator's embodied presence.**

A facilitator in the room carries weight by being *there*: by looking participants in the eye, by drawing a diagram on a whiteboard that the group then builds on, by walking over to a quieter group during a breakout, by closing the laptop at a moment when the group needs the facilitator to be present with them. None of this is on a screen. A workshop whose facilitation is routed through a chat interface — "the AI is leading the breakout" — is a workshop whose participants will be polite about it and will tell their colleagues not to do this again.

Even partial replacement — "the AI is running the dot-vote while I take a breath" — carries a cost. The breather is fine; the AI *running* the dot-vote reads as abdication. The scope line is: **the facilitator is present; the AI is support**.

### The explicit test: "does this use respect the scope?"

Before any live use of the facilitator-side assistant (Chapter 3's depth read), the facilitator should be able to answer four questions yes:

1. *Am I asking the model for expansion, analogue, or challenge?* If the answer is "I'm asking the model to facilitate", the scope is already broken.
2. *Am I the one who decides what, if anything, from the response lands in the room?* If the answer is "I'm going to read whatever the model says back out loud", the scope is broken.
3. *Would I be comfortable disclosing exactly how I used the model if a participant asked?* The Chapter 5 disclosure norm backstops this; the test is that the use would survive full transparency.
4. *If the response is wrong (hallucinated analogue, mis-named pattern, weak counter-case), is my downside bounded by my own filtering?* If the answer is "no, I'll land the response in the room without checking", the scope is broken.

Four yes-es and the use is in scope. A single no and the use is not. The test takes five seconds in the facilitator's head and is the operational equivalent of the scope line.

### Why the scope matters beyond the room

The scope line is a brand position for the engagement as much as an operational guardrail. Clients who have been to AI-vendor demos arrive at workshops with one of two priors: *"the AI is magical and will run this for us"* or *"consultants are just dressing up AI output and charging us for it"*. Both priors are wrong in the same direction — both overestimate what the AI can do in the room. A consultant whose workshop runs inside the scope this chapter draws rebuilds the client's calibration by the end of the first hour: the AI is in the stack, visibly; the facilitator is leading, visibly; the scope is honest, visibly. That is a longer-lived advantage than any one workshop.

The scope line also shapes the engagement's economics ([`mod-110`](../mod-110-engagement-economics-and-ai-leverage/) is the depth read). An engagement that priced itself on the premise that AI replaces facilitation is pricing a service it cannot deliver. An engagement that priced itself on the premise that AI frees facilitation time for the facilitator to invest in judgement, rehearsal, and synthesis is pricing honestly. The scope here is the operational definition of the latter.

### The empirical anchor

The jagged-frontier finding from Dell'Acqua *et al.* ([HBS WP 24-013](https://www.hbs.edu/faculty/Pages/item.aspx?num=64700)) applies directly: AI-using consultants were better at tasks inside the AI's frontier and *worse, with higher confidence,* at tasks outside it. Live facilitation is outside the frontier. Expansion, analogue, challenge are inside — roughly, these are text-generation tasks with a human filter. Reading the room, owning decisions, and carrying tact are outside — they are embodied, social, context-rich tasks that no current-generation model can perform credibly, and the confidence-without-accuracy risk is highest exactly when the model is asked to perform them.

The empirical posture, specialised for the live-workshop case: **lean on the model where it is strong (expand, analogue, challenge, text-generation under the facilitator's filter). Hold the line hard where it is weak (read the room, own decisions, facilitate, carry tact, be present).**

## Example: the scope applied in two live moments

**Moment 1 — scope respected.**

9:45 am. The group is 40 minutes into breakout 1. The facilitator notices that the two groups have come to the same conclusion through very different reasoning paths. She is about to call them back for the debrief. She leans into her second screen and prompts the facilitator-side assistant:

> *"Both breakout groups reached 'federated-short' on the 2x2 but via different reasoning. Group 1 emphasised risk; group 2 emphasised speed. Suggest two questions I could ask in the debrief to make the different reasoning visible to both groups. Also name any standard facilitation pattern for when two groups agree by coincidence."*

The model responds in 15 seconds. Two questions ("which of the risk considerations that drove group 1's answer would also change group 2's answer under a different timeline?" and "if we were operating under a two-year horizon instead of a six-month one, where would the groups' reasoning diverge?"), plus a pattern name ("false consensus" from the group-decision literature). The facilitator reads it. She likes the second question; the first she doesn't need. She uses the second one in the debrief, in her own voice: *"before we celebrate the match, I want to test it — if we were on a two-year horizon instead of six months, where would your reasoning differ?"* The group spends five productive minutes on that question. The "false consensus" pattern name she keeps in her head; she doesn't name it in the room because naming jargon back at an exec team at 9:50 am would read wrong.

Scope respected. Expansion asked for; facilitator filtered; the one useful item made it into the room in the facilitator's own voice.

**Moment 2 — scope broken.**

A different engagement, a different facilitator. 2:15 pm on a tight afternoon. The group is stuck on an action-plan sequencing question. The facilitator, feeling the time pressure, decides to let the assistant "take a turn":

> *"Draft a 60-day sequenced action plan for the AI operating-model build, as a bullet list, in the voice of a seasoned transformation facilitator. I'll read this to the group."*

The model obliges with a clean list. The facilitator reads it to the group verbatim. The group nods politely. The facilitator thinks the moment went fine. In the car at 6 pm he realises three things: (a) the group did not debate the sequence, they ratified it; (b) the CIO's specific concern about sequencing of the policy work did not land because he did not press it against a plan he had not helped build; (c) the action items that come out of the synthesis will not be owned the way owned action items usually are.

By week six, two of the eight action items have slipped. Each is slipped by a participant who, pressed on it, says some version of *"we didn't really agree to that — the consultant read a list and we didn't push back"*. That is the cost of the scope break.

Scope broken. Facilitation delegated to the model. Confident, plausible, and wrong — the specific failure mode the jagged-frontier evidence names.

## Summary

- The AI's role in the live workshop is scoped to three things: **expand ideas**, **surface analogues**, **challenge claims**. All three on the facilitator's request, filtered by the facilitator, with the facilitator deciding what (if anything) lands in the room.
- The AI *cannot*: read the room, own decisions, facilitate, carry tact, or replace the facilitator's embodied presence. Each is a specific failure mode with named consequences.
- The four-question scope test: am I asking for expand/analogue/challenge; am I the filter; would I be comfortable disclosing this use; is my downside bounded if the model is wrong? Four yes-es is in scope; one no is not.
- The scope line is both an operational guardrail and a brand position. Participants recalibrate their priors about AI in the room when the scope is drawn honestly in the first hour.
- The empirical anchor: the jagged-frontier evidence shows AI makes tasks inside the frontier faster and better and tasks outside it worse with higher confidence. Live facilitation is outside the frontier.
- The failure mode in the room is subtle: a facilitator asks the model to "take a turn" under time pressure, reads the output verbatim, the group ratifies instead of debating, and the action items slip in week six because they were not owned. This is the cost worth remembering.
- Chapters 3, 4, and 5 build on this scope. The facilitator-side assistant (Chapter 3) is the operational surface for the three in-scope uses; synthesis (Chapter 4) is where the room-decides invariant materialises as traceable themes; disclosure (Chapter 5) is the client-facing contract that the scope is being respected.
