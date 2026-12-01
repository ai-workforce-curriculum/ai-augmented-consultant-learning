# Chapter 1 — Commissioning the AI Research-Assistant Stack

> *The stack is plural on purpose. One assistant produces a result; two independent assistants produce a triangulation. Only the second lets you put a number on a slide.*

## Motivation

Desktop research is the phase where AI leverage looks the most impressive and lies the most convincingly. A single Perplexity Deep Research run returns a cited report in minutes. A Gemini Deep Research session produces a multi-page brief with a browseable plan. Claude Research fetches, reads, and synthesises against the open web. NotebookLM ingests a client-provided corpus and answers questions in its register. Each tool, viewed in isolation, feels like it has solved the research problem.

It has not. Two failure modes repeat across engagements:

- **The confident mono-tool report.** A single assistant retrieves a plausible set of sources, paraphrases them, and attaches a citation list. The report reads cleanly because the model is fluent. Two of the citations are hallucinated; one more is real but misattributed; a key number is one quarter out of date and off by a factor of ten. The consultant, trusting the citation list, pastes the number into the deck. The error surfaces in the partner review — if you are lucky — or at the steering committee — if you are not.
- **The right answer from the wrong tool.** The engagement needs a figure drawn from the client's own data room. The consultant prompts Perplexity, which cannot see that data room, and receives a confident public-web estimate that is directionally wrong for this client. The right tool was NotebookLM (ingested corpus) or a bespoke RAG; the consultant reached for the one that was familiar.

This chapter is the discipline for operating the stack as a stack. The core move is the same widen-and-prune shape as [`mod-102/01`](../mod-102-hypothesis-driven-consulting-with-ai-copilots/01-issue-trees-and-driver-trees-with-ai-generated-candidate-branches.md) — the model widens, the consultant prunes — but applied at the *search strategy* layer: which tool, for which claim-category, with which prompt shape, and what the second independent tool is that will triangulate before anything reaches a client-facing artifact.

## Core concepts

### The stack, by shape of job

The named tools in this module are not interchangeable. Each has a different combination of retrieval surface, synthesis depth, provenance granularity, and private-data posture. Pick by the job the claim needs to do, not by familiarity.

| Tool | Retrieval surface | Depth of synthesis | Provenance granularity | Private-data fit |
|---|---|---|---|---|
| Perplexity Deep Research | Open web, fresh crawl | Medium-long report with cited claims | Per-claim citations with URLs | Public claims; no client-data posture |
| Gemini Deep Research | Open web, Google index | Long structured report with explicit research plan | Per-section citation list | Public claims; Workspace integration available but scope-check it |
| Claude Research / Claude with web search | Open web (model-driven navigation) | Variable; conversational depth | Inline citations when tool-use produces them | Public claims; Enterprise with no-train posture is the depth path |
| NotebookLM | Your uploaded sources only | Grounded answers quoting the sources | Per-answer source-passage anchors | Private: a closed corpus you provide |
| Bespoke RAG over client-provided corpora | A defined index you build | Depends on the stack | Depends on the chunking and citation design | Private: the only fit for live client extracts |

A rough first-order routing rule: **public-web claim → one of Perplexity / Gemini / Claude**, **closed-corpus claim → NotebookLM or bespoke RAG**, and **anything high-stakes → at least two of those in triangulation** regardless of category.

Vendors ship features and rename them; the URLs in [`resources.md`](resources.md) are the primary-doc anchors, and you check them at the start of each engagement rather than relying on a one-time memory. The shape of the stack is stable; which tool wears which label this quarter is not.

### Why "two independent tools" is the bar, not "one really good tool"

The triangulation bar is not a hedge against mediocre tools. It is a hedge against a specific failure mode of all current frontier assistants: they draw from overlapping training distributions and often read the same handful of popular secondary sources when answering a given question. A mono-tool report can be internally consistent and externally wrong because every citation in the report leads back to the same upstream aggregator — itself possibly wrong. Two *independent* tools do two things:

1. They surface *different* source sets. Where the two reports agree on a fact and the citations lead to *different* primary sources, you have triangulated on the source side, not just the summary side. Where they disagree, you have a signal that the fact is not settled and needs a deeper verification pass ([Chapter 2](02-source-triangulation-and-the-verification-loop.md)).
2. They expose *different* confabulation profiles. One assistant may be more prone to fabricating a citation; another may be more prone to misattributing a quote. If both assert the same specific fact *with sources that resolve to different real documents*, the fabrication-risk for that fact drops sharply. This is not a probabilistic proof — it is a procedural filter that catches the most common error modes.

"Independent" means different model provider *or* different retrieval stack. Two prompts to the same Claude session are not independent; Perplexity's Sonar on top of GPT-5 is the same family as ChatGPT on top of GPT-5 for triangulation purposes. Rough reliable pairs: Perplexity + Gemini, Perplexity + Claude, Gemini + Claude, any of them + NotebookLM on an uploaded corpus. Weak pair: two Perplexity runs with different prompts — same stack, same retrieval index, same model family.

### What "commission" means, operationally

"Commissioning" an AI research assistant is not the same move as typing a question into a chat box. It is the four-part act of handing a *scoped job* to the assistant such that the output can be audited by the engagement partner:

1. **Research brief.** A short, written brief that names the claim to be established, the audience of record (the artifact it will land in), the acceptable source types (regulator filings, audited financials, primary-source interviews, peer-reviewed research, reputable trade press, advocacy / vendor content clearly labelled), and the verification depth required (high / medium / low — set via the risk register in [Chapter 3](03-the-ai-confabulation-risk-register.md)).
2. **Prompt shape.** The actual prompt that is sent — context, question, source constraints, output format, negative constraints. Build it as a reusable artifact, not a one-off chat message.
3. **Run log.** Which tool, which prompt, which run (date, time, model version where surfaced), and the raw output saved verbatim. The log is the audit trail ([Chapter 5](05-the-research-charter-and-the-research-log.md)).
4. **Disposition.** What the consultant did with the output — accepted into verification, discarded, re-prompted, escalated. Nothing goes to a deliverable un-dispositioned.

The "commissioning" discipline is what lets an engagement partner answer the question *"how did that fact reach the deck?"* in one minute instead of one hour.

### The three prompt shapes you will reuse

Across the five chapters in this module, three prompt shapes carry most of the weight. Learn them by name; keep the skeletons in your prompt library.

#### Shape A — The scoped-claim research prompt (public web)

Used when you need a defensible answer to a *specific* factual question from the public record. The target is one-to-a-few numbered facts with citations, not a free-form narrative.

```
Role: senior research analyst for a management-consulting engagement.

Context:
- Client: {sector / size / geography / business model}
- Engagement charter one-liner: {one line}
- The claim this research supports: "{the exact claim as it would appear
  in the deliverable, with numbers blanked if that is what we are finding}"
- Audience: {C-suite / BU head / board / regulator-facing}

Task:
Establish the fact set required to settle or refine the claim above.

Source constraints:
- Prefer primary sources in this order: regulator filings; company
  audited financials; peer-reviewed research; government statistics;
  reputable trade-press reporting dated within {timeframe, e.g. 24 months}.
- Treat vendor whitepapers, advocacy content, and analyst-firm press
  releases as hypotheses, not facts. Cite them only when nothing more
  primary is available, and flag them as such.

Output:
- A numbered list of specific factual claims, each on its own line.
- For each claim: the exact figure or statement; the primary source
  with a direct URL; the date of the source; a one-sentence note on
  what the source actually says (so I can detect misattribution).
- A final "disagreements" section listing any contradictions found
  across sources.

Negative constraints:
- Do not paraphrase into a report. I need numbered claims with sources,
  not a prose summary.
- Do not fabricate a URL. If the source is not directly accessible,
  say so and name the most specific pointer you can give.
- If a figure appears to be derived from another figure (e.g. a
  market-size estimate built from a bottom-up model), say so and show
  the derivation inputs separately.
```

#### Shape B — The corpus-grounded research prompt (NotebookLM / bespoke RAG)

Used when the question has to be answered against a closed set of client-provided documents — the data room, a set of regulatory filings, an interview transcript bundle. The target is a quoted answer with per-passage provenance.

```
Role: research analyst grounded in the uploaded corpus only.

Instruction:
Answer the following question strictly from the sources provided.
Do not draw on general knowledge beyond those sources. If the sources
are silent or in conflict, say so explicitly.

Question:
"{the specific question, phrased so the answer is a quote-or-silence}"

Output:
- The answer, in one to three sentences.
- For every factual statement in the answer, the source document name,
  the section / page / slide identifier, and the exact quoted passage
  the statement is drawn from.
- A "gaps" section naming the sub-questions the corpus does not answer.
- A "conflicts" section naming the sources that contradict each other
  on sub-points.

Negative constraints:
- Do not summarise or paraphrase without quoting.
- Do not name a source document that is not in the corpus.
- Do not supply a figure the sources do not state verbatim.
```

#### Shape C — The widening-sweep prompt (for landscape and competitive work)

Used to generate a broad candidate set that the consultant will prune. This is the [Chapter 4](04-competitive-landscape-sweep-widen-with-ai-prune-with-judgement.md) workhorse, and a smaller version is also useful early in Chapter 1 when you do not yet know which named sources are even in play.

```
Role: research analyst doing a landscape-widening pass.

Context:
{as in Shape A}

Task:
Give me a flat list of {N, typically 20-30} candidate {entities /
sources / claims / angles} relevant to the research question, drawn
from distinct framing traditions:
- {list 4-6 framings, e.g. direct competitors / adjacent players /
  analogues in other industries / regulator-side view /
  investor-side view / academic-research view}.

For each candidate, one line:
- Name
- Which framing tradition it falls under
- A one-line why-it-might-matter
- A pointer to the most primary public source

Negative constraints:
- Do not pre-structure into a tree or ranked list.
- Do not filter to what you consider the top 5 or 10 - I will prune.
- Flag candidates whose relevance depends on data you cannot verify
  from the public web.
```

### Routing a claim to the right pair of tools

For each claim you need to establish, make two choices before you prompt anything:

1. **Public-web vs. closed-corpus.** If the fact is public — a market size from a regulator, a competitor's disclosed revenue, a statutory requirement from the EU AI Act, a benchmark from a peer-reviewed paper — the first tool is a public-web assistant (Perplexity / Gemini / Claude). If the fact is drawn from the client's data room or an interview corpus you built, the first tool is NotebookLM or a bespoke RAG — and this is the *only* defensible first tool, because the public-web assistants cannot see that corpus and their best guesses will be wrong in domain-specific ways.
2. **Fresh-timeliness vs. depth.** If the claim depends on something recent (within the last few months — a regulation, a quarterly figure, an incident), favour tools with explicit fresh-crawl behaviour (Perplexity Deep Research, Gemini Deep Research with recent browsing). If the claim depends on depth of synthesis across a long literature (a regulatory landscape, a technology maturity read), favour tools whose research-plan step is visible to you (Gemini Deep Research's research plan, Claude's tool-use chain).

Then pick the independent second tool. If the first was Perplexity, the second is Gemini or Claude — not another Perplexity. If the first was NotebookLM on a corpus, the second is either a bespoke RAG that indexes the same corpus differently, or a *direct read of the source document* done by you (sometimes the most honest second tool is reading the PDF). The purpose of the second is to catch the first's failure modes, not to look busy.

### Bespoke RAG over client-provided corpora — the short version

When a client's data room is large (hundreds of documents) and the engagement will interrogate it repeatedly across phases, NotebookLM's per-notebook source limits and feature trade-offs may force a bespoke setup. The depth of RAG engineering lives in the AI Engineering tracks (notably `applied-ai-engineer` and `ai-eval-engineer` — see [`CURRICULUM.md`](../../CURRICULUM.md) for the cross-track pointers). For the consultant, the discipline is simpler and always applies:

- The index is **versioned** — you can name which set of documents was in the index when a given answer was produced, and you can re-run the same prompt against a later version and diff the result.
- The citation discipline is **passage-level**, not document-level — the answer must be traceable to the exact span, not just the file name. This is what makes verification feasible in [Chapter 2](02-source-triangulation-and-the-verification-loop.md).
- The prompt forces **ground-or-abstain** — if the index has no passage supporting the answer, the output says so rather than falling back to general knowledge. Hallucinated grounding (the model citing a passage that does not contain the claim) is specifically what the triangulation step catches.

If the RAG is not providing those three properties, treat it as a public-web assistant with a smaller web — i.e., the same confabulation risks, with the same triangulation requirement.

### Model-version and run metadata

The specific model version matters for reproducibility and audit. When a tool surfaces the model name and version (e.g., Claude's model identifier in the API; Gemini's version in the UI), capture it in the run log. Where the tool does not surface a version, record the tool name, the subscription tier, and the date of the run. Six months later, when a partner asks "did we use the current-generation model for this?", you want to answer in ten seconds.

The research log in [Chapter 5](05-the-research-charter-and-the-research-log.md) is where this metadata lives. It is not clerical hygiene — it is what lets the engagement partner, the client's legal counsel, and a hostile regulator each audit the provenance of a client-facing claim.

## Example: a two-tool triangulation on one load-bearing fact

Return again to the mid-market retailer whose CDO asked *"should we invest in AI for merchandising, and if so, where?"* The retained issue tree ([mod-102/01](../mod-102-hypothesis-driven-consulting-with-ai-copilots/01-issue-trees-and-driver-trees-with-ai-generated-candidate-branches.md) worked example) has *demand forecasting* as a branch. One of its leaves is: *What is the realistic lift from AI-driven demand forecasting on markdown rates at retailers of similar shape?*

The deck will say something of the form: *"Peer retailers deploying AI demand-forecasting report markdown reductions in the range of X–Y percentage points over Z months."* That sentence has to be defensible.

**Routing.** Public-web claim; timeliness matters because the retailer market has moved; depth matters because you need to span multiple peer disclosures and peer-reviewed research.

**First tool: Perplexity Deep Research.** Prompt is Shape A, scoped to *disclosed markdown-rate improvements attributable to AI demand forecasting at mid-market retailers with 500–5000 SKUs over the last 36 months; primary preference for retailer press releases on their own earnings calls, peer-reviewed operations-research papers, and reputable trade press*. Save the output as `research/forecast-markdown/perplexity-run-1.md`.

**Second (independent) tool: Gemini Deep Research.** Same prompt, pasted verbatim into a fresh session. Save as `research/forecast-markdown/gemini-run-1.md`.

**Compare on the source side, not the summary side.** Walk the two outputs looking for agreement and disagreement on *specific figures* and on *specific source documents*:

- Where both reports cite the same retailer earnings-call paraphrase with different percentage figures — flag; the number is contested and you need to read the actual earnings call (Chapter 2's verification loop).
- Where both reports cite *different* retailer earnings calls (two different companies) with similar-shape figures — treat as independent corroboration; you now have two primary-source anchors, not one.
- Where only one report cites a vendor whitepaper claiming a large improvement — flag; the whitepaper is advocacy; keep only if a primary source corroborates and lower the prominence of the number in the deck.
- Where the two reports agree on a figure but the citation in one or both does not resolve to the claimed source — flag hard; this is a likely fabrication and the figure does not reach the deck ([Chapter 3](03-the-ai-confabulation-risk-register.md)).

**What the consultant now has.** Not an answer. Two parallel, independent drafts, with a flagged set of specific primary sources to read in the verification loop. The claim that will appear in the deck is the one that survives both the triangulation and the verification — stated, honestly, with the primary source cited in the exhibit footnote.

**What the consultant does not do.** Paste the Perplexity paragraph into the deck. Paste the Gemini paragraph into the deck. Paste either report's citation list as the exhibit footnote. Any of those shortcuts is how AI-generated facts get into deliverables un-verified; the sign-off chain in [`mod-109`](../../mod-109-honest-uncertainty-and-anti-hallucination/) is explicit that this is the failure mode the honest-uncertainty discipline exists to prevent.

## Summary

- The AI research-assistant stack is plural on purpose. Perplexity, Gemini, Claude, NotebookLM, and bespoke RAG have different retrieval surfaces, synthesis depths, provenance granularities, and private-data postures. Route the job to the right tool, not the familiar one.
- The bar is triangulation across at least two *independent* tools before any client-facing claim. "Independent" means different model provider or different retrieval stack; two prompts to the same system are not a triangulation.
- "Commissioning" is a four-part act: research brief, prompt shape, run log, and disposition. The commissioning discipline is what lets a partner audit how a claim reached the deck.
- Three prompt shapes carry the module: scoped-claim research prompt (public), corpus-grounded prompt (closed), widening-sweep prompt (landscape). Keep the skeletons; adapt the context.
- Compare two triangulated outputs on the *source side*, not the summary side. Agreement with distinct primary sources is corroboration; agreement with the same (potentially wrong) upstream source is not.
- Model-version and run metadata belong in the research log so the audit question — *how did that claim get here?* — has a one-minute answer.
- [Chapter 2](02-source-triangulation-and-the-verification-loop.md) picks up the verification loop that drives the triangulated output back to primary sources and into exhibit footnotes.
