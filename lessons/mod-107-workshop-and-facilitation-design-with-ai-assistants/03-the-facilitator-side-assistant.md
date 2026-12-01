# Chapter 3 — The Facilitator-Side Assistant: Prompt Library and Live Use

> *The assistant sits on your second screen, loaded with the pre-read and the agenda, available for three kinds of query: expand, analogue, challenge. You prompt it in five seconds, read it in ten, decide in five. If the loop is longer than twenty seconds end-to-end, you have broken the room.*

## Motivation

Chapter 2 drew the scope: three in-scope uses (expand, analogue, challenge), five explicit failure modes, and a four-question scope test. This chapter is the operational surface — how the facilitator-side assistant is actually set up, prompted, and used in the live phase.

The chapter is prescriptive because the live phase is unforgiving. Reading the model's response for 90 seconds while the group waits is not a neutral event — the group fills the silence with speculation about what the facilitator is reading, and the facilitator's authority erodes by the second. Everything in this chapter is in service of **compressing the prompt-to-usable-response loop to under twenty seconds** without sacrificing the quality of the response.

The compression comes from preparation. A facilitator who writes prompts from scratch during the workshop will never hit twenty seconds. A facilitator who has a prompt library, pre-loaded with the pre-read as context and five parametrised templates, can hit it. The library is the work.

## Core concepts

### The setup: what the facilitator-side assistant is, physically

**Hardware.** A second screen the room cannot see. Typically the facilitator's laptop open at the lectern or at the facilitator's seat at the table, angled so only the facilitator sees it. A second screen on a conference-room display *facing the room* is not a facilitator-side assistant; it is an invitation for the room to read along, and the scope collapses.

**Software.** A current-generation AI assistant (Claude, ChatGPT, or Gemini) at the tier that the engagement's DPA supports for the client's data (see [`mod-108`](../mod-108-client-side-ai-policy-and-vendor-selection/)). Enterprise tier with no-training guarantees is the baseline for client-identifying content; personal tier is acceptable only for workshops that explicitly avoid naming the client in prompts.

**Context load.** Before the workshop, the facilitator loads a single long context message with:

- The pre-read (full text).
- The agenda (full timing).
- The participants' roles and the one-line working context for each (e.g., *"CIO: owner of current three-pilot portfolio; has stated preference for federated model; has a specific contested history with Chief Legal over vendor-lock-in"*).
- The engagement's one-paragraph background brief.
- Three to five of the pre-read's "known-to-be-live" facts — the figures, dates, and names the model may need to reason with.
- A clear statement of the assistant's role: *"You are a facilitator-side assistant. Your job is to respond to the facilitator's live queries during a client workshop. You will be asked for idea expansion, historical/industry analogues, or counter-arguments on demand. You do not see the room; you do not know what is happening in it beyond what I tell you. Your responses must be brief enough to be read in ten seconds. You are never spoken into the room verbatim; the facilitator is the filter."*

The context-load prompt is 2 000 to 5 000 words typically, and takes 30 to 90 seconds to set up at the start of the day. It is the single most load-bearing thing the facilitator does for the live phase.

**Prompt library.** Five to seven pre-written prompt templates, each with placeholder slots the facilitator fills in during the workshop. Templates below.

**Logging.** The chat session itself is the log, but a shadow log — a simple notes file — captures the time each query was made, so the post-workshop retro can reconstruct where live support was used. The facilitator or the scribe owns the shadow log.

### The prompt library: five templates

The library has five templates. Each is a specific shape for a specific in-scope use. Together they cover the live-use surface.

**Template 1 — Expand.**

```
[EXPAND] A participant has just raised this idea:
"<verbatim or paraphrase>"
Briefly expand this idea for me (in under 150 words).
Give: (a) the three strongest adjacent framings; (b) the two obvious weaknesses;
(c) one historical analogue I could use *if I decide to*.
I will filter. Do not write for the room; write for me.
```

Use: when a participant floats an idea and the facilitator wants a fast expansion to decide whether to press on it or move on.

**Template 2 — Analogue.**

```
[ANALOGUE] The group is choosing between <A> and <B>.
Pull three analogues from other industries or historical cases where a similar
choice was faced. For each: one-sentence case, one-sentence choice made,
one-sentence three-year outcome, one-sentence why it may NOT apply to our
situation. If you are uncertain about the accuracy of any case, mark it [UNCERTAIN]
and I will not use it in the room.
```

Use: when the group is at a decision fork and the facilitator wants to surface external reference points. The [UNCERTAIN] flag is the mod-109 honest-uncertainty discipline specialised for live use — a flagged analogue is for the facilitator's thinking only.

**Template 3 — Challenge.**

```
[CHALLENGE] The group is converging on:
"<current position>"
You are a well-briefed sceptic. In five lines, argue the strongest case
AGAINST this position. Prioritise challenges the group probably has not raised
in the last 20 minutes. Flag any challenge you are inventing (vs grounding in
the pre-read or the context I loaded).
```

Use: when convergence is happening too quickly and the facilitator wants a specific angle of challenge to put to the room — in the facilitator's own voice.

**Template 4 — Pattern-name.**

```
[PATTERN-NAME] Two participants are talking past each other on this:
Participant A ({role}) says: "<paraphrase>"
Participant B ({role}) says: "<paraphrase>"
Name the standard pattern of disagreement they are having (if any). Give the
name, one-sentence definition, one-sentence why it typically does not resolve
without an intervention, and one-sentence intervention I could try.
```

Use: when the facilitator senses that a disagreement is a well-known type and wants a vocabulary for it, plus an intervention option. The pattern name is usually for the facilitator; the intervention is often read into the room in the facilitator's phrasing.

**Template 5 — Fact-check.**

```
[FACT-CHECK] A participant has asserted:
"<specific factual claim>"
Is this claim supported by the pre-read I loaded or the engagement context?
If it conflicts with anything in the pre-read, quote the pre-read passage and
flag the conflict. If the claim is outside the pre-read, say so and mark the
claim [NOT VERIFIED]. Do not attempt to verify the claim from your training
data; I will treat anything outside the pre-read as unverified.
```

Use: when a participant makes a specific factual claim (a number, a date, a competitor action) and the facilitator wants to know whether it conflicts with what the engagement has already verified. The strict scoping to pre-read + engagement context is critical: this is the template where model confabulation would most damage the workshop, so the template explicitly tells the model not to attempt to verify beyond what the facilitator provided.

### Why five and not fifteen

Prompt libraries fail by ambition. A facilitator who has written 15 templates will have forgotten which is which by 2:30 pm; the live-phase latency budget is destroyed by template lookup. Five templates, cleanly scoped, each covering one of the common live needs, is the correct size.

Related: the templates share a shape — bracketed verb at the top, context slot, format constraint ("in under 150 words", "in five lines", "briefly"). The shape is deliberate: the facilitator's eye learns to recognise which template is which from the bracket keyword, and the format constraint produces responses the facilitator can actually read in ten seconds. A template that produces 400-word responses is unusable in the live phase regardless of how good the response is.

### The twenty-second loop

The live-use loop:

- *T+0s:* facilitator identifies a moment to query the assistant.
- *T+0 to T+5s:* facilitator switches to the laptop, picks the template, fills the slot (usually by pasting a paraphrased quote or typing a short phrase).
- *T+5 to T+10s:* facilitator submits; model begins streaming.
- *T+10 to T+15s:* facilitator reads the streaming response.
- *T+15 to T+20s:* facilitator decides whether to use anything; switches attention back to the room.

Twenty seconds is the target. Some queries (expand, pattern-name) can be done in fifteen. Some (fact-check against a long pre-read) can run to thirty. Anything longer than thirty and the facilitator has either chosen the wrong template, over-scoped the query, or the room is no longer going to benefit from the response. **Abandon the query rather than let the loop drag.** The group would rather have the facilitator present and un-helped than absent and reading.

Operational practice: the facilitator should **never look away from the room for more than fifteen seconds without re-engaging**. If a response is still streaming at fifteen seconds, the facilitator looks up, makes eye contact with a participant, says a facilitator thing ("let me come back to that in a moment — \[other participant\], you had something earlier"), and reads the response when the attention shifts naturally. The assistant should never be more important than the room.

### Latency, model choice, and the fallback

The twenty-second loop requires that the model respond fast. Current-generation enterprise-tier models (Claude Opus / Sonnet, GPT-5 / GPT-5-Thinking, Gemini 2.5-Pro) stream the first tokens in 2 to 5 seconds and finish a 150-word response in 10 to 20 seconds. That is within budget — just.

Two latency risks to pre-empt:

- **Thinking mode / extended reasoning on.** Modes that add explicit chain-of-thought (Claude's extended thinking, GPT's thinking variants, Gemini's deep-think) add 20 to 60 seconds of response latency before the first useful token. Turn them off for the facilitator-side assistant. The live use case is not a case that benefits from extended reasoning; it benefits from fast, short, filtered-by-human responses.
- **Network dependence.** The workshop venue's WiFi fails sometimes. The facilitator should have a mobile-hotspot fallback and should have tested the assistant through the hotspot before the workshop. A workshop where the assistant is down is a workshop that reverts to pre-AI facilitation — that is fine and recoverable if the facilitator was not dependent on the assistant. It is a problem if the facilitator had pre-committed to the assistant as the sole support and now has to fake it.

**The fallback discipline: the facilitator must be able to run the workshop without the assistant.** If the assistant is support rather than crutch, the fallback is cheap. If the facilitator has designed the workshop around the assistant's presence, the fallback is expensive — and that design is itself a scope break per Chapter 2.

### Live use against a transcript: the dry-run

The prompt library should be dry-run against a transcript excerpt before the workshop. This is the exercise in the third exercise of the module; the summary here is: take a real transcript from a prior workshop (yours or a colleague's, with consent), pick five moments that would have triggered a template, run the template against the loaded context, and time the loop. The dry-run surfaces:

- **Templates that are mis-tuned.** The expand template returning 300 words instead of 150 means the format constraint is not biting; rewrite to "in exactly 100 words or less".
- **Context that is under-specified.** The model asking a clarifying question in the response means the context load did not give it enough to go on; add more to the load.
- **Latency problems.** A template that routinely takes 35 seconds should be rewritten or retired.
- **Wrong-shape responses.** A challenge template that responds with hedging instead of a sceptic's attack means the "you are a well-briefed sceptic" framing is weak against the model's sycophancy default; sharpen it per the [sycophancy evidence](https://arxiv.org/abs/2310.13548) from the mod-106 chapter-4 references.

A workshop whose prompt library has been dry-run against a transcript is a different quality of workshop from one whose library has not. The exercise is cheap and the payoff is live-phase credibility.

### The honest-use notes

Two operational notes that often get missed:

**Model output is provisional even for the facilitator.** The facilitator's filter is not infallible. Under time pressure, a confident-sounding model response can bypass the filter and land in the room. The second-guess discipline — *"did I actually check that analogue is real?"* — is the facilitator's own [`mod-109`](../mod-109-honest-uncertainty-and-anti-hallucination/) instinct applied live. The Chapter 2 four-question scope test is the operational version; run it on every substantive use.

**The assistant is not a note-taker.** Live note-taking from the room into the facilitator-side chat produces a second transcript that is slower, incomplete, and un-consented. If note-taking is desired, use a proper transcription tool with consent (Chapter 5) and a human scribe. The facilitator-side assistant is for expand/analogue/challenge; it is not for recording what is being said.

### The retro input

Every use of the facilitator-side assistant during the workshop feeds the post-workshop retro:

- *How many times was each template used?*
- *How many times did a response actually make it into the room, and in what form (quoted vs rephrased, question vs statement)?*
- *How many times did the facilitator decide the response was not useful? (This is the healthiest number — high "not useful" means the filter is working.)*
- *Any moment where the facilitator felt the twenty-second loop was broken? What was happening in the room when it broke?*

The retro answers inform the next workshop's library and context load. Over an engagement with multiple workshops, the library and context load drift toward the shape the facilitator actually uses — which is the shape that fits the specific client, rooms, and participant mix.

## Example: the library in use during a 90-minute breakout debrief

9:30 am to 11:00 am. Breakout 1 ran 9:30–10:45; debrief runs 10:45–11:30. The facilitator used the assistant three times during the debrief.

**Use 1 — pattern-name, 10:51 am.**

The CIO and the Chief Legal start on the vendor-lock-in disagreement for the third time in the day. The facilitator opens the laptop, uses Template 4:

```
[PATTERN-NAME] Two participants are talking past each other on this:
Participant A (CIO) says: "we need to lock in a vendor so the technical
investment is not fragmented — standardisation is the point of consolidating".
Participant B (Chief Legal) says: "that's exactly the problem — we have no
visibility into their roadmap and locking in means we inherit whatever they
decide to change in their terms".
Name the standard pattern of disagreement they are having (if any).
```

Response in 12 seconds: *"Pattern: 'investment lock-in vs optionality'. Definition: a recurring pattern in enterprise buy decisions where one party prioritises the commitment-reducing-fragmentation value while the other prioritises the future-optionality value; neither is wrong, and the disagreement resolves only when the group explicitly separates the technical lock-in from the contractual lock-in. Why it does not resolve on its own: the two parties are usually arguing different time horizons without noticing. Intervention: ask both parties to separate the technical commitment (which can usually be managed via standards) from the contractual commitment (which can be managed via exit terms); treat them as two negotiations."*

The facilitator reads it in ten seconds. She uses the intervention in her own words: *"before we go in circles, let me try to separate two things — one is the technical commitment, where the standardisation argument lives; the other is the contractual commitment, where the exit-terms argument lives. CIO, which of those is the one you need? Chief Legal, which one are you most concerned about?"* The group spends six productive minutes on the separation. The disagreement does not fully resolve but it visibly reframes.

**Use 2 — fact-check, 11:04 am.**

The COO asserts that "no peer at our scale has made the centralised model work". The facilitator uses Template 5:

```
[FACT-CHECK] A participant has asserted: "no peer at our scale ($4B diversified industrials, 11 divisions) has made the centralised AI operating model work".
```

Response in 14 seconds: *"The pre-read's peer-benchmark exhibit (page 4) names three cases of operating-model shape at or above $4B. Of the three, one (case A, chemical manufacturing, $6.2B) runs centralised with a three-year outcome the pre-read describes as 'successful at consolidating platform spend, slower on business-line innovation'. The pre-read does not characterise this as 'making it work' or 'not'; the characterisation is contested. Recommend you ask the COO which framing of 'work' he means — platform-spend or business-line-innovation — and let the group respond to his framing rather than the generic claim."*

The facilitator reads it. She uses it to ask the COO: *"before we take 'nobody has made it work' as a shared fact — the pre-read names case A at $6.2B as having consolidated platform spend but slower on business-line innovation. When you say 'made it work', which part of that are you measuring against?"* The COO acknowledges the point, re-states as "nobody has made it work on business-line innovation", and the conversation sharpens.

**Use 3 — challenge, 11:19 am.**

The group is converging on federated-short. The facilitator senses it is converging on the easy answer. Template 3:

```
[CHALLENGE] The group is converging on: "federated AI operating model, six-month horizon for first operational shape". You are a well-briefed sceptic. In five lines, argue the strongest case AGAINST. Prioritise challenges the group has not raised in the last 20 minutes.
```

Response in 10 seconds. Five lines. Two of them the facilitator has already heard raised; three are fresh. The strongest fresh line: *"Federated-short optimises for speed at the cost of policy coherence; your Chief Legal has flagged the vendor-lock-in disagreement twice today, and a federated model with six divisions each contracting independently will reproduce that disagreement six times. The decision you may actually be making is 'accept six future vendor-contract disputes to get speed now'."*

The facilitator uses it. In her voice: *"before we land here, let me push once — is the group aware that federated-short with six divisions means six separate vendor negotiations and the Chief-Legal/CIO disagreement we just had probably reproduces at each division? Are we comfortable buying speed for that cost?"* The group is not comfortable. They spend eleven minutes refining the federated-short shape into a federated-short-with-standing-policy-guardrails shape. The workshop's decision ends up stronger.

**Retro.**

End of day, the facilitator's shadow log shows three uses, all scope-respecting, each loop under twenty seconds, each landing in the room in the facilitator's own voice. The uses made the workshop better. The group's decision ratification at 4:40 pm specifically referenced "the vendor-negotiation cost we flagged at 11:19" — the participants have fully owned the shape of the decision. That is the scope working.

## Summary

- The facilitator-side assistant lives on a second screen the room cannot see, pre-loaded with the pre-read, the agenda, the participant context, and a role-scoping prompt that restricts it to expand/analogue/challenge.
- The prompt library has five templates: expand, analogue, challenge, pattern-name, fact-check. Each template has a bracketed verb, a context slot, and an explicit format constraint. Five, not fifteen — a library larger than five destroys the live latency budget.
- The live-use loop is twenty seconds end-to-end: five to pick and fill the template, five to submit, ten to read, decide-and-use. Anything longer and the facilitator should abandon the query rather than break the room.
- Turn off extended-thinking modes for the live assistant. Have a hotspot fallback. Be able to run the workshop without the assistant — the assistant is support, not crutch.
- Dry-run the library against a transcript excerpt before the workshop. The dry-run surfaces mis-tuned templates, under-specified context, and latency problems. This is the Exercise 2 content.
- Model output is provisional even for the facilitator. Run the four-question scope test from Chapter 2 on every substantive use. The assistant is not a note-taker; transcription is a separate (Chapter-5-governed) artifact.
- Each use of the assistant feeds the post-workshop retro: how often used, how often landed in the room, how often filtered out, where the loop broke. The retro drives the next workshop's library.
- The win pattern: the room gets the benefit of model-fast expansion/analogue/challenge, in the facilitator's voice, filtered through the facilitator's judgement, under twenty seconds per use. The participants own the decisions because they made them; the facilitator was better-prepared because the assistant made her faster at thinking in support.
