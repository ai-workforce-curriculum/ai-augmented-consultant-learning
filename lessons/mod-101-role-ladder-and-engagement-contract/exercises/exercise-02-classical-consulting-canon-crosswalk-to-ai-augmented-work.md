# Exercise 02 — Classical Consulting Canon Crosswalk to AI-Augmented Work

**Estimated effort:** 2 hours.

## Objective

Produce a two-page **crosswalk artifact** that maps the classical management-consulting canon (Minto, Rasiel, Cosentino, Likierman) onto the AI-augmented engagement surface, phase by phase. The deliverable is not a book summary — the four texts are the assumed prerequisite ([`PREREQUISITES.md`](../../../PREREQUISITES.md)). It is an engagement-ready *translation* that names, for each phase of a specific engagement, (a) the canonical move you will use, (b) the AI-augmentation layer you stack on top, (c) the Dell'Acqua *et al.* jagged-frontier risk you will watch for, and (d) the honest-disclosure norm that applies. The goal is to prove — to yourself and to a reviewer — that you can run AI co-pilots through a classical engagement without losing the canonical discipline.

## Prerequisites

- Chapter 2 and Chapter 3 of this module.
- Prior or in-flight reading of the four canonical texts named in Chapter 2: Minto *The Pyramid Principle*, Rasiel *The McKinsey Mind*, Cosentino *Case in Point*, and Likierman "The Elements of Good Judgment" (HBR 2020).
- Dell'Acqua *et al.* "Navigating the Jagged Technological Frontier" ([HBS WP 24-013](https://www.hbs.edu/faculty/Pages/item.aspx?num=64700), [SSRN 4573321](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4573321)) read in full.
- A specific engagement context (your own or a representative hypothetical built from one of the three project outlines in [`projects/`](../../../projects/)).
- Exercise 01 recommended so that the engagement's role-ladder and deferral contract are already explicit.

## Steps

1. **Pick the engagement.** State in one or two sentences the engagement — client, question, duration, deliverable shape. Note which of the three `projects/` shapes it most closely resembles (strategy diagnostic, governance advisory, transformation roadmap).
2. **Fill in the phase-by-phase crosswalk.** For each of the seven phases from Chapter 3 (scoping, research, analysis, synthesis, deliverable, workshop, handover — skip workshop if the engagement doesn't have one), author one row per phase with these five columns:
   - **Canonical move.** The Minto / Rasiel / Cosentino / Likierman move the phase rests on. Name the text and the specific concept (e.g., "Minto — SCQA opener"; "Rasiel — pre-wiring before steering"; "Cosentino — profit-tree framework as default scaffold"; "Likierman — judgement about which exhibit to show the CFO vs. the COO").
   - **AI-augmentation layer.** The co-pilot move you stack on top. Which tool, for which sub-task, at what trust level (draft-only / draft-then-verify / co-produce). Name the tools you will actually use (Claude, ChatGPT, Gemini, Perplexity Deep Research, Gemini Deep Research, Claude Research, NotebookLM, Cursor, Claude Code, Copilot) rather than generic "AI."
   - **Jagged-frontier risk.** Per Dell'Acqua, name the specific failure mode most likely in this phase on this engagement — e.g., "research: AI-confabulated recent numbers from a hallucinated trade-journal source"; "analysis: AI-drafted spreadsheet model where no team member traces end-to-end"; "deliverable: fluent-but-empty paragraph on the hardest page."
   - **Verification move.** The concrete action you take to defeat the jagged-frontier risk (e.g., "primary-source open for every citation"; "second-analyst walk-through of the model before deck entry"; "hostile-reviewer AI prompt pass pre-partner-review"). This is the discipline `mod-103`, `mod-105`, `mod-106`, and `mod-109` return to in depth.
   - **Honest-disclosure norm.** Whether the deliverable discloses AI use for this phase's output, and in what language. Cite Chapter 2's three honest-disclosure norms or EU AI Act Article 50 vocabulary where relevant.
3. **Write a one-page Likierman judgement reflection.** Pick one of the seven phases (the one that is hardest on this engagement). Write one page on the judgement call the phase requires that no AI co-pilot can make for you. Use Likierman's six elements (learning, trust, experience, detachment, options, delivery) as anchors — name at least three. The reflection answers one question: *what would a reviewer three years from now say was the judgement call that distinguished your engagement from the identical-inputs engagement that leaned on AI without this discipline?*
4. **Assemble the artifact.** Two pages total. Page 1: the seven-row crosswalk table (one row per phase, five columns). Page 2: the one-page Likierman reflection. Add a one-line change-log entry (date, your name, "v0.1 crosswalk draft").

## Starter guidance

- The canonical move column is where most consultants over-write. One phrase — "SCQA opener," "pre-wire sponsor on Thursday," "profit-tree as default scaffold," "judgement on which exhibit for which audience" — is enough. The reviewer knows the canon.
- The AI-augmentation layer column is where most consultants under-write. Name tools, name trust levels, name hand-off patterns. "AI helps" is not a column entry; "NotebookLM over the kickoff interview transcripts, draft-only, verified by opening the specific quotes before anything enters the deck" is.
- The jagged-frontier risk column is where Dell'Acqua lives. Be specific about *which* kind of error — confabulated citations, over-confident numbers, polished-but-empty prose, invented interview themes. Generic "the AI might be wrong" is not useful; name the failure mode.
- The verification move must be a concrete action, not a principle. "We verify everything" is not a move; "every recent number cited in the deck traces to a specific raw source open on screen during review" is.
- The honest-disclosure norm column need not be identical across phases. Scoping and research may disclose more lightly than deliverable (where the client is buying the output). Workshop may require explicit in-room disclosure because participants are being recorded or synthesised live.
- The Likierman reflection is the single hardest page in this exercise. It is not a judgement procedure; it is an honest account of the one call on the engagement that no AI co-pilot will make for you.

## Acceptance criteria

The crosswalk is complete when:

- All seven phases (or six if no workshop) are filled in across all five columns.
- The canonical-move column names a specific text and a specific concept per phase.
- The AI-augmentation-layer column names specific tools and trust levels per phase.
- The jagged-frontier-risk column names a specific failure mode per phase (not a generic worry).
- The verification-move column names a concrete action per phase, not a principle.
- The honest-disclosure-norm column is explicit per phase and does not contradict EU AI Act Article 50 or the client's existing policy.
- The Likierman reflection fills one page, names at least three of Likierman's six elements, and ends with a specific judgement call the consultant (not any AI) carries.
- The whole artifact is two pages with a one-line change-log entry.

## Stretch goals

- Walk the crosswalk past the engagement principal / partner for sanity-check sign-off before week two of the engagement. Capture at least one correction to v0.1.
- Extend the crosswalk with a sixth column: **client-side artifact handed off**. Name the artifact the client's in-house team receives at the end of each phase (e.g., scoping → engagement charter + AI-use policy exhibit; research → primary-source bibliography; analysis → verified-numbers audit trail; synthesis → cross-interview matrix with raw-quote provenance; deliverable → provenance ledger; workshop → decisions log; handover → change-framing package). This is the input to `mod-111`'s handover artifact.
- For the Likierman reflection, pair with a peer consultant on a different engagement, swap reflections, and exchange one-paragraph challenges. The challenge-response is the single best proxy for whether the judgement claim holds.
- Map each phase's AI-augmentation layer to the NIST AI RMF function (GOVERN / MAP / MEASURE / MANAGE) it most closely corresponds to. A rough first mapping is fine; this is `mod-108`'s depth read.
