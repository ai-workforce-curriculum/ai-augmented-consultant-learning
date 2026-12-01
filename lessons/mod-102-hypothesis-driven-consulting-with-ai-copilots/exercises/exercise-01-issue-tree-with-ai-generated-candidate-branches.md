# Exercise 01 — Issue Tree with AI-Generated Candidate Branches

**Estimated effort:** 3 hours.

## Objective

Build a **MECE issue tree** for a real-shape engagement question using the widen-prune-structure loop from Chapter 1. Operate the AI co-pilot as a *widening instrument* (candidate branches across different framing traditions) while you — the consultant — carry the governing thought, prune to the tree you will actually work, and run the ME and CE tests explicitly. The output is the tree, a written pre-widen governing thought, a widen-pass log, a prune-pass log with the three-question check applied to every candidate, and a CE-loop critique using the model-as-sceptic pattern. The goal is to leave the exercise with a one-page tree a partner could sign off on and a workpaper trail that shows *how* the tree got there.

## Prerequisites

- Chapter 1 of this module.
- Chapter 2 of [`mod-101`](../../mod-101-role-ladder-and-engagement-contract/02-the-operating-contract-classical-canon-plus-ai-augmented-specifics.md) for the classical-canon anchoring (Minto, Rasiel, Cosentino).
- Minto, *The Pyramid Principle* (or a working familiarity with SCQA / MECE / pyramid vocabulary).
- Access to at least one AI co-pilot (Claude, ChatGPT, Gemini — any frontier chat model). If the client-confidential posture requires a specific vendor, use that one and de-identify inputs.
- A concrete engagement question. Pick from (in order of preference):
  - *(a)* a diagnostic question you are currently working or have recently finished;
  - *(b)* a diagnostic question from one of the three outlines in [`projects/`](../../../projects/) in this track;
  - *(c)* a diagnostic question you build from scratch, scoped to one of the three sector archetypes in [`mod-101/01`](../../mod-101-role-ladder-and-engagement-contract/01-level-30-scope-and-the-ladder-around-you.md) (mid-market retailer, PE portfolio company, Fortune 2000 sponsor).

## Steps

1. **State the root question and governing thought.** Write the root question verbatim (if (a), use the actual client phrasing; if (b)/(c), draft it as the client would ask). In a *separate* one-sentence note, write your current best governing thought — the recommendation you would make if forced to answer now with the evidence in hand. This note stays in your workpapers and is **not** given to the AI co-pilot.
2. **Context block.** Draft the four-part context block from Chapter 1 that the widen-pass prompt will use: client sector / size / business model; the engagement's one-line charter; the root question verbatim; the negative constraints (no pre-structuring, no use of your hypothesis, flag unverifiable data dependencies). Save this as `widen-prompt.md` in your workpapers.
3. **Run the widen pass.** Prompt the AI co-pilot with the `widen-prompt.md` context, asking for 10 candidate branches from *at least five distinct framing traditions* (profit / economics tree, capability tree, market-structure tree, stakeholder-decision tree, operations tree, regulatory tree, timing-sequencing tree — pick ≥ 5 so the mix is forced). For each branch, require the model to produce a one-line *why* (load-bearing because X, under the assumption Y) and a flag for branches that depend on data you cannot plausibly verify in this engagement. Save the model's full output as `widen-pass-output.md`.
4. **Re-run the widen pass with a second framing bias.** Open a fresh session and run the same prompt but explicitly shift the mix — if your first run leaned profit / capability / market, ask the second for stakeholder-decision / regulatory / timing. The purpose is not to get two identical trees; it is to surface framing-tradition branches a single widening missed. Save as `widen-pass-output-2.md`. Merge the two into a combined candidate list of 12–20 branches.
5. **Prune pass.** Apply the Chapter 1 three questions to every candidate branch:
   - *Governing-thought relevance* — would investigation of this branch change your view of the root question?
   - *ME against retained branches* — does this overlap more than ~10% with another retained branch?
   - *Testable-leaf reachability* — can you imagine the analyses (interviews / numbers / research) that would answer it within the engagement's time and budget?
   Produce a written log (`prune-log.md`) with a two- to three-sentence verdict per candidate: *retain / park / drop*, with the reason. Retain 3–5 top-level branches.
6. **Structure pass with CE loop.** For each retained branch, produce 2–4 children (leaves) that are testable sub-questions. Then run the Chapter 1 CE-loop sceptic prompt against the retained tree: paste the tree and the root question into a fresh session and ask *"what load-bearing branches are missing from this tree that a thoughtful outside reviewer would flag?"*. Save the model's output as `ce-loop-output.md`. For each gap the model raises, decide: *add branch* / *fold into an existing branch* / *document as out-of-scope with implication* (with the sentence reasoning).
7. **Name the client-specific landmines.** Independent of the model, write down 2–4 specific things that *always* come up on a client of this shape and would embarrass the engagement if they were not in the tree (regulatory posture, FX exposure, named board concerns, in-flight legal matters). Reconcile against the tree and add missing branches explicitly.
8. **Produce the final tree (one page).** Final root question at the top; 3–5 top-level branches with their one-line *why*; 2–4 leaves per branch with the analysis that would test each; any cross-cutting dimension (e.g., risk) as a column rather than a branch; the assumption log entries where leaves are untestable this engagement. Keep the tree legible to a partner who has not seen your workpapers — orient in two minutes.
9. **Write the one-paragraph rationale.** Under the tree, write a ~150-word note that (a) states the governing thought, (b) names the two framing traditions that were most load-bearing in widening, (c) names the two largest CE gaps the sceptic-pass surfaced and how you closed them, (d) names any branch you deliberately parked and why.

## Starter guidance

- The hardest bit is (5). The common failure is retaining branches because they are *interesting* rather than because they are *governing-thought relevant*. Keep your pre-widen governing-thought note open while you prune; for every retained branch, you should be able to say in one sentence why its result changes your view.
- When the widen pass produces a branch that looks right but whose *why* reads like a tautology ("this is important because it matters to the outcome"), tighten it. A good *why* is of the form "this branch is load-bearing because *of a specific causal mechanism*, under the assumption *that a specific condition holds*."
- The CE-loop sceptic prompt works best when the fresh session has zero prior context. Do not re-use the drafting session.
- For root questions that are quantitative (driver trees), the Chapter 1 pattern still holds, but the children should decompose via a named identity (e.g., `Revenue = Units × Price`) rather than by topic. Mark each leaf with the data source and the quantity it will produce; [`mod-105`](../../mod-105-ai-augmented-quantitative-analysis-and-modelling/) picks up the number-verification work.
- If you cannot credibly produce a client-shaped context block (option (c)), lift one from a [`projects/`](../../../projects/) outline rather than inventing — the sharper the context, the less generic the candidate branches.

## Acceptance criteria

The deliverables are complete when:

- The root question and the pre-widen governing-thought note are written and the governing thought was NOT included in either widen prompt.
- Two widen-pass outputs exist (two framing biases), each requesting ≥ 10 candidates from ≥ 5 framing traditions, with per-branch *why* and data-verifiability flags.
- The prune-log file contains a *retain / park / drop* verdict with reason for every candidate across both widen passes.
- The retained tree has 3–5 top-level branches and 2–4 testable leaves each; every retained branch has a one-line *why* and every leaf names the analysis that would test it.
- A CE-loop sceptic output is run against the retained tree in a fresh session; every gap the model surfaced has a documented disposition (add / fold / out-of-scope with implication).
- Client-specific landmines are listed explicitly (2–4) and reconciled against the tree.
- The final tree fits on one page and is legible to a partner who has not seen your workpapers.
- The one-paragraph rationale beneath the tree names the governing thought, the two load-bearing framing traditions, the two largest CE gaps and how they closed, and the parked branches.
- Any branch whose leaves are untestable this engagement is explicitly moved to the assumption log, with the implication for confidence in the eventual SCQA Answer (Chapter 2).

## Stretch goals

- Run the widen pass across **two independent model providers** (e.g., Claude + GPT, or Claude + Gemini). Compare the candidate branches; note which framing traditions each provider favoured and whether cross-provider diversity surfaced branches a single provider missed. Record the diff in `widen-pass-diff.md`.
- Walk the final tree past an actual engagement neighbour — the analyst, the partner, or a sibling consultant — and capture the one branch they would have cut or added that you missed. Note whether the correction came from (a) client-specific knowledge you could not transfer to the model or (b) a MECE failure you should have caught.
- For a driver-tree variant, pair the output of this exercise with the number-verification discipline in [`mod-105`](../../mod-105-ai-augmented-quantitative-analysis-and-modelling/) — identify, for each leaf, whether the quantity will be commissioned from an analyst with AI-generated code, from a research sweep, or from a direct client extract.
- Save the final tree and the full set of workpapers (`widen-prompt.md`, both `widen-pass-output*.md`, `prune-log.md`, `ce-loop-output.md`) in your engagement workspace. The daily cadence in Chapter 5 and the pre-wiring in Chapter 3 both consume this artifact as input; keeping it versioned will pay off across exercises 02–04.
