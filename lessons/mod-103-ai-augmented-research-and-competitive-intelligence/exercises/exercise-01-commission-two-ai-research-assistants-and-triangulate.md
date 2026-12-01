# Exercise 01 — Commission Two AI Research Assistants and Triangulate

**Estimated effort:** 3 hours.

## Objective

Operate the Chapter 1 commissioning discipline end-to-end on a single scoped research question: write the research brief; craft a reusable scoped-claim prompt (Shape A) or widening-sweep prompt (Shape C); run the prompt through **two independent** AI research assistants; compare the outputs *on the source side* (not just the summary side); and produce a triangulated candidate claim with a flagged verification list ready for Exercise 02. The target output is a one-page triangulation memo — short prose with a sources-comparison table — and the workpaper artifacts (research brief, prompt file, two raw outputs, run log entries) that the engagement partner could audit.

The point of the exercise is not to produce a verified answer. It is to practise the *commissioning* move: handing a scoped job to two tools such that the audit trail is intact *before* verification begins. The verification loop is the next exercise.

## Prerequisites

- [Chapter 1](../01-commissioning-the-ai-research-assistant-stack.md) of this module.
- Access to at least **two independent** AI research assistants with web-retrieval behaviour. Independent here means different provider *or* different retrieval stack. Reliable pairs: Perplexity Deep Research + Gemini Deep Research; Perplexity + Claude Research; Gemini + Claude. Two Perplexity runs with different prompts do not qualify.
- A concrete research question. Pick from (in order of preference):
  - *(a)* a research question you have tied to a branch of an issue tree from [Exercise 01 of mod-102](../../mod-102-hypothesis-driven-consulting-with-ai-copilots/exercises/exercise-01-issue-tree-with-ai-generated-candidate-branches.md);
  - *(b)* a question drawn from a `projects/` outline in this track;
  - *(c)* a sector-realistic question you build from scratch, using one of the three archetypes in [`mod-101/01`](../../mod-101-role-ladder-and-engagement-contract/01-level-30-scope-and-the-ladder-around-you.md).
- A workpaper repo or folder where you can keep `research-brief.md`, `prompts/`, `runs/`, and a short `triangulation-memo.md`.

## Steps

1. **Write the research brief.** One page, no more. Name the specific claim the research is meant to establish or refine (written as the sentence it would appear as in a deliverable, with numbers blanked if that is what we are finding); the audience of record; the acceptable source types (regulator filings, audited financials, peer-reviewed research, reputable trade press — rank them); the verification depth you expect (anticipate the Chapter 3 risk category even without running the register yet); and the explicit statement that two independent tools will be commissioned and triangulated before anything reaches verification. Save as `research-brief.md`.
2. **Choose the prompt shape.** If the research is about a specific factual question, use Shape A (scoped-claim research prompt). If the research is about *who* / *what entities* are in play (a landscape widening), use Shape C (widening-sweep prompt). Do not mix shapes in one prompt; run separate prompts if you need both.
3. **Craft the prompt.** Populate the four-part skeleton from Chapter 1 — role / context / task / constraints — with specifics from the brief. The prompt is *one artifact* that you will run through both tools unchanged (except for tool-idiosyncratic wrappers). Save as `prompts/{slug}.md`.
4. **Pick the tool pair.** Pick two independent tools by the Chapter 1 routing rule. Record the pair and the reason in `research-brief.md` (why these two for this question).
5. **Run Tool 1.** Paste the prompt into the first tool (web UI is fine; API also fine). Save the raw output verbatim to `runs/{tool}-{YYYY-MM-DD-HHMM}.md`. Capture the model / version in the run metadata where surfaced; capture the tool name + subscription tier + date if not.
6. **Run Tool 2.** Open a fresh session in the second tool. Paste the *same* prompt. Save the raw output to `runs/{tool}-{YYYY-MM-DD-HHMM}.md`. Do not edit the prompt between runs — if you find a flaw in the prompt mid-way, iterate the prompt, start over, and treat the earlier runs as throwaways in the log.
7. **Compare on the source side.** Produce a sources-comparison table — not a prose summary — with one row per *specific factual claim* that appears in either output. Columns: *claim as stated by Tool 1*, *claim as stated by Tool 2*, *source cited by Tool 1*, *source cited by Tool 2*, *agree / disagree on the claim*, *same-source / different-source / one-sided*. Where one tool asserts something the other does not, mark *one-sided*; do not dismiss.
8. **Classify each row.** For each row, assign one of: *triangulated with distinct primary sources* (strong candidate for Exercise 02 verification); *triangulated on the same upstream source* (flag — needs source-side verification regardless); *disagree, scope-adjustable* (reshape prompt or targeted re-run on one tool); *disagree, substance* (needs primary-source adjudication); *one-sided* (treat as a lead, not a fact); *suspected fabrication* (fabricated-shape citation, unresolvable URL, or implausible specificity).
9. **Write the triangulation memo.** Half-to-one page. State the research question; name the tools and prompt used; summarise the agreement / disagreement patterns at the level of categories (not every row); name the 3-5 claims you now take forward to verification (and why those); name the 1-2 claims you have dropped already as fabrication-shaped (and why); explicitly state the status is *triangulated, not yet verified*.
10. **Log each run.** Add a Chapter 5 shape log entry per run to a `research-log.md` draft — this seeds the Exercise 03 and Exercise 04 artifacts and will be your single-point audit trail.

## Starter guidance

- The hardest step is (7). The temptation is to summarise what each report said and move on; the point is to compare *claim by claim*, not report by report. If a report's prose paragraph makes three factual assertions, you get three rows, each with its own source line and its own agree / disagree verdict.
- If Tool 1 produces 15 claims and Tool 2 produces 20, do not try to merge into a single ordered list. The table carries claim-by-claim; one-sided rows are fine.
- When a source URL "looks right" — correct-shape citation, right publication, right-era date — but the two tools cite the *same* URL for a contested figure, the correct response is *not* confidence. It is suspicion. The "two-report, one-source" pattern from Chapter 2 is exactly the trap the exercise exists to surface.
- Tools occasionally refuse or truncate for long research queries. Do not reshape the prompt to appease the refusal; keep the prompt as written and note the behaviour in the run log. If a tool cannot execute the research, that is itself a signal about the tool's current fit for the task.
- If both tools produce heavily vendor-advocacy sources only, do not promote those into the triangulation candidates. Note the thin public evidence base in the memo and plan to route the claim to interviews or a client-data-room read in a downstream exercise.
- Keep all raw outputs verbatim; do not clean them up. A partner spot-audit depends on seeing what the model actually produced, not a polished version.

## Acceptance criteria

The deliverables are complete when:

- `research-brief.md` exists, states the specific claim-as-it-would-appear-in-the-deliverable, the audience, the acceptable source types ranked, the anticipated verification depth, and the chosen tool pair with the reason for the pair.
- One prompt file exists in `prompts/`, following a Chapter 1 shape (A or C) with the four-part structure (role / context / task / constraints) and explicit negative constraints.
- Two raw output files exist in `runs/`, one per tool, verbatim, with run metadata (tool, model / version if surfaced, subscription tier, date-time).
- A sources-comparison table exists in `triangulation-memo.md` with one row per specific factual claim and the six listed columns filled.
- Each row has a Step 8 classification applied.
- `triangulation-memo.md` is ≤ 1 page, names 3-5 candidate claims for verification and 1-2 claims already dropped as fabrication-shaped, and explicitly flags that these are *triangulated, not yet verified*.
- `research-log.md` has a draft entry per run following the Chapter 5 schema (Entry ID, claim, tied branch, risk category, tool run metadata, triangulation result, disposition pending verification).
- No claim has been paraphrased from an AI report into the memo as if it were established — every claim in the memo is annotated with its triangulation status.

## Stretch goals

- **Rerun the same prompt in a third independent tool.** Add a *corroboration column* to the sources-comparison table. Note whether the third tool shifts your Step 8 classifications; patterns where two tools agree and a third disagrees are often where primary-source adjudication is cheapest and most informative.
- **Diff the two tool outputs for source-set overlap, not just claim overlap.** Which domains did each tool draw from (regulator sites, trade press outlets, analyst-firm reports, vendor sites)? A tool that drew 80% from vendor-aligned sources on this question is behaving differently from one that drew 80% from regulator / earnings sources; note the behaviour in the log for future routing decisions.
- **Carry an engagement-neighbour sanity check.** Walk the triangulation memo past a peer (another consultant, analyst, or partner). Capture which of your Step 8 classifications they would tighten or loosen. Note whether the correction came from (a) sector knowledge that the model did not have, (b) a prompt-engineering move you missed, or (c) a tool-provider idiosyncrasy you did not know about.
- **Save everything.** The research brief, prompt, raw outputs, memo, and log are consumed by Exercises 02 (verification loop), 03 (risk register — the categories you flagged inform the register), and 04 (if your question was a landscape sweep, the memo seeds the pruning work). Keeping these versioned pays off across the whole module.
