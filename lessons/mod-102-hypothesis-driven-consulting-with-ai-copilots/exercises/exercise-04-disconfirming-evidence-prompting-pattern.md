# Exercise 04 — Disconfirming-Evidence Prompting Pattern

**Estimated effort:** 3 hours.

## Objective

Run a central engagement hypothesis through the **four sceptic prompts** from Chapter 4 — pre-mortem, counter-hypothesis generator, hostile reviewer (named role), and outside-view / reference-class — triage the merged output into *strengthen / yield / document / reject* buckets, and rewrite the affected engagement artifacts (SCQA Answer, pre-wiring memo, issue tree, risk register) based on the triage. The goal is to leave the exercise with a hypothesis that has survived an honest adversarial read, an artifact trail that shows exactly what moved and why, and a sceptic-prompt output filed as a persistent engagement artifact that feeds [`mod-109`](../../mod-109-honest-uncertainty-and-anti-hallucination/)'s sign-off chain.

## Prerequisites

- Chapter 4 of this module.
- Exercise 03 (pre-wiring memo) strongly recommended — the sceptic prompt bites harder when the pre-wiring H+ / H− / H' lists are among its inputs. If you have not done Exercise 03, hand-build a minimal pre-wiring (hypothesis, counter-hypothesis, 3–5 signals each) as a prerequisite.
- Exercise 02 (SCQA) strongly recommended — the sceptic's output is wired back into the SCQA Answer and Complication. Hand-build an SCQA opener if you have not done Exercise 02.
- Access to at least one AI co-pilot. The exercise calls for **fresh sessions** for each sceptic prompt — four fresh conversations, not four turns in one session. Cross-model is a stretch goal; single-provider is baseline.
- If the engagement is under a confidentiality posture that restricts provider use ([`mod-108`](../../mod-108-client-side-ai-policy-and-vendor-selection/)), either de-identify inputs enough to run on an in-scope provider, or run only on the approved provider and note the single-provider limitation in the output artifact.

## Steps

1. **Assemble the sceptic input block.** One file (`sceptic-input.md`) with three sections:
   - *Hypothesis verbatim.* One sentence as it would land in the SCQA Answer.
   - *Pre-wiring summary.* H, H', and the H+ / H− / H' signal lists from Exercise 03 (or minimal hand-built version).
   - *Evidence so far.* 5–10 load-bearing findings with provenance (interview quote with transcript line reference, verified number with source, research triangulation with ≥ 2 independent tools cited). Each finding is a sentence; the provenance is a short citation.
   - *Audience and stakes.* 2–3 lines: who reads the eventual deliverable, what decision rides on it, what happens if the recommendation is wrong.
2. **Run Prompt A — pre-mortem — in a fresh session.** Prompt: *"Assume it is six months from the engagement close and the recommendation has visibly failed at the client. What is the most likely story for how it failed? Walk through the specific evidence, interviewee, number, or assumption that turned out to be wrong, and the chain from there to the failure."* Attach `sceptic-input.md` as the inputs. Add the Chapter 4 constraints block (specificity, cite evidence, flag missing-evidence gaps, rank by severity). Save output as `sceptic-A-premortem.md`.
3. **Run Prompt B — counter-hypothesis generator — in a fresh session.** Prompt: *"Our working hypothesis is H. List 5 alternative hypotheses H' that would explain the same observed evidence equally well or better. For each, name the single piece of evidence that would most strongly distinguish H from H', and whether that evidence is in our analytic plan."* Attach inputs; same constraints. Save as `sceptic-B-counter.md`.
4. **Run Prompt C — hostile reviewer — in a fresh session.** Specify a concrete named-role reviewer: the client's CFO, a partner at a competing firm the client is likely to consult for a second opinion, the AIGP-certified governance partner at the client, or the engagement partner at your firm. Prompt: *"You are {named role}. Read this storyline and this evidence, and write the three questions you would ask that the engagement team is least prepared to answer. For each question, name why the team is unprepared and what evidence would be needed to answer it well."* Attach inputs. Save as `sceptic-C-hostile.md`.
5. **Run Prompt D — outside-view / reference-class — in a fresh session.** Prompt: *"Set aside the specifics of this client. From the reference class of similar engagements / recommendations / decisions in the industry, what is the base-rate outcome? What percentage of recommendations shaped like ours succeed, fail, or stall? What are the usual failure modes in the reference class, regardless of this client's specifics?"* Attach inputs. Save as `sceptic-D-outside.md`.
6. **Merge and deduplicate.** Pull all critiques from the four outputs into a single table (`sceptic-triage.md`). Columns: *Critique* (one-sentence summary); *Prompt source* (A/B/C/D, possibly multiple); *Target artifact* (SCQA / pre-wiring / tree / risk register / analytic plan); *Severity* (high/medium/low, from the model's own ranking); *My notes*. Deduplicate critiques that appear across prompts into one row with multiple source flags — the cross-prompt duplicates are usually the load-bearing ones.
7. **Triage into four buckets.** For every row, assign one of: *strengthen* (critique is right and fixable); *yield* (critique is right and unfixable this engagement; recommendation must revise); *document* (critique is right-but-known; already in the assumptions log; add to deliverable caveats); *reject* (critique is wrong because it rests on a false premise). Add a one-sentence justification for every row — especially for rejects. If you cannot write the sentence for a reject, upgrade to strengthen or document. The sentence is what distinguishes triage from refusal.
8. **Verify any hallucinated grounding.** For critiques that depend on specific facts (numbers, names, cases), check the model did not invent them. If it did, note the hallucination in the triage row and treat it as evidence to tighten the input block (more provenance, more primary sourcing) and re-run the affected prompt.
9. **Act on the triage.** For every *strengthen*, *yield*, and *document* row, update the affected artifact:
   - *Strengthen* → add the needed evidence or analysis; update the pre-wiring with a new signal; tighten the SCQA Complication.
   - *Yield* → revise the governing thought; rewrite the SCQA Answer with the new confidence / scope language (loop back through Exercise 02's rewrite passes); update the pre-wiring with the new scoping; mark the issue-tree branches that change.
   - *Document* → add the specific critique language to the deliverable's caveats section or risk register; note the limitation honestly in the SCQA qualifier.
   Record every artifact update in `sceptic-updates.md`.
10. **Produce the sceptic-prompt artifact.** One file for the engagement workspace. Contains:
    - Pointer to `sceptic-input.md`, `sceptic-A/B/C/D-*.md`, `sceptic-triage.md`, `sceptic-updates.md`.
    - A one-paragraph summary: date; the hypothesis; the three largest critiques and their disposition; the resulting changes to the SCQA, pre-wiring, or tree. This paragraph is what the partner reads at the next weekly beat.
    - A 2–3-sentence note on what the sceptic *missed* — the things you expect a real hostile reader to still raise that the model did not. This is where your judgement goes on top of the model's.

## Starter guidance

- Fresh sessions matter. Running the four prompts as four turns in one chat contaminates the critique (the model's earlier agreement colours its later scepticism). The time cost of opening four new chats is 30 seconds; the quality cost of not doing it is significant.
- The hostile-reviewer prompt is only as sharp as the specificity of the named role. "A critical reviewer" gets you generic critique; "the CFO who approved the last three strategy pilots that stalled, is reading this at 7 am before a steering" gets you critique in that CFO's idiom.
- The outside-view prompt will sometimes refuse to give you a base rate ("I don't have reliable statistics on this"). The recovery is to narrow the reference class ("the reference class of mid-market retailer AI-forecasting pilots in 2023–2025 that had published outcomes") and to ask for *qualitative* base-rate framing where quantitative is not available ("What proportion of cases in this class reported X vs Y?").
- The *reject* bucket is the one where confirmation bias sneaks back in. The rule — *if you cannot write the justification sentence, upgrade* — is the safeguard. Honour it.
- If the critiques that survive triage revise the SCQA Answer materially (yield-bucket), loop back through Exercise 02's rewrite passes before considering this exercise complete. The sceptic's job is to force the rewrite; the rewrite is where honesty lands.
- If your recommendation emerges from this exercise with *no* yields and *no* strengthens, the sceptic prompts did not do their job — tighten the input block (give it more evidence; include the pre-wiring; name a sharper hostile reviewer) and re-run. A recommendation that survives without a scratch is more often under-tested than brilliant.

## Acceptance criteria

The deliverables are complete when:

- `sceptic-input.md` has hypothesis verbatim, pre-wiring summary with the three signal lists, 5–10 evidence items with provenance, and audience / stakes.
- Four sceptic-prompt outputs exist (`sceptic-A-premortem.md`, `sceptic-B-counter.md`, `sceptic-C-hostile.md`, `sceptic-D-outside.md`), each from a **fresh session**, with Chapter 4's specificity / citation / ranking constraints applied.
- The hostile-reviewer prompt names a specific, named-role reviewer (not "a critical reviewer").
- `sceptic-triage.md` merges all critiques into one table with prompt source (deduplicated), target artifact, severity, and a one-sentence disposition — including justifications for every *reject*.
- Any hallucinated-fact critique is flagged, and the affected input block is tightened or the prompt re-run.
- `sceptic-updates.md` names every artifact changed: SCQA, pre-wiring, issue tree, risk register, analytic plan — with before/after snippets.
- The sceptic-prompt artifact file is written and includes the one-paragraph partner summary, the file pointers, and a 2–3-sentence note on what the sceptic missed.
- At least one yield or two strengthens emerged from the exercise (a hypothesis that survives without any change is more likely under-tested than brilliant — tighten and re-run).
- If the yield(s) revised the SCQA Answer, the rewrite loop from Exercise 02 has been re-run and the updated SCQA is in the workspace.

## Stretch goals

- Run all four prompts across **two independent providers** (Claude and GPT, or Claude and Gemini). Record agreements (critiques both providers raised — the load-bearing ones) and disagreements (critiques only one provider raised — potentially novel surface or provider-specific bias). Save as `sceptic-provider-diff.md`.
- Run Prompt C (hostile reviewer) three times with three different named roles — e.g., the client's CFO, the AIGP-certified governance partner, and the competing-firm partner the client is likely to consult. Compare the three outputs; some critiques are role-specific, some are universal. The pattern itself is partner-briefing material.
- If your engagement has a human sceptic available — a partner, a peer from a different practice, the engagement's AI-risk engineer — walk the surviving hypothesis past them and compare their critique to the model's. Note (a) critiques the human raised that the model missed, (b) critiques the model raised that the human missed, (c) critiques both raised (the load-bearing ones). This diff is one of the most honest reads of where AI-sceptic prompts help and where they do not — it is the Dell'Acqua jagged-frontier evidence in your own practice.
- Pair with Chapter 5's daily cadence: install the sceptic-prompt output as the standing pre-weekly-partner-review artifact. Target: a sceptic run on every central hypothesis before every weekly partner beat, and a mid-engagement full-four-prompt run before the mid-engagement partner review.
