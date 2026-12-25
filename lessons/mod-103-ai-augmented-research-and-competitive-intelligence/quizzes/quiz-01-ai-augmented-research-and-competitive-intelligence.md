# Quiz 01 — AI-Augmented Desktop Research and Competitive Intelligence

Ten multiple-choice questions covering Chapters 1–5 of `mod-103`. Each question tests understanding of the frame the chapter sets up, not recall of its phrasing. Answers and short explanations are at the bottom.

---

## Questions

**1. You are about to establish a load-bearing market-size figure for a client deck. You run the scoped-claim prompt through Perplexity Deep Research and get a cited answer in two minutes. A junior on the team suggests rerunning the same prompt through a second Perplexity session with a slightly different wording as the "triangulation step." By Chapter 1's account, what is specifically wrong with that plan, and what would count as a real triangulation?**

- A. Nothing is wrong — two Perplexity runs with different prompts are a valid triangulation because the prompts differ. A real triangulation only requires varied prompts.
- B. Two Perplexity runs are not independent — same retrieval stack, same model family, same training distribution, so they share failure modes; the triangulation bar is a different *provider or retrieval stack* (Perplexity + Gemini, Perplexity + Claude, Gemini + Claude, or any of these + NotebookLM / direct read of the source).
- C. The problem is only prompt freshness; the fix is to use an "expert-mode" setting in Perplexity to force fresh retrieval.
- D. Mono-tool is always acceptable for public-web claims; triangulation is only needed for closed-corpus work.

**2. The client's data room contains ~400 PDFs of competitor filings they have gathered for you. You need to answer: *"Which of these competitors have disclosed AI-forecasting investments in their latest filings?"* Chapter 1 gives a first-order routing rule for this kind of question. Which routing is correct, and what is the single defensible "first tool"?**

- A. Public-web assistant first (Perplexity / Gemini / Claude) — they have the broadest retrieval and will find the relevant filings.
- B. Closed-corpus question — NotebookLM (or a bespoke RAG over the same corpus) is the *only* defensible first tool, because public-web assistants cannot see the client's data room; their answers for domain-specific closed-corpus work will be wrong in specific ways. Triangulation is then a second RAG with different indexing, or a direct read of the source PDFs.
- C. Either public-web or closed-corpus works; pick by whichever tool you are most familiar with.
- D. Both must be run and summed; the union is the answer.

**3. Two independent AI reports agree on a specific number ("retailer-wide markdown reduction of 3.2 pp") and attach a URL to the same retailer IR page. You feel good about the triangulation and move toward the deck. By Chapter 2's account, what specific pattern should you be alert to here, and what is the procedural counter?**

- A. Agreement on both the number and the source means verified; the deck sentence can quote the figure directly.
- B. The "two-report, one-source" pattern: both assistants may be anchored on the same training-distribution paraphrase of the source; opening the source may reveal the number is wrong or the scope is different. Every load-bearing fact — even when both reports agree — still gets Step 2 of the verification loop (read the primary source yourself) before entering the deliverable.
- C. The risk is only that the URL is paywalled; if it resolves, the triangulation is complete.
- D. The correct move is to re-prompt a third tool; if a third tool agrees, no primary-source read is required.

**4. A deck's exhibit footnote on an AI-forecasting figure currently reads: *"per Perplexity Deep Research, 2026."* Chapter 2 names five source tiers, with specific guidance on which tiers may appear in a client-facing footnote. Which of the following best captures the chapter's rule and the fix for this footnote?**

- A. Tier-5 (AI paraphrase) is acceptable for low-stakes claims; the footnote is fine for a non-board deliverable.
- B. Tier-5 is *never* acceptable in a client-facing deliverable footnote. The footnote names the primary source the consultant personally read, at the specificity that would let a hostile reviewer open the document and find the passage; the AI tool that helped find the source lives in the research log, not the footnote.
- C. Tier-4 (vendor / advocacy) and tier-5 are interchangeable as long as both are labelled.
- D. AI paraphrases are permitted in footnotes as long as the model name and date are given; the tier hierarchy is advisory.

**5. Chapter 3 names four high-confabulation-risk categories — recent numbers, quotes, private data, and projections — each with a distinct mechanism. A team member wants to run a public-web assistant to produce a point estimate for a *private* competitor's quarterly revenue, then verify the output with a second assistant. By the chapter's account, what is wrong with this plan at the category level?**

- A. Nothing is wrong — two independent assistants triangulating is defensible for any category including private data.
- B. Private-data claims are high-risk because no primary source exists on the public web for the model to retrieve; any "answer" is interpolation or hallucination. The chapter's verification depth is *no-AI source permitted* — the claim is routed off-AI entirely (interview, client data room, analyst-firm report with named non-public methodology, or a direct ask), not verified via a second assistant.
- C. The plan is fine if the second assistant is Claude, which is less prone to private-data confabulation.
- D. Private data is a projection category; the fix is to produce a range rather than a point estimate.

**6. A colleague argues against a per-category risk register: *"If a fact matters, verify it; if it doesn't, don't. Writing a register is ceremony."* Based on Chapter 3's named mechanism for why the register is a *budget* (not just a checklist), which of the following is the sharpest response?**

- A. The register is McKinsey tradition; the ceremony critique is valid in AI-era engagements.
- B. The register is only about auditability for the partner; it does not change how the work is done.
- C. A register without categories either (a) runs the full five-step loop on every fact — defensible but slow, and likely to be skipped under time pressure — or (b) runs no verification — cheap and dangerous. The register's category-plus-depth-plus-tier layout is the allocation of a finite verification budget: full-loop where the confabulation category is high, lighter check where the fact class is stable, no-AI-source where the category is private. Making the allocation explicit is what prevents the uniform-effort fallacy and keeps the dangerous categories covered even under time pressure.
- D. Registers only matter in governance-advisory work; strategy diagnostics should rely on judgement.

**7. You are building a competitive-landscape exhibit. Your first instinct is to prompt Perplexity for "competitors of {client} in {sector}" and paste the resulting list onto a slide. Chapter 4 names three *bands* that do different jobs on the deck and an explicit widen pattern. Which of the following best captures the chapter's design?**

- A. One sweep across all competitors is efficient; separating bands is a presentation choice, not a research choice.
- B. Three bands — *direct competitors*, *adjacent players*, *analogues in other industries* — each have a distinct job (who the client loses business to today; who is one product move away; who faces a structurally similar problem elsewhere) and should be widened as *three separate sweeps*, each with its own Shape C prompt framed for that band, and each triangulated through a second independent tool. Mixing bands on one slide without naming them reads to a sharp C-suite as "the consultant does not understand the question."
- C. The three bands are interchangeable; pick whichever is easiest to populate.
- D. Only direct competitors belong on a landscape exhibit; adjacents and analogues belong in the appendix.

**8. A pruned landscape is ready to plot on a two-axis chart. A sweep output has helpfully suggested "capability maturity" vs. "innovation" as the axes. Chapter 4 is explicit on where axes should come from. What is the chapter's rule, and why?**

- A. Accepting the model's suggested axes is efficient; the model has seen many landscapes and knows the common framings.
- B. Axes are the sharpest editorial move on the slide and should come from the consultant's judgement about *what the client needs to see* — naming a specific strategic tension the client is reasoning about (e.g., buy vs. build, scale vs. specialisation, vertical depth vs. horizontal breadth), with the client's position marked. Generic framings like "capability maturity vs. innovation" with no operational definition read as flattery axes; partners spot them. The model's default 2×2 from the training distribution is almost always the wrong axis for *this* client.
- C. Any pair of axes works provided the entities plot into distinguishable quadrants.
- D. Axes should be inverted from the AI suggestion to avoid distribution bias.

**9. A partner opens the engagement workpaper on Tuesday afternoon and asks: *"How did the sentence on retailer-wide margin lift get to 5–8% in the pre-read?"* By Chapter 5's account, what artifact-and-answer shape is expected, and what is the one-minute audit path?**

- A. The honest answer is the consultant's memory; artifacts are optional provided the consultant can reconstruct the chain conversationally.
- B. The expected path is the research log entry for that claim: prompt → two independent tool runs (with model / version and date) → triangulation result → primary-source read with verbatim excerpt → disposition (AI reports accepted / discarded / re-prompted) → deck sentence with the primary-source footnote → sign-offs. The log is the one-minute answer to *"how did this claim reach the deck?"* and a well-run partner does not re-verify every claim; they *spot-audit* a small random sample.
- C. The answer is the raw Perplexity / Gemini report pasted into the appendix; that is the audit trail.
- D. The primary audit artifact is the exhibit footnote alone; the research log is optional.

**10. Mid-phase, the manager / EM is reviewing the research log and notices: three fabricated-URL discards attributed to one specific tool in one specific claim category; one issue-tree branch with no log entries; and triangulation agreement running below 50% on peer-reviewed research. Chapter 5 says the log is also a *diagnostic* instrument. Which of the following best captures the correct interpretation of each pattern and the action it should trigger?**

- A. All three are normal noise and need no action.
- B. The fabricated-URL cluster signals the tool-category pair is unreliable this quarter — tighten the register's row for that category and change the triangulation partner for that category; the branch with no entries signals an entire topic is going to be improvised in the deliverable — commission the missing research explicitly; the low triangulation agreement signals either the category is genuinely hard or the prompts are drifting — reshape the prompts and consider escalation. All three are exactly the patterns a mid-phase log review (20–30 minutes by the manager / EM) is designed to catch before partner review.
- C. The patterns indicate the AI tools are generally broken; stop the desk-research phase and escalate to the partner immediately.
- D. The branch with no entries is not important; the other two patterns can be addressed in the next engagement.

---

## Answer key

1. **B.** Chapter 1, "Why 'two independent tools' is the bar, not 'one really good tool'" and the paragraph on independent pairings: *"'Independent' means different model provider or different retrieval stack. Two prompts to the same Claude session are not independent; Perplexity's Sonar on top of GPT-5 is the same family as ChatGPT on top of GPT-5 for triangulation purposes. ... Weak pair: two Perplexity runs with different prompts — same stack, same retrieval index, same model family."* The hedge is not against mediocre tools but against the shared-upstream-source and overlapping training-distribution failure modes that any single stack carries.

2. **B.** Chapter 1, "Routing a claim to the right pair of tools" and the first-order rule: *"public-web claim → one of Perplexity / Gemini / Claude; closed-corpus claim → NotebookLM or bespoke RAG"*. The chapter is specifically explicit: *"the public-web assistants cannot see that corpus and their best guesses will be wrong in domain-specific ways"*. The independent second tool for a closed corpus is a differently-indexed bespoke RAG or a direct read of the source document — not a public-web assistant.

3. **B.** Chapter 2, "The 'two-report, one-source' pattern that catches fabricated citations": both AI reports can be anchored on the same training-distribution paraphrase of a source and produce *the same wrong figure with the same citation*. The procedural counter is Step 2 of the loop — *every* load-bearing fact, even when the two independent reports agree, gets read-the-source-yourself before it enters the deliverable. *"'They both said the same thing' is not a verification. 'They both said the same thing and the source actually says that' is."*

4. **B.** Chapter 2, "The five source-tiers, from primary to AI-paraphrase": *"The exhibit footnote in a client-facing deck cites tier 1 ideally; tier 2 when tier 1 is behind a paywall …; tier 3 with the caveat; tier 4 with the label; tier 5 never."* And "Carrying the citation to the exhibit footnote": the footnote names the primary source *you personally read*, at the specificity that would let a hostile reviewer open the document. The AI tool lives in the research log, not the footnote.

5. **B.** Chapter 3, "Private data": *"Facts the model could not have seen: non-public competitor revenue, unlaunched product details, internal client figures ... Every 'answer' is an invention or a reasoned guess."* The chapter's prescribed verification depth is *no-AI source permitted*: the claim is routed off-AI entirely — client data room (NotebookLM / bespoke RAG), targeted interview, analyst-firm report with named non-public methodology, or a direct ask. A second assistant does not fix the mechanism.

6. **C.** Chapter 3, "Fitting depth to engagement economics" and the Motivation: *"treating a general-knowledge paraphrase of the Pythagorean theorem with the same depth as a specific quarterly revenue figure from a private competitor. The uniform-effort move either overspends on cheap claims (and runs out of budget for the dangerous ones) or underspends on everything (and lets a fabricated competitor-revenue figure reach a slide). The risk register is what makes the allocation deliberate."* The chapter also works a concrete budget example: ~10–15 hours of verification per ~50-claim desk-research phase, allocated by category, defensible against the engagement's AI-leveraged economics.

7. **B.** Chapter 4, "The three bands of a landscape" and "The widen pass — three sweeps, one tool each (with a second for triangulation)": *"Direct competitors — entities that this client will lose business to if they lose. Adjacent players — one product move away. Analogues in other industries — structurally similar problem in a different sector."* And: *"Running them as separate sweeps — rather than asking one prompt for 'all competitors adjacent players and analogues' — produces much better coverage, because the framing traditions differ."* Mixing bands on one slide without naming them is called out as a presentation error.

8. **B.** Chapter 4, "The matrix and the two-axis trap": *"The temptation is to let the AI assistant suggest the axes; this is almost always wrong. Axes are the sharpest editorial move on the slide and should come from the consultant's judgement about what the client needs to see, not from a generic 2×2 from the training distribution."* The chapter names good axes (strategic tensions the client is reasoning about with client position marked) and bad axes ("Capability maturity" vs. "innovation" with no operational definition, described as *"flattery axes and partners spot them"*).

9. **B.** Chapter 5, "The research log — what it captures and why" and "The partner spot-audit, and why log quality matters": the log entry chains prompt → tool runs → triangulation → primary-source read with verbatim excerpt → disposition → deck sentence with footnote → sign-offs. *"A well-run engagement partner does not re-verify every claim. They spot-audit — pick three to five claims at random … and judge from those entries whether the discipline held across the body of work."* The one-minute audit answer is explicitly the chapter's target: *"Open the log at entry ID {X}. Here is the prompt I used …"*

10. **B.** Chapter 5, "Red flags a well-kept log surfaces": the chapter names exactly these three patterns and their actions — repeated fabricated URLs from a tool-category pair signal unreliability this quarter (tighten register row, change triangulation partner); no log entries on an issue-tree branch signals an entire topic has gone un-researched (the failure mode the discipline exists to prevent); triangulation agreement running low on a category signals either genuine difficulty or prompt drift (reshape the prompts and consider escalation). The chapter is specific that the mid-phase log review by the manager / EM is where these get caught before partner-review surprises.

---

*Change log — v0.1, quiz-01-ai-augmented-research-and-competitive-intelligence.*
