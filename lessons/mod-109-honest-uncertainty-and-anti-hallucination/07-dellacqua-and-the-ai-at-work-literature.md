# Chapter 7 — Dell'Acqua *et al.* and the AI-at-Work Literature: Real Gains vs. Illusion

> *The empirical foundation for the whole module. Read the field experiment that actually studied consultants using frontier AI, read the broader AI-at-work literature, and distinguish where the productivity gains are real from where they are confidence without accuracy.*

## Motivation

The practices in Chapters 1–6 cost time. The engagement team that runs them ships more slowly than the engagement team that does not. The partner who approves the engagement economics (`mod-110`) wants to know whether the time cost is worth the quality gain, and the client who hears the disclosure (Chapter 4) wants to know whether the AI stack is genuinely moving the engagement forward or whether the firm is riding a marketing wave.

Those questions have an empirical answer surface. The landmark result is Dell'Acqua *et al.*'s 2023 Harvard Business School working paper "Navigating the Jagged Technological Frontier: Field Experimental Evidence of the Effects of AI on Knowledge Worker Productivity and Quality" — a field experiment conducted with consultants at Boston Consulting Group, with Ethan Mollick's group at Wharton collaborating. The paper is the single most engagement-relevant empirical result in the current literature; it is the paper every AI-augmented consultant should have read end-to-end. It belongs alongside the broader AI-at-work papers — Brynjolfsson, Li, Raymond (NBER 2023), Noy & Zhang (*Science* 2023), Peng *et al.* on GitHub Copilot — that triangulate the picture across roles.

This chapter is a reading-and-reflection chapter: what the key papers found, how to read them without inheriting their framing uncritically, and how to translate their findings into the consultant's working decisions. The papers' actual results, methodology, and caveats live in the papers; this chapter is the crosswalk from paper to engagement.

The chapter deliberately does not cite specific effect sizes, sample numbers, or p-values beyond the headline framings; the authoritative versions live in the papers linked in [`resources.md`](resources.md), and the responsible read is the paper, not a summary. The chapter refers to the papers' main findings as headlines — inside-the-frontier gain, outside-the-frontier harm, confidence-without-accuracy, centaur-vs-cyborg patterns, writing-task gain, call-centre-task gain, developer-task gain — and what each means for the consultant's working day.

## Core concepts

### Why Dell'Acqua *et al.* is the load-bearing citation

Three properties make the paper the right empirical anchor for this module specifically.

- **The subjects are consultants, doing consulting-shaped work, at a real consulting firm.** Most AI-productivity studies use students, call-centre agents, or developers; the generalisation to consulting work is a leap. Dell'Acqua *et al.* collapses that leap: it is literally BCG consultants, running tasks that resemble consulting tasks, with and without GPT-4.
- **The experiment tested two task regimes.** One set of tasks lay inside the AI's capability frontier — the model could plausibly do most of the work; one set lay outside — the model lacked relevant knowledge or context. The paper's central finding is that the two regimes have opposite signs: inside the frontier, AI-assisted consultants did better (faster, higher-quality output) than control; outside the frontier, AI-assisted consultants did *worse* than control, while remaining confident in their work. This is the single most important empirical result for Chapter 1's "every AI output is a draft" norm.
- **The paper names two usage patterns — centaur and cyborg — with different performance profiles.** Centaur: a clear task-level delegation, humans doing some tasks, model doing others, with the handoff explicit. Cyborg: a tight interleaving in which human and model moves alternate at the paragraph or sentence level. The paper surfaces different performance profiles between the two; the engagement-team question of *how* to use the model, not just whether, becomes empirical.

The consultant who has read the paper has a specific, defensible answer to the client's question "does AI actually help on engagements like this?" The answer is "yes for inside-the-frontier work, no for outside-the-frontier work, and the engagement team's job is to tell the difference" — a stronger, more honest answer than either "yes, we're AI-powered" or "no, we rely on senior judgement."

### How to read Dell'Acqua *et al.* critically

The paper's results are real; the generalisation from the paper to the current year's engagements requires care on four fronts.

- **Model generation.** The paper was run on GPT-4-class capability. Frontier models in late 2026 are materially different; the frontier itself has moved. The qualitative finding — there *is* a frontier, and work outside it degrades — is enduring. The specific boundary of the frontier is not; each engagement team has to re-locate the frontier for their current stack.
- **Task calibration.** The experiment's tasks were constructed by the researchers; some are closer to real engagement work than others. The 18 "inside-frontier" tasks and the 1 "outside-frontier" task (a business-problem task requiring data integration) are not exactly a consulting engagement, and the engagement team should not over-read the specific ratio of inside-to-outside tasks to their own work.
- **Measurement.** Output quality in the paper was measured by human graders, not by downstream client outcomes. An engagement's quality lives downstream of the graded moment, and short-term quality gains that lose the engagement's longer storyline would not show in the paper.
- **Novelty effect.** The subjects were new to the specific tool configuration. A consultant who has used the model for eighteen months has different habits, different blind spots, and different working rhythms than a consultant who had access for a few hours of ramp-up. Some findings may compress, others may amplify.

A careful read leaves the reader with: the shape of the finding (jagged frontier, confidence-without-accuracy, centaur-vs-cyborg variance) is likely to generalise; the specific numbers are a snapshot of 2023's capability layer.

### The adjacent AI-at-work literature, by role

Four adjacent papers triangulate the consulting-specific finding. Each addresses a different work surface, and the composite picture is what the engagement should carry.

- **Brynjolfsson, Li, Raymond — "Generative AI at Work" (NBER 2023).** Study of call-centre agents given access to an AI assistant. Headline: productivity gains concentrated in less-experienced workers, who used the assistant to borrow from the pattern of more-experienced workers. Read-across to consulting: on inside-the-frontier tasks, less-experienced consultants gain more leverage from AI than more-experienced ones. The engagement team's analyst pool benefits more than the engagement principal does.
- **Noy & Zhang — "Experimental evidence on the productivity effects of generative artificial intelligence" (*Science* 2023).** Writing-task study. Headline: AI-assisted writing was faster and judged higher-quality on average; the gap between weaker and stronger writers narrowed. Read-across to consulting: drafting speed (Delivery element in Chapter 6) is where the aggregate productivity moves; the voice-and-judgement work lives above that.
- **Peng *et al.* — "The Impact of AI on Developer Productivity" (arXiv 2023).** GitHub Copilot study. Headline: developers using Copilot completed tasks faster; the gain concentrated in well-scoped tasks where the model could predict the next pattern. Read-across to consulting: code-assisted modelling work (per `mod-105`) benefits similarly; novel modelling work where the model has no next-pattern-to-predict benefits less.
- **Ziegler *et al.* — "Measuring GitHub Copilot's Impact on Productivity" (CACM 2024).** The industry-side follow-up measurement. Reinforces Peng *et al.* and adds the finding that reported satisfaction tracks adoption even when measured productivity is more modest — an echo of Dell'Acqua *et al.*'s confidence-without-accuracy.

The composite picture: AI co-pilots raise the floor on well-scoped, inside-the-frontier work, and the gain concentrates where the task is predictable and the operator is new to the surface. The gain is real; it is also smaller, more conditional, and more work-type-specific than the marketing material suggests.

### The three AI-related productivity illusions

Three patterns a consultant will encounter in their own working day that look like productivity gains and are not. Each has a specific tell and a specific counter.

- **The faster-draft illusion.** A model produces a first-draft memo in ten minutes that would have taken an hour. The time saving is real. The consultant then spends two hours rewriting the draft into their voice, sanity-checking the claims, and hunting the AI-slop. Net saving: possibly negative. The illusion is the comparison to the hour of first-draft; the honest comparison is to the full write-and-revise cycle, draft included. Counter: measure engagement-level hours against engagement-level deliverable quality, not per-task minutes against per-task output.
- **The breadth illusion.** A model surfaces five candidate options in an hour that a consultant could not have surfaced alone. The consultant "has more options" and feels more informed. Two of the five share structural assumptions, two are slight variants of a third, and the fifth is a straw man. Net effective options: one or two. The illusion is the count; the honest measure is structural diversity. Counter: Chapter 6's option-diversity passes.
- **The polish illusion.** The AI-produced deliverable looks more polished than the human-produced one. Visual consistency, clean prose, well-formatted exhibits. The polish is real; the judgement underneath may be weaker because polish displaces revision time. Counter: measure deliverable quality by a hostile reviewer (Chapter 3), not by visual-polish-at-a-glance.

The three illusions share a common structure: the local productivity measure looks better than the global one, and the model's involvement makes the local measure visible. A consultant who stops at the local measure overestimates the gain; a consultant who integrates to the engagement-outcome level sees it accurately.

### The three real productivity gains

Opposite side of the same coin. Three places where the productivity gain is real, not illusory, and the engagement team should lean in.

- **Aperture widening on research.** Perplexity Deep Research, Claude Research, Gemini Deep Research, and NotebookLM produce landscape sweeps in hours that take days by hand. This is inside-the-frontier work with low error asymmetry — the consultant is pruning, not deciding, and the pruning stage is cheap. `mod-103` depth read.
- **Code and modelling first-draft.** Model-generated SQL, Python, and spreadsheet formulas for well-scoped analytical tasks are faster than hand-written and almost always close enough to be a working starting point. `mod-105` depth read.
- **First-draft prose on known-pattern deliverables.** First-pass memos, first-pass slide bodies, first-pass workshop pre-reads on familiar structures (SCQA, driver tree, roadmap gantt) land faster. `mod-106` and `mod-107` depth reads.

The pattern: narrow, well-scoped, pattern-matching tasks benefit; broad, novel, judgement-heavy tasks do not. The engagement team concentrates AI involvement in the first and keeps it out of the second.

### Operationalising the jagged frontier at engagement scope

Dell'Acqua *et al.*'s central finding is actionable because the frontier is testable: for any given task, the engagement can ask whether it is inside or outside the current stack's capability frontier, with a cheap test.

A working test at the task level:

1. **Can the model produce a credible candidate output when given the task plus the engagement's context?** If yes, the task may be inside the frontier — the model has enough signal to try. If no, the task is outside; AI involvement should be limited to scaffolding and surfacing, not output.
2. **Can two independent primary sources (or an engagement-domain expert) verify the credible-looking output?** If yes, the frontier is probably inside for this task. If verification repeatedly fails, the task is on the far side of the frontier regardless of how credible the output looked.
3. **Does a second model, prompted independently, produce a credibly-different candidate output?** If yes, the task is probably inside and the model-diversity check is doing useful work. If both models produce identical-looking outputs on an outside-the-frontier task, the agreement is a confabulation signature, not corroboration.

The three-step test runs in under 30 minutes on a specific task and is cheap enough to run routinely. The engagement team records the result in the ledger (Chapter 5) under `model-involvement` — "inside the frontier, verified" vs. "outside the frontier, model used only for aperture widening."

### What the literature does not yet tell us

Three open questions where the literature is still thin and the consultant has to operate with judgement.

- **Compounding effects over multi-year AI use.** The papers measure short-term effects. Whether consultants who use AI for several years develop stronger or weaker judgement than their non-AI counterparts is not yet known; Chapter 6's learning / experience / delivery elements are the surface where the long-run effect will show up.
- **Team-level dynamics.** Most studies measure individual productivity. Engagement work is team-level; the interaction of a team of AI-augmented consultants with each other, with a client, and with a legacy workflow is largely unstudied. The engagement team's own retrospectives are contributing data to the field.
- **Specific vendor and specific-tier effects.** Papers use a specific model at a specific moment. The engagement's stack is often different; vendor-side changes are frequent. Generalising from a paper's model-choice to the current engagement's stack is always approximate. See the vendor-side documentation in `mod-108` and `resources.md` for the current state.

The honest posture is: the headline findings — jagged frontier, confidence-without-accuracy, centaur-vs-cyborg variance — are likely stable. The quantitative effect sizes are moving. The engagement team reads the papers, adopts the frames, and tests the specifics on the current engagement.

## Example: using the jagged-frontier frame in a scoping conversation

The client CEO asks the engagement principal, "how much of this diagnostic will be done by AI?" Two possible answers:

**Over-claimed answer (bad):** "Our AI platform accelerates roughly 60% of the analytical work; we expect to deliver in half the traditional timeline." The 60% is unfounded, the 'half the timeline' is a marketing number, and the client's follow-up — "then why is it priced the same as last year's diagnostic?" — exposes the gap.

**Dell'Acqua-aware answer (good):** "Based on the field evidence — Dell'Acqua *et al.* 2023 is the standard reference — AI co-pilots materially accelerate well-scoped research, modelling, and first-draft work and add risk on novel-judgement work. On this engagement we will concentrate AI involvement in the research sweep and quantitative modelling phases, where the frontier evidence is strongest; the storyline and recommendations will be team-authored. Net effect: we commit to the same scope in roughly the same time, with better coverage of the research landscape than the pre-AI version." The answer is honest, specific, citable, and engagement-shaped. It survives the client's follow-up because it has an empirical foundation.

The two answers are the same engagement; the difference is whether the consultant has read the paper.

## Summary

- Dell'Acqua *et al.* (2023) is the load-bearing empirical anchor for this module: a field experiment with consultants, finding jagged-frontier effects (inside-frontier gain, outside-frontier harm) and confidence-without-accuracy on outside-frontier tasks.
- Adjacent AI-at-work papers (Brynjolfsson / Li / Raymond, Noy & Zhang, Peng *et al.*, Ziegler *et al.*) triangulate the finding across roles and show that gains concentrate in well-scoped, inside-the-frontier work and on less-experienced operators.
- Three AI-related productivity illusions — faster-draft, breadth, polish — look like gains at the local level and may not persist at engagement level; each has a specific counter.
- Three real productivity gains — aperture widening on research, code / modelling first-draft, first-draft prose on known-pattern deliverables — are where the engagement concentrates AI involvement.
- The jagged frontier is testable at task level with a cheap three-step check; the result is recorded in the ledger under `model-involvement`.
- The literature does not yet address multi-year compounding, team-level dynamics, or vendor-specific effects; the engagement reads the papers, adopts the frames, and tests the specifics in the current context.
- The Dell'Acqua-aware answer to the client's scoping question is more honest, more specific, and more defensible than either over-claiming or hiding AI involvement.
