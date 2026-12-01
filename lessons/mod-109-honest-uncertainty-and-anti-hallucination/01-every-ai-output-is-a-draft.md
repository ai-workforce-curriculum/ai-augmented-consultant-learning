# Chapter 1 — Every AI Output Is a Draft: The Baseline Norm

> *The grounding norm of the engagement team: no AI-produced claim enters client-visible work until a named human has verified it against a primary source. Confidence is not evidence.*

## Motivation

The failure mode this module exists to prevent is simple to describe and painful to live through: a generative model produces a fluent, plausible, well-formatted claim — a number, a quote, a case cite, a regulatory paraphrase, a chart annotation — and the claim is wrong. The consultant who sees it does not catch the error because the tone matches every real claim the consultant has read that quarter. The claim lands in a deck. The deck goes to the client. Either the client catches it (and the engagement loses credibility) or the client does not (and the engagement loses integrity).

That failure mode is **confabulation**, not a bug. Large language models are trained to produce text continuations that look like the training distribution; they are not trained to refuse to answer when they lack evidence. A model that says "I don't know" is penalised against one that answers fluently during instruction-tuning unless the trainer has deliberately shaped the opposite. The consequence that matters for a consulting engagement is that a modern frontier model will *routinely* produce claims that it has no epistemic grounding for, with a tone and format identical to claims it is grounded on. There is no self-reported confidence signal that reliably separates the two — vendors are explicit that calibration is partial. See the model-provider documentation listed in [`resources.md`](resources.md) for the current statements.

Dell'Acqua *et al.* (2023) found, in a BCG consultant field experiment, that consultants given access to GPT-4 did significantly worse on a task that was partially outside the model's capability frontier when the model was confident-but-wrong, and that the consultants' confidence rose anyway. That "confidence without accuracy" finding is the single empirical result most relevant to this module. It is why the norm is **every AI output is a draft** — not "AI output we feel unsure about," not "AI output in risky areas," not "AI output in regulated contexts." *Every* output. Verification is the default; non-verification is the exception, and the exception has to be explicitly justified per category (Chapter 2).

The consultant who internalises this norm ships honest work faster than the consultant who does not. The consultant who treats the model as a co-author ships fluent-looking work that the hostile reviewer in Chapter 3 will eventually dismantle.

## Core concepts

### What "draft" means here

"Draft" is a term borrowed from the newsroom and the law firm. A draft is an intermediate artifact that has an identified author (the model), a known limitation (confabulation), and a required downstream step (verification by a named human before external exposure). Treating an AI output as a draft is not pejorative — drafts are useful, drafts are fast, drafts are the point. Treating the AI output as **done** when it looks done is the failure mode.

Operationally, treating a model output as a draft means four things:

1. **It is tagged as model-produced at the point it enters the engagement workspace.** The consultant can tell at a glance which paragraph, which cell, which citation came from the model and which came from a human source. If the tagging is lost once the text is pasted into the deck, the norm has leaked.
2. **It has an associated verification task.** Either a human has verified it, or there is an open task to verify it, or the output has been explicitly marked as "general-knowledge paraphrase — light review only" under the per-category policy in Chapter 2.
3. **It has a reviewer named.** A specific engagement-team member, by name and role, is the person whose signature is on the output. "The team verified it" is not a sign-off; "Priya, analyst on the engagement, verified against Statista 2024 Q3 release, 11 Oct" is a sign-off.
4. **It does not leave the engagement perimeter without reaching sign-off.** The partner draft, the client read-out, the appendix, the backup deck — nothing with an un-signed-off AI-produced claim crosses the engagement boundary.

The four points are the operational definition of the norm. Everything in Chapters 2–5 elaborates how to run them.

### Why the model's own confidence does not help you

Three properties of current LLMs make their self-reported confidence unreliable for the consultant's purpose.

- **Calibration is partial.** A frontier model asked "how confident are you in that number, on a 0–100 scale?" produces a number. The number correlates with accuracy on some distributions and fails to correlate on others. The failure modes concentrate on precisely the categories a consultant cares about — recent numbers, private data, quotes. Vendor documentation is explicit that calibration is a partial, task-dependent property; see the vendor system cards and documentation listed in [`resources.md`](resources.md).
- **The RAG surface does not fix it.** A model answering with a retrieved document in context is grounded on the document's content, but is still capable of generating claims that paraphrase the document incorrectly, cite a page the document does not contain, or extrapolate beyond the document. Retrieval raises the floor on factuality; it does not raise it to the client-deck bar.
- **Chain-of-thought and reasoning tokens do not fix it either.** A model that thinks longer produces more coherent-looking justifications. Those justifications are not independent evidence of the claim; they are generated after the claim, from the same weights, by the same mechanism that generated the claim. A long reasoning chain that concludes "therefore the 2023 US freight-rail CapEx was \$29B" is not a second source for the number.

The practical consequence: **do not use the model's own confidence as a substitute for human verification.** Use the model to produce drafts quickly. Use a human, against a primary source, to decide whether a draft enters client-visible work.

### What counts as "AI output" under the norm

The norm applies to any content produced in whole or substantially in part by a language or generation model and intended to enter a client-visible artifact. The non-obvious cases:

- **Paraphrases of a source the human provided.** Even if the human handed the model a PDF, the paraphrase the model produced is a draft until the human has re-read the source and verified the paraphrase. The paraphrase is where the confabulation leaks in.
- **Tables regenerated by the model from a human-provided source.** Models routinely re-type numbers from a source and produce transcription errors — a comma becomes a period, a 2023 becomes 2024, a row is dropped. The regenerated table is a draft until a human re-checks each cell against the source.
- **Translations and summaries.** A model summary of a client interview, a vendor contract, or a regulation is a draft. The summary is where model priors inject themselves into client-facing synthesis.
- **Chart data that the model fitted to produce a prettier curve.** If a model re-generated the data behind a chart for any reason — smoothing, interpolation, label alignment — the chart is a draft until the raw-data version has been re-charted and matched.
- **Code the model generated whose output feeds a number in the deck.** This is where `mod-105`'s number-verification discipline and this module's norm converge: the SQL, Python, or spreadsheet formula the model wrote is a draft; the number it produced is a draft; both need the human trace.
- **Citations the model provided.** Separately dangerous — the single most common category of confabulation. A citation's existence must be verified independently; the content it attributes to the cited source must be verified against the primary source; the page / section / timestamp the model specified must be verified. All three fail routinely. See Chapter 2 for the category-specific rubric.

The cases the norm does **not** apply to:

- Human-written content the human chose to run through the model for grammar / tone / length checks, where the human accepted or rejected each edit. This is the model as an editor, not an author.
- Human-written content the human then asked the model to **criticise**, without accepting the criticism's claims as fact. The model as a sceptic (as in `mod-102`) is a legitimate use outside the draft frame; its output is advice, not asserted fact.
- Model output that is explicitly labelled as speculative in the client-facing artifact — an "AI-generated candidate hypothesis list" slide, a "model-suggested counter-examples" appendix — provided the label is honest and the consultant has not implicitly endorsed the content as fact.

### Why the norm applies to the whole engagement team, not just you

A consulting engagement is a chain. If the analyst runs a sized market calculation through the model and the model produced a number the analyst did not verify, and the analyst hands the number to the consultant, and the consultant puts it on a slide, and the slide goes to the partner, the partner is signing off on a number that was never verified. The norm has to run across every seat on the engagement, or it runs at none.

This is why Chapter 5 encodes a **sign-off chain** — an auditable record of who verified what — rather than relying on individual discipline. Individual discipline is necessary; it is not sufficient. The chain makes the norm survive handoffs, context switches, late-night rewrites, and the partner's 7 am request to "pull the latest from the deck."

### Why the norm does not slow the engagement down

The common objection to "every AI output is a draft" is that it eliminates the speed advantage of using AI in the first place. The response is that the norm **changes where the speed shows up**, not whether it does. Two shifts:

- **Drafting speed goes up.** A model generates a first-pass bottom-up sizing in minutes that an analyst would spend a day on. The analyst now spends their day *verifying and refining*, not drafting from scratch.
- **Catch-and-rework speed goes up.** A deck whose AI-produced claims have been verified and tagged will survive the hostile-reviewer pre-flight (Chapter 3) in one pass. A deck whose claims have not been verified will fail the pre-flight and go back for an emergency rewrite before the partner review, which is the expensive moment to catch an error.

The empirical foundation for this is Chapter 7's reading. Dell'Acqua *et al.* found that inside-the-frontier tasks saw a 12% productivity lift and outside-the-frontier tasks saw a **negative** lift — the consultants doing worse than the control. The norm concentrates the model's genuine productivity gains in the tasks where the model actually helps, and prevents the illusion of gain from the tasks where the model fluency outruns the model accuracy.

## Example: one slide, one claim, one verification trace

A sanitised view of what the norm looks like in practice. The engagement is an eight-week strategy diagnostic for a mid-market industrial distributor; the slide is a market-sizing exhibit; the claim is a single number.

| Step | Who | What | Artifact of the step |
|---|---|---|---|
| Model draft | Claude, invoked via the firm's console | Generates three candidate TAM estimates for the US industrial-MRO distribution market, with reasoning | Prompt + response captured in the research log |
| First-pass review | Priya, analyst | Reads all three; picks candidate 2 for further work; flags that the number cites "IBISWorld 2023" without a report ID | Review note in the log |
| Primary-source check | Priya | Opens the actual IBISWorld industry report via the firm's subscription; the number is close but not identical; Priya replaces with the primary-source figure and notes the delta | Linked PDF + delta note |
| Second-reader check | You, consultant | Re-reads the primary source; verifies the figure, the year, and the methodology footnote; checks the number against a second source (US Census ASM) for sanity | Two linked sources + methodology note |
| Exhibit draft | You, with Claude's chart-captioning help | Draft slide with the number, the methodology, and the two sources named in the footnote | Slide v1 |
| Pre-flight hostile-reviewer pass | You, running the hostile-reviewer prompt | Model asks: "is the delta between the two sources explained? is the year label consistent? is the methodology footnote actually what the primary source said?" | Pre-flight output |
| Partner sign-off | Engagement principal | Reviews the slide, signs off | Slide v1 tagged signed-off |
| Client exposure | Steering committee readout | The number ships | Ledger entry |

Seven steps, two humans besides you, two primary sources, one hostile-reviewer pre-flight, one explicit sign-off before the number crosses the engagement boundary. The alternative — a bare model response pasted onto a slide — is faster by four hours and would have missed a 6% error on the number. The partner's trust in the deck, and the client's trust in the engagement, is worth more than the four hours.

## Summary

- Confabulation is a property of how modern LLMs are trained, not a bug the next version will fix. The consultant's job is to run a discipline around it, not to wait for it to go away.
- The baseline norm is **every AI output is a draft** — tagged as model-produced, carrying a verification task, named reviewer, and no cross-boundary exposure without sign-off.
- Model self-reported confidence does not substitute for human verification; retrieval and long reasoning chains do not either.
- "AI output" is a wider category than the consultant's first instinct — paraphrases, tables, chart data, code, and citations all count.
- The norm runs across the engagement team and is operationalised via the sign-off chain in Chapter 5, not by individual discipline alone.
- The norm does not slow the engagement; it concentrates AI's genuine productivity gain in tasks where the model helps, per the jagged-frontier evidence in Chapter 7.
- Verification depth is **per-category** rather than uniform — the risk register in Chapter 2 makes that policy explicit.
