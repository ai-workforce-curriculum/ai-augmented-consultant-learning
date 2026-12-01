# Chapter 1 — The AI-Augmented Interview Lifecycle: Question Ladders and Live Support

> *The interviewee does not know, and should not have to care, that you have an AI co-pilot. Everything it does for you lands either in the prep file before the call or in the summary after it. In the call, the only thing in the room is the two of you and the question.*

## Motivation

Interviews are the consulting activity where AI leverage is most tempting and most dangerous at the same time. Tempting, because the mechanical work around an interview — writing a discussion guide, drafting a question ladder, cleaning up a transcript, drafting a per-interview summary — is almost exactly the kind of structured drafting the current frontier models do well. Dangerous, because the interview itself is a human relationship; attention is finite; an AI that is "helping in real time" is almost always stealing attention from the only thing that matters, which is listening to the person on the other side of the table.

This chapter frames the AI-augmented form of the interview lifecycle and sets the operating discipline for the two places AI helps most — **before the call**, where the model widens the question ladder and cross-checks it against the issue tree; and **after the call**, where the model proposes a per-interview summary that the consultant verifies against the transcript before it goes anywhere near a finding. The middle — the live call — gets a short, deliberate treatment: what the AI can and cannot do while a human is in the room, and why "real-time AI assistant on your laptop" is almost always the wrong answer for the Level-30 consultant.

The classical interview-method canon — Kvale's *InterViews*, Rubin & Rubin's *Qualitative Interviewing*, the responsive-interviewing tradition — is the assumed baseline (see [`PREREQUISITES.md`](../../PREREQUISITES.md)). What this module adds is the specific operating discipline for the current AI stack: NotebookLM, enterprise Claude / ChatGPT / Gemini under a no-train posture, dedicated transcription services (Otter, Rev, enterprise Zoom / Teams / Meet captioning), and bespoke RAG over interview corpora. Ethics, consent, and data-handling — which gate most of the AI moves below — get their own depth read in [Chapter 2](02-consent-data-handling-and-the-ethics-of-ai-assisted-interviews.md); thematic coding under supervision is [Chapter 3](03-ai-assisted-thematic-coding-under-supervision.md); the three downstream artifacts are [Chapter 4](04-interview-to-insight-artifacts-summary-matrix-and-sentiment-map.md); voice-of-customer / voice-of-stakeholder exhibits are [Chapter 5](05-voice-of-customer-exhibits-and-when-to-delegate-to-the-analyst.md).

## Core concepts

### The interview lifecycle, with AI explicitly located

Treat the interview as four stages, not one event. Each stage has a different AI posture, and keeping them separate is what prevents "the AI helped me do the interview" from becoming the thing that happened.

| Stage | Window | What AI can usefully do | What AI must not do |
|---|---|---|---|
| **Prep** | Days to hours before | Widen the question ladder from the issue tree; draft a hypothesis-aware discussion guide; summarise what we already know about this stakeholder from the data room; stress-test the guide against the engagement charter | Decide which questions stay in the guide; set priority order; replace the consultant's read of the room |
| **Pre-call** | Minutes before | Hand you the one-page brief: who the interviewee is, what we hope to learn, the three questions that must be asked, the two we are holding back for the end | Generate new questions the consultant has not read; auto-populate the brief with facts you have not verified |
| **Live** | During the call | Record (with consent) via the client-approved transcription service; capture a timestamped transcript for later; take structured notes if a **human** scribe is present | Whisper suggestions in your ear; auto-generate follow-ups mid-call; rewrite your questions in real time; summarise "what the interviewee just meant"; be the second ear |
| **Post** | Hours to days after | Draft the per-interview summary; propose candidate themes; flag quotes that recur across interviews; draft the exhibit paragraph where the quote will appear | Finalise the summary; decide what the interviewee "really meant"; publish without a quote-provenance check against the transcript |

The distinction is not stylistic. It matters because each stage has a different *attention budget* — the Prep stage has hours of your focused attention; the Live stage has seconds and the interviewee's goodwill as its budget; the Post stage has, again, hours. Spending AI help in Prep buys you capacity in Live, where you have none to spend. Spending it in Live spends the interviewee's trust — a resource you cannot refill in this engagement.

### The AI-generated question ladder, anchored on the issue tree

The Prep move that pays off most reliably is building the **question ladder** — a short, ordered sequence of questions, grouped by theme, that moves from broad to narrow and from safe to probing. The classical shape is in Kvale and in Rubin & Rubin; what the AI adds is a fast widen-and-prune pass on top of the consultant's issue tree.

The move has four parts:

1. **Start from the issue tree**, not from a blank slide. For the engagement question that owns this interview — a branch from the [`mod-102/01`](../mod-102-hypothesis-driven-consulting-with-ai-copilots/01-issue-trees-and-driver-trees-with-ai-generated-candidate-branches.md) tree — the sub-branches the interview is designed to pressure-test are already named. The ladder is built against those sub-branches, so every question is a question *for a hypothesis*, not a conversational wander.
2. **Specify the stakeholder.** The same sub-branch, asked to a CFO, is a different question than asked to a merchandising lead or a frontline store manager. The ladder you build is for *this* stakeholder type (functional role, seniority, and — where relevant — disposition toward the engagement's thesis). This is what Exercise 01 of this module operates on.
3. **Widen with AI; prune with judgement.** Use Shape D (below) to generate a wide list of candidate questions per theme. The output is a flat candidate set, not a finished guide. The consultant then prunes and orders — the model does not decide what stays.
4. **Cross-check against the charter.** Walk the pruned ladder past the engagement charter one-liner (see [`mod-101/02`](../mod-101-role-ladder-and-engagement-contract/02-the-operating-contract-classical-canon-plus-ai-augmented-specifics.md)). If a question does not, directly or indirectly, serve the charter, strike it. Interviewees give you a finite amount of their time; wasting it on questions that do not serve the thesis is a quiet form of disrespect.

#### Shape D — The AI-widened question-ladder prompt

A reusable prompt for Step 3. Keep the skeleton; adapt the context.

```
Role: senior consultant preparing a client-interview discussion guide for
a management-consulting engagement.

Context:
- Client: {sector / size / geography / business model}
- Engagement charter one-liner: {one line, from mod-101/02}
- Issue-tree branch this interview supports: {branch + sub-branch(es)
  verbatim, from mod-102/01}
- Hypothesis under test: "{if the answer is X, what we expect to see /
  not see}"
- Interviewee: role + seniority + any known disposition toward the thesis
- Interview length: {e.g. 45 minutes}, of which ~5 for rapport and
  consent, ~5 for wrap and open floor, leaving ~{30-35} minutes for
  substantive questions
- Prior interviews already conducted on this branch: {short list, if any}

Task:
Generate a flat candidate list of 15-25 interview questions, grouped by
sub-theme, that:
- Move from broad / safe to narrow / probing within each sub-theme
  (the funnel shape)
- Are phrased as the interviewee would hear them, in the interviewer's
  natural voice (short sentences, one idea per question)
- Include at least one disconfirming-shape question per sub-theme — a
  question the interviewee could answer in a way that would contradict
  the hypothesis under test
- Include an explicit "what else should I be asking a {role} about this
  that I have not asked?" in the wrap group

Output:
Group 1: {sub-theme}
- Q1 (broad): ...
- Q2 (follow-up): ...
- Q3 (probing): ...
- Q4 (disconfirming): ...
Group 2: ...
Group 3: ...
Wrap: ...

Negative constraints:
- Do not pre-score the questions or recommend an order across groups.
- Do not invent facts about the interviewee or the client that are not
  in the context block above.
- Do not generate questions that assume a quantitative figure not
  stated in the context; quant discovery is asked, not asserted.
- Do not produce leading or double-barrelled questions
  (two questions pressed into one sentence).
```

The output is the raw material for the ladder. The finished ladder is on one page, with ~8–15 questions, in the order you will ask them, with the two or three "probes" written as sub-bullets rather than as independent questions. The AI-widened candidate set is retained in the prep file as provenance; the finished ladder is what goes into the interview room.

### What the AI-widened pass is specifically good at

Three patterns show up reliably when teams compare an AI-widened candidate list against a human-only draft:

- **The question you would have forgotten.** The pass surfaces sub-themes the consultant has not yet attached to this interview because they live elsewhere in the issue tree. Often these are adjacent-domain questions — a merchandising interview that should probe the supply-chain interface; a CFO interview that should probe the data-availability constraint.
- **The disconfirming-shape question.** The consultant's own draft ladder tends to be confirmation-biased in subtle ways (the question "how is AI helping your team?" presupposes it is helping). The AI, when explicitly prompted to produce disconfirming-shape questions, reliably produces at least one per sub-theme that the human draft missed. This is the same model-as-sceptic pattern as [`mod-102/04`](../mod-102-hypothesis-driven-consulting-with-ai-copilots/04-the-model-as-sceptic-disconfirming-evidence-and-counter-hypothesis-prompting.md).
- **Pre-phrased probes.** The model is useful at phrasing the two-step probe — the follow-up question that nudges a thin answer into a specific example — in a way that sounds natural rather than courtroom-adversarial.

What the AI-widened pass is *not* good at: deciding which questions to drop. The ladder is finite because interviewee time is finite, and the trade-off between questions is a judgement call about which hypotheses are most load-bearing for the engagement. That is the consultant's call every time.

### The hypothesis-aware discussion guide, in one page

The finished prep artifact for an interview is a one-page discussion guide. Its shape is stable across sectors:

- **Top block (3–5 lines).** The engagement charter one-liner; the interviewee's role and seniority; the specific issue-tree branch this interview is pressure-testing; the hypothesis under test; the three things you most want to learn from *this* interviewee.
- **Middle block (the ladder, ~8–15 questions).** Grouped by sub-theme, in order, with probes as sub-bullets. Open-ended questions dominate; closed questions appear only when a specific fact (a system name, a number, a date) is what you need.
- **Bottom block (closing).** The "what else should I be asking?" question; the thank-you and the consent-related wrap (see [Chapter 2](02-consent-data-handling-and-the-ethics-of-ai-assisted-interviews.md)); any follow-up you promised to send after the call.

The guide is one page because in the interview, you want to be able to glance at it and keep your eyes on the interviewee. A guide longer than one page is a guide you cannot read in real time.

### The live interview — what AI does and does not do in the room

Here is the firmest discipline in this chapter, and the one most often broken by consultants early in their AI-augmented practice. In the live interview:

- **Transcription is fine, under consent, through the client-approved service.** The transcript is what makes the Post stage AI-usable. The service used must be on the client's approved vendor list and operating under the client's no-train posture ([`mod-108`](../mod-108-client-side-ai-policy-and-vendor-selection/)). Consent is explicit — see [Chapter 2](02-consent-data-handling-and-the-ethics-of-ai-assisted-interviews.md).
- **A human scribe taking structured notes is fine, when available.** A second engagement-team member (often an analyst or associate) captures quotes verbatim where they can, flags themes in a prebuilt structure, and timestamps notable moments against the recording. The scribe does *not* talk unless the lead asks them to.
- **An AI listening in and prompting the interviewer is, almost always, not fine.** "Real-time copilot" tools that pop suggested follow-up questions on the interviewer's screen during the call steal exactly the attention the interviewer needs for listening. Two concrete failure modes recur: the interviewer reads the suggestion instead of noticing the half-second hesitation that would have unlocked the real answer; the interviewer asks the AI's phrased question verbatim and loses the interviewee's voice in favour of the model's. Even where the tool is useful in principle, the operating default for the Level-30 consultant is *off during the live call*. If the engagement requires real-time AI note-support, delegate it to a human scribe who operates the AI, not to the interviewer.
- **If you are solo** (no scribe available), lean on paper notes — short, timestamped markers with quote fragments — and reserve AI entirely for the Post stage. Trying to AI-assist in real time while solo-leading an interview is the specific pattern that produces the "you were on your laptop the whole time" post-interview complaint from clients, which is the end of the trust relationship that this engagement runs on.

The underlying point: the interview is a human move. AI helps you prepare for it and clean up after it. In the middle, the interviewee is a human, and the thing in the room is you.

### The post-interview summary — where AI earns its keep

Immediately after the call, while the conversation is still vivid, the Post stage begins. The AI's role here is specific: it produces the first draft of the **per-interview summary** so that the consultant can rewrite it rather than start from a blank page. This is where fluency-at-structured-drafting pays off cleanly, provided the draft is checked against the transcript.

The summary shape is treated as an artifact in [Chapter 4](04-interview-to-insight-artifacts-summary-matrix-and-sentiment-map.md). For this chapter, the key point is the *workflow*:

1. **Transcribe.** The approved service produces a timestamped transcript. Clean obvious artifacts (speaker misattribution, dropped words) by hand; do not let the model "clean" quotes, because that is exactly where it will paraphrase a verbatim quote into something smoother that the interviewee never said.
2. **Prompt the model with the transcript and the hypothesis context** (Shape B from [`mod-103/01`](../mod-103-ai-augmented-research-and-competitive-intelligence/01-commissioning-the-ai-research-assistant-stack.md), specialised for interview transcripts in [Chapter 3](03-ai-assisted-thematic-coding-under-supervision.md)). Request a structured summary with verbatim quotes and timestamp anchors.
3. **Verify every quote against the transcript** before the summary is used anywhere. The default failure mode is a *very slight* paraphrase of a quote — the model turning "I wouldn't say we're in a great place" into "I wouldn't say we're in a good place". These rewrites feel harmless; they are not. The consultant's name is on the exhibit.
4. **Rewrite the prose.** The consultant rewrites the summary in their own voice — the deliverable will carry the consultant's voice, not the model's. The model's draft is a scaffold.
5. **File both.** The model draft, the verified summary, and the transcript are all retained in the workpaper, following the research-log shape from [`mod-103/05`](../mod-103-ai-augmented-research-and-competitive-intelligence/05-the-research-charter-and-the-research-log.md). A partner spot-audit should be able to walk from a finding on a slide back to an exact passage in a transcript in under one minute.

### The two-person engagement economics

A note on roles, because this module sits inside the role-ladder discipline from [`mod-101/01`](../mod-101-role-ladder-and-engagement-contract/01-level-30-scope-and-the-ladder-around-you.md):

- When the engagement team includes an AI-augmented analyst (level 20), the IC-level mechanics — running the transcription service, cleaning the transcript, operating the thematic-coding harness, drafting the per-interview summary — are the analyst's work. The consultant commissions those artifacts, rewrites them in their own voice, and carries them into the cross-interview synthesis. This is the delegation discipline operated end-to-end in [Chapter 5](05-voice-of-customer-exhibits-and-when-to-delegate-to-the-analyst.md).
- When the engagement team does not include an analyst, the consultant does the IC work too. The shape of the work does not change; the clock on the consultant's day gets tighter, and the [`mod-110`](../mod-110-engagement-economics-and-ai-leverage/) engagement-economics implications are explicit about where that time comes from.

## Example: preparing a 45-minute interview with a CFO

Return to the mid-market retailer whose CDO asked *"should we invest in AI for merchandising, and if so, where?"* ([`mod-102/01`](../mod-102-hypothesis-driven-consulting-with-ai-copilots/01-issue-trees-and-driver-trees-with-ai-generated-candidate-branches.md) worked example). The issue tree has a *demand-forecasting* branch. One sub-branch is *data readiness and governance*. The CFO is being interviewed for 45 minutes next Tuesday to pressure-test the hypothesis that data-quality rather than model-quality is the binding constraint on AI-assisted forecasting in this business.

**Prep.** The consultant assembles the context block: the charter one-liner (*"evaluate whether and where to invest in AI-assisted merchandising, with a focus on demand forecasting as the first-mover hypothesis"*); the issue-tree sub-branch (*"data readiness and governance: do we have data of the right shape, cadence, and ownership to feed a forecasting model?"*); the hypothesis (*"if data readiness is the binding constraint, we expect to hear the CFO describe fragmented data ownership across merchandising and supply chain, limited access by analytics teams, and no clear data owner for forecasting inputs"*); the interviewee (*CFO, 11 years with the company, finance background, has publicly supported the AI investment thesis in the last earnings call*); and the three things we most want to learn (*where forecasting-input data lives today; who owns it; what governance would need to change to put it in a forecasting model's path*).

The consultant runs Shape D with that context. The model returns ~20 candidate questions grouped into four sub-themes: *current data landscape; data ownership and governance; what-would-change; disposition toward the AI merchandising investment*. Per the pattern above, the pass surfaces the adjacent-domain question the consultant had forgotten — a probe about data available from suppliers via EDI, not just internal systems — and a disconfirming-shape question — *"is there any category in your business where you already have the data, the ownership is clear, and AI-assisted forecasting has not been tried? If so, why not?"* — that would, if answered affirmatively, weaken the data-readiness-is-the-binding-constraint thesis.

The consultant prunes to 12 questions, orders them (broad to narrow, closing on disposition), rewrites them in their own voice (shorter, more conversational), and writes the one-page guide. The AI-widened candidate list is filed to `interviews/cfo-2026-mm-dd/prep/`; the finished guide is `discussion-guide.md` in the same folder.

**Pre-call.** Fifteen minutes before, the consultant re-reads the guide and the top-block context. There is no AI running during this period — the consultant is getting into the right headspace for the conversation.

**Live.** The call runs on the client-approved video platform with the client-approved transcription service active (consent is explicit at the top — see [Chapter 2](02-consent-data-handling-and-the-ethics-of-ai-assisted-interviews.md)). An analyst is on the call in scribe mode. The consultant has the one-page guide on a printed sheet next to the laptop, not open on screen behind the video window. No real-time AI copilot is active.

**Post.** Within two hours (while the call is still vivid), the analyst produces the cleaned transcript; the consultant and analyst run the Shape B / interview-corpus prompt from [Chapter 3](03-ai-assisted-thematic-coding-under-supervision.md); the consultant verifies every quoted passage in the proposed summary against the transcript; the consultant rewrites the prose. The verified summary, the model draft, and the transcript are filed. The per-interview summary artifact is now available for the cross-interview matrix in [Chapter 4](04-interview-to-insight-artifacts-summary-matrix-and-sentiment-map.md).

**What the consultant does not do.** Paste the raw Shape D output into the discussion guide. Let an AI copilot whisper follow-up questions during the call. Let the model smooth a quote in the summary. Any of those shortcuts is how AI stops being a tool and starts being the thing the interviewee notices was in the room.

## Summary

- Treat the interview as four stages — Prep, Pre-call, Live, Post. Each has a different AI posture; keeping them separate is what prevents "the AI helped me do the interview" from being what happened.
- The highest-leverage AI move is the Prep-stage question-ladder widen (Shape D), anchored on the issue-tree branch and the hypothesis under test. The model widens the candidate set; the consultant prunes, orders, and rewrites in their own voice.
- The AI-widened pass reliably surfaces the adjacent-domain question, the disconfirming-shape question, and well-phrased two-step probes. It does *not* decide which questions stay; that is the consultant's call every time.
- The finished prep artifact is a one-page discussion guide with top-block context, a ladder of ~8–15 questions, and a closing block including the "what else should I be asking?" and consent wrap.
- In the live interview, transcription (under consent, through an approved service) and a human scribe are fine. Real-time AI copilots that prompt the interviewer during the call are, almost always, not fine — they steal the attention the interviewer needs for listening.
- The highest-leverage Post-stage move is the model-drafted per-interview summary with verbatim quotes and timestamp anchors. Every quote is verified against the transcript before the summary is used anywhere; the consultant rewrites the prose in their own voice.
- The two-person engagement economics: when an analyst is on the team, the IC-level mechanics are theirs; when not, the consultant does the IC work. The shape of the work does not change.
- [Chapter 2](02-consent-data-handling-and-the-ethics-of-ai-assisted-interviews.md) picks up the ethics and data-handling constraints that gate several of the AI moves above — most importantly, *does the audio leave the client?*
