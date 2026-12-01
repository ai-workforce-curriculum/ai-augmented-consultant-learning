# Chapter 4 — The Model as Sceptic: Disconfirming-Evidence and Counter-Hypothesis Prompting

> *The model is not your scribe. It is the strongest reader you can summon on 30 seconds' notice. Use it to attack your work, not to flatter it.*

## Motivation

The default posture an AI co-pilot takes with your hypothesis is agreement. Alignment training, instruction-following, and the statistical pull of "complete the user's thought" all push in the same direction: the model wants to help you say what you are already saying. In a research or drafting phase that is often useful. In a hypothesis-testing phase it is actively dangerous, because *the model's agreement looks exactly like the model's judgement*, and consultants who confuse the two ship recommendations that feel verified but are not.

The Dell'Acqua *et al.* jagged-frontier paper has the clearest empirical reading of this failure mode. On complex business problems that mix quantitative and qualitative evidence, consultants with AI access performed *worse* than consultants without — and were often *more confident in their worse answers*. The "confidence-without-accuracy" finding is the model-as-scribe pattern in field-experiment form: the model confirms, the consultant anchors, the reviewer is left to catch the error.

The counter-move is to flip the model's default posture deliberately. For every hypothesis you plan to carry into a deliverable, run a **sceptic prompt**: the model's job is to try to refute you, to surface the strongest disconfirming evidence, to name the counter-hypotheses you have under-explored, and to critique your reasoning the way a hostile reviewer at the partner-review table would. The output is not a verdict on whether your hypothesis is right; the output is a list of the weakest points in your case that you then either strengthen, qualify, or yield on.

This chapter is the discipline for running the sceptic prompt as a repeatable move — not an occasional "let me ask the model what's wrong with this" ad-hoc, but a ritual with a shape, a prompt pattern, a triage step, and an integration back into the storyline (Chapter 2) and the pre-wiring (Chapter 3).

## Core concepts

### Why the model agrees by default — three mechanisms

Understanding why the default is agreement helps design prompts that genuinely flip it.

- **Instruction-following gradient.** Modern chat models are post-trained to be helpful on the user's stated task. If your stated task is "help me argue X", helpfulness means producing arguments for X. The prompt must change the stated task from *help me argue* to *argue against me*.
- **Statistical completion pressure.** Even without instruction-tuning, the raw next-token distribution of fluent prose about *X* is biased toward continuations that develop *X*, because that is what most training text does. "The hypothesis is Y, and the evidence shows [continuation]" has far more training mass on confirming continuations than on disconfirming ones. The prompt has to pull against the distribution.
- **The model cannot see your blind spots directly.** A sceptic prompt that only hears your hypothesis and your evidence is still working within your frame — it knows what *you* know and reasons from there. To bite harder, the prompt has to invite framings outside your frame: alternative hypotheses, outside-view base rates, how a specific hostile stakeholder would read your argument.

The three mechanisms together explain why an ad-hoc "any concerns?" question gets back polished hedges rather than cutting critique. The prompt has to do work.

### The four sceptic prompts — a repertoire

In practice, four prompt shapes together produce more disconfirming surface area than any single prompt. Run them in parallel — different model sessions, same inputs — and triage the merged output.

- **The pre-mortem.** *"Assume it is six months from the engagement close and the recommendation has visibly failed at the client. What is the most likely story for how it failed? Walk through the specific evidence, interviewee, number, or assumption that turned out to be wrong, and the chain from there to the failure."* Named after Gary Klein's technique; shifts the model from "assess this hypothesis" to "narrate a specific failure", which is a completion distribution with more disconfirming content.
- **The counter-hypothesis generator.** *"Our working hypothesis is H. List 5 alternative hypotheses H' that would explain the same observed evidence equally well or better. For each, name the single piece of evidence that would most strongly distinguish H from H', and whether that evidence is in our analytic plan."* Directly operationalises the H' list from Chapter 3. Pushes the model past the negation of H (easy, usually unhelpful) into genuinely different explanatory frames (harder, usually load-bearing).
- **The hostile reviewer.** *"You are {a specific named-role reviewer — the client's CFO; a partner at a competing firm the client is likely to consult for a second opinion; the AIGP-certified governance partner at the client}. Read this storyline and this evidence, and write the three questions you would ask that the engagement team is least prepared to answer."* Specificity of reviewer matters — a generic "critical reviewer" gets back generic critique; a *specifically named* role gets back critique in that role's idiom, which maps cleanly to the stakeholder you will actually face.
- **The outside-view prompt.** *"Set aside the specifics of this client. From the reference class of similar engagements / recommendations / decisions in the industry, what is the base-rate outcome? What percentage of recommendations shaped like ours succeed, fail, or stall? What are the usual failure modes in the reference class, regardless of this client's specifics?"* Operationalises Kahneman's outside-view / reference-class forecasting. Pulls against the inside-view optimism the engagement team has built up.

Four prompts, each 2–5 minutes of model time, usually produces 15–30 distinct disconfirming points. The consultant's job is triage.

### Giving the sceptic the right inputs

The sceptic prompt is only as sharp as its inputs. Three input blocks dramatically improve the critique quality:

1. **The hypothesis, verbatim.** Not paraphrased, not softened, not pre-defended. State what you believe and are about to recommend.
2. **The pre-wiring lists from Chapter 3 — H+, H−, H'.** The sceptic reads the signals you committed to looking for and checks whether (a) the planned analyses can actually surface them and (b) the thresholds you set would catch the failures the sceptic is now narrating. Without the lists, the sceptic reasons from scratch; with them, the sceptic audits a commitment.
3. **The evidence you have so far.** The analyses that have returned, the interviews conducted, the numbers verified. Cite them with their provenance (`mod-103` research log, `mod-104` interview quote with provenance, `mod-105` verified number). The sceptic can then critique the *evidence*, not just the *claim*.

A combined skeleton for the four prompts:

```
Working hypothesis (verbatim, as it would land in the SCQA Answer):
"{one sentence}"

Pre-wiring (H+ / H− / H' signal lists from the pre-wiring memo):
{paste the three lists, each signal with data source and threshold}

Evidence so far (with provenance):
{paste the 5-10 load-bearing findings; include source citations}

Audience and stakes:
{who reads the eventual deliverable; what decision rides on it; what
happens if the recommendation is wrong}

Prompt {A | B | C | D — pre-mortem / counter-hypothesis /
hostile-reviewer / outside-view}:

{the specific prompt from the repertoire above}

Constraints:
- Be specific. "Weak evidence" is not useful; "the interview sample
  of 6 directors is biased because 4 of 6 are from the two highest-
  performing regions" is useful.
- Cite the evidence you are critiquing. Do not critique in the abstract.
- If a critique depends on evidence I have not given you, say so and
  flag what evidence would be needed.
- Rank the critiques by severity. The top 3 are what I will act on.
```

The constraints block is doing a lot of work: it forces specificity, forces evidence-grounded critique, surfaces missing-evidence gaps, and forces ranking so triage is cheap.

### Triage: three buckets

Each critique the sceptic raises lands in one of three buckets.

- **Strengthen.** The critique is right. Add evidence, run an additional analysis, rewrite the storyline to bolster the weakest point. Chapter 3's pre-wiring may need a new signal added. The eventual SCQA (Chapter 2) incorporates a sharper confidence qualifier or a tighter Complication.
- **Yield.** The critique is right *and* unfixable this engagement. The hypothesis has to be revised — scope narrowed, confidence lowered, counter-hypothesis incorporated as a scenario, recommendation changed. This is a real update, not a cosmetic one. The pre-wiring memo is revised; the governing thought is revised; the issue tree may need reshaping (Chapter 1).
- **Document.** The critique is right-but-known, already in the assumptions log, and already qualified in the storyline. Add the specific critique language to the deliverable's caveats section or risk register. The AI-disclosure norm in [`mod-109`](../mod-109-honest-uncertainty-and-anti-hallucination/) has you record this as an explicit limitation, not a hidden one.

A fourth bucket, used sparingly, is **reject** — the critique is wrong because it rests on a false premise about the client or the evidence. Reject is legitimate but easy to abuse. The honest discipline is: if you reject a critique, write down *why* in a sentence; if you cannot write the sentence, upgrade it from reject to strengthen or document. Rejecting is where confirmation bias sneaks back in.

### Prompt contamination and session hygiene

Two technical failure modes undermine the sceptic prompt:

- **Contamination from the drafting session.** If you run the sceptic prompt in the same session where you drafted the SCQA, the model's previous "help me argue X" turns are in its context window and bias the critique toward hedged agreement. Use a **fresh session** for each sceptic prompt — new chat, no prior context, inputs supplied from scratch.
- **Cross-model agreement.** A single model agreeing with itself is not a check. Where the stakes warrant it (central hypotheses, partner-review recommendations), run the four sceptic prompts across **≥ 2 independent model providers** (Anthropic Claude, OpenAI GPT, Google Gemini). Agreement across providers on a critique is a stronger signal than a single-provider verdict. Disagreement is itself informative — one model is picking up something the other is missing; the consultant decides which critique to honour.

For engagements under confidentiality constraints, the cross-model check has to respect the DPA posture ([`mod-108`](../mod-108-client-side-ai-policy-and-vendor-selection/)) — not every vendor is in scope for client-confidential data. In that case, either run the sceptic prompt on a de-identified version of the inputs or run it only on the in-scope vendor and accept the single-provider limitation.

### When the sceptic surfaces something you had not considered

The highest-value outcome of a sceptic prompt is a critique whose shape *you did not anticipate at all*. It happens — the model, trained on a wider distribution of similar problems than any individual consultant has worked through, occasionally surfaces a failure mode that is genuinely new to you. The temptation is to minimise it (*"we'd have caught that in the review"*) or over-react to it (*"we need to rebuild the tree"*). Neither is right. The disciplined move is:

1. **Verify the critique.** Is the underlying evidence real? Does the chain of reasoning hold? If the sceptic hallucinated a fact to anchor the critique — this does happen — the critique is empty and the right move is to tighten the prompt's evidence block and re-run.
2. **Re-run the Chapter 3 pre-wiring on the new concern.** If the critique is a counter-hypothesis you had not pre-wired, pre-wire it now. Does the analytic plan discriminate? If not, the plan needs a new analysis or the recommendation needs a scenario.
3. **Walk it to the partner.** A genuine novel disconfirming line is partner-level news. Do not sit on it. The engagement partner would rather see it from you three weeks out than from the client at the steering committee.

### The sceptic prompt as a reusable artifact

The output of the sceptic prompt — the ranked critiques, the triage decisions, the resulting changes — is an artifact in its own right. Keep it in the engagement workspace next to the pre-wiring memo. On a 10–16 week engagement, you will run the sceptic at least three times (early, mid-engagement, pre-partner-review); the cumulative artifact is a map of how your hypothesis matured. The pattern of strengthen / yield / document / reject decisions is an audit trail for the honest-disclosure norm — [`mod-109`](../mod-109-honest-uncertainty-and-anti-hallucination/) picks this up as the engagement-team sign-off chain.

### Where this connects

- **Chapter 1 (issue trees).** Counter-hypotheses surfaced by the sceptic may require a branch to be added to the tree or a sibling to be re-cut.
- **Chapter 2 (SCQA).** Strengthen-bucket critiques tighten the Complication; yield-bucket critiques shift the Answer sentence; document-bucket critiques land in the caveats line.
- **Chapter 3 (pre-wiring).** The sceptic reads the pre-wiring; new counter-hypotheses require new pre-wiring.
- **Chapter 5 (daily cadence).** The sceptic prompt is specifically the mid-engagement and pre-partner-review ritual.
- **[`mod-106`](../mod-106-ai-augmented-deliverable-craft/).** The hostile-reviewer prompt is the pre-flight check before partner review.
- **[`mod-109`](../mod-109-honest-uncertainty-and-anti-hallucination/).** The sceptic prompt output is part of the engagement-team sign-off chain.

## Example: running the sceptic on the merchandising-AI hypothesis

Return to the pre-wired hypothesis from Chapter 3. One week into the analysis phase: the back-test is running, three of six interviews are done, the research sweep is partial.

**Fresh session. Inputs block:** the H sentence, the H+ / H− / H' lists, the five load-bearing findings so far (two interview quotes with provenance; the preliminary back-test MAPE delta; a named master-data owner confirmation; a peer-case summary).

**Run prompt A (pre-mortem) with Claude.** The sceptic narrates a failure story (abbreviated): *"Six months in, the pilot's forecast quality has not reached the back-test levels because the back-test used a cleaner slice of top-SKUs than the pilot's production system can source live; the master-data owner delivered a partial reconciliation, not the full one; one director quietly reverted to the manual forecast for the two biggest categories; the CFO cites the stalled pilot as evidence AI does not work here. The critical weak points are (1) the back-test / production data gap, which we have not verified; (2) the master-data owner's commitment is personal, not organisational, and does not survive their reassignment; (3) the director-level adoption risk is in no signal list."* Ranked critiques: back-test / production gap (severe); owner commitment is personal (medium); adoption risk missing from pre-wiring (medium).

**Run prompt B (counter-hypothesis) with GPT.** The sceptic lists five H' alternatives (abbreviated): (1) master-data blocks it (already in pre-wiring); (2) directors reject AI for status / autonomy reasons unrelated to data quality (new); (3) the forecast-miss is upstream — a bad promotional planning process rather than a model-tractable gap; (4) peer benchmarks were cherry-picked by vendors; (5) the client's inventory economics mean a 2% forecast improvement does not translate to a 2% cost reduction (unit economics are different). Points (2), (3), and (5) are new H' framings.

**Run prompt C (hostile reviewer — client CFO) with Gemini.** The sceptic, playing the CFO (abbreviated): *"Three questions the team is least prepared for: (1) if the back-test MAPE improvement is real, what is the dollar translation on my P&L, and can you walk me from forecast accuracy to inventory days to cash? (2) The vendor references you cite — are those retailers still using the vendor? Vendor-case studies are a selection bias of the clients who stayed. (3) If I approve this pilot, what specifically breaks if the master-data reconciliation slips by three months, which it will."*

**Run prompt D (outside-view) with Claude.** The sceptic on base rates (abbreviated): *"In the reference class of mid-market retailer AI-forecasting pilots at 1-5x your client's scale, the published outcomes cluster bimodally: ~40% report 1-3% inventory savings on time; ~35% stall or quietly fail with the stated reason being data-quality; the remainder are too early to call. The modal failure cause in the reference class is organisational — forecasting adoption at the merchandising-director level, not the model's quality."*

**Triage (merged across four prompts):**

- *Strengthen.* The back-test / production-data-gap concern (A) — add an explicit back-test design that uses the production slice, not a cleaner subset. Costs an extra analyst-day; straightforward. The CFO's dollar-translation question (C#1) — add a short exhibit walking from MAPE → inventory days → working capital; one afternoon's work.
- *Yield.* The outside-view bimodal base rate (D) — the recommendation's confidence qualifier in the SCQA (Chapter 2) drops from "will produce ≥ 2% inventory-cost reduction" to "has a plausible path to 1-3% inventory-cost reduction, contingent on the master-data reconciliation landing on calendar and the merchandising-director adoption working." This is an honest update, not a hedge. The pre-wiring memo is revised with the new qualifier; the governing thought is revised; the SCQA Answer is rewritten.
- *Document.* The director-level adoption risk (A, D) — add a signal to the pre-wiring (H+#7: ≥ 4 of 6 directors have a named adoption plan in the pilot charter; H−#7: director-level adoption not addressed in pilot design). Flag in the deliverable's risk register.
- *Reject.* The vendor-selection-bias concern (C#2) — on reflection, the two shortlisted vendors' references were arrived at through an independent reference check with named ex-customers, not vendor-provided case studies. Document the methodology in a footnote and reject the critique. Write the sentence.

Four prompts, 15 minutes of model time, two hours of triage. The engagement changes shape: one new analysis commissioned (back-test on production slice), one new exhibit drafted (MAPE-to-P&L), one new signal in the pre-wiring (director adoption), and the SCQA Answer rewrites toward honest range language. All of this happens before the mid-engagement partner review — which is the point.

## Summary

- The model's default posture is agreement. Instruction-following, completion pressure, and bounded framing all push it there. The sceptic prompt deliberately flips the default.
- Four sceptic-prompt shapes, in parallel: pre-mortem, counter-hypothesis generator, hostile reviewer (named role), outside-view / reference-class. Together they surface more disconfirming surface area than any single prompt.
- Feed the sceptic three input blocks: hypothesis verbatim, the pre-wiring H+ / H− / H' lists from Chapter 3, evidence-so-far with provenance. Constrain the output to be specific, evidence-grounded, flag missing evidence, and ranked by severity.
- Triage every critique into one of four buckets: strengthen, yield, document, reject. Rejects require a written sentence justifying the rejection; without it, upgrade.
- Session hygiene matters: fresh sessions per sceptic prompt; cross-model runs where DPA posture permits.
- The sceptic-prompt output is a persistent artifact that lives next to the pre-wiring memo; it is part of the engagement-team sign-off chain in [`mod-109`](../mod-109-honest-uncertainty-and-anti-hallucination/).
- Run the sceptic at least three times across the analysis phase — early, mid-engagement, pre-partner-review. Chapter 5 is the cadence.
