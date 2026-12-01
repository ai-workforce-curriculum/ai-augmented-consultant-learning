# Chapter 1 — Issue Trees and Driver Trees with AI-Generated Candidate Branches

> *The model widens. The consultant carries the governing thought and decides what is in the tree.*

## Motivation

Issue trees and driver trees are how consultants translate a client question into a structure that can be worked. The classical move — write the question at the root, split it into mutually exclusive, collectively exhaustive branches, recurse until each leaf is testable — is foundational and is assumed from Minto, Rasiel, and Cosentino (see [`mod-101/02`](../mod-101-role-ladder-and-engagement-contract/02-the-operating-contract-classical-canon-plus-ai-augmented-specifics.md) and [`PREREQUISITES.md`](../../PREREQUISITES.md)). What is new is that a modern AI co-pilot will happily generate a six-branch tree in thirty seconds. That is a trap.

The trap has two shapes. In the first, the consultant accepts the model's first tree, moves on to analysis, and three weeks later discovers the branches overlap (not MECE in the ME sense) or miss a whole dimension the client cared about (not MECE in the CE sense) — the tree looked clean because the model wrote prose fluently, not because the structure was right. In the second, the consultant uses the model as a brainstorming partner, generates nine candidate branches, and keeps all nine as "comprehensive" — the tree becomes a to-do list, the governing thought goes missing, and the engagement burns weeks on branches that are not load-bearing. Both are the same failure: the model's drafts were treated as answers rather than as candidates. Dell'Acqua *et al.* on the jagged frontier is the empirical version of this — AI's biggest performance delta on complex, part-qualitative work is **confidence without accuracy**, and tree-making is exactly that shape of task.

This chapter is the discipline for using an AI co-pilot to build trees that pass a real MECE test. The core move is **widening then pruning with a governing thought**. The model widens. The consultant decides the root question, carries the governing thought the tree must support, and prunes.

## Core concepts

### The two tree types, briefly

- **Issue tree.** The client's question at the root. Children are the sub-questions that, if answered, answer the root. Used for *diagnostic* work — "why is this happening?", "should we do this?", "what is going on?". The leaves are testable sub-questions, not answers. Pyramid order is top-down.
- **Driver tree.** A target metric at the root. Children are the levers that move it, broken out by an identity (e.g., `Revenue = Units × Price`; `Margin = Revenue – COGS – Opex`). Used for *quantitative* diagnosis and option-sizing — "where is the margin going?", "which levers move the metric the most?". The leaves are quantities a specific analysis will put a number on.

Most engagements use both: an issue tree for the overall question, with one branch exploded into a driver tree where the analysis needs to put numbers on things. [`mod-105`](../mod-105-ai-augmented-quantitative-analysis-and-modelling/) specialises the driver-tree math; this chapter owns the structure-building.

### MECE, the two tests the model fails at

MECE (Mutually Exclusive, Collectively Exhaustive) is the structural quality bar. It has two independent failure modes, and AI drafts fail them in different ways.

- **ME failure — overlapping branches.** Two branches cover the same thing with different words. Classic: a growth tree that splits into *customer acquisition* / *customer retention* / *pricing*, and then under *customer acquisition* lists a sub-branch *lapsed-customer re-acquisition* — which overlaps with *retention*. AI drafts over-generate with synonyms and near-duplicates; the model is rewarded for fluency and completeness, not disjointness. The pattern you will see: branches whose names are interchangeable when you squint.
- **CE failure — missing dimensions.** A whole chunk of the problem has no branch. Classic: a cost tree that splits only into the line items currently in the client's P&L and misses off-balance-sheet drivers (regulatory, FX, scope-of-service changes). AI drafts default to the most commonly discussed structure in the training distribution; the specific dimension this client cares about may be underrepresented or absent, especially if it is recent, private, or particular to their business.

The MECE test the consultant runs is explicit, written down, and done in both directions:

1. *Can any two leaf branches be merged into one sentence?* If yes, ME fails there.
2. *Is there a plausible driver of the root that lives in none of the branches?* If yes, CE fails there.

The AI co-pilot's role is not to pass this test for you. It is to widen the candidate set so *you* can run the test and see where it would otherwise have failed silently.

### The governing-thought rule

Every tree has a governing thought — the one sentence the consultant believes about the root question before the analysis. It is not the answer (that comes at the end of the engagement); it is the **current best hypothesis**, in Minto's and Rasiel's sense. The branches of the tree are chosen because they are what, if investigated, would either confirm or disconfirm that governing thought.

The AI co-pilot does not know your governing thought. It will generate branches that cover the *general* shape of the root question, drawn from the training distribution of similar questions. That generality is exactly its value in the widening phase — the model surfaces candidate branches you had not thought of, including ones that are relevant to the client but orthogonal to your current hypothesis. In the pruning phase, the governing thought is the scalpel. Branches that could not meaningfully change your view of the governing thought — regardless of what the analysis found — do not earn a slot.

The failure mode here, again from Dell'Acqua, is **accepting model confidence**. If the model writes a persuasive paragraph about why "digital maturity" is a load-bearing branch, you need to ask whether, if you did the analysis on digital maturity and learned the client was mid-tercile, your view of the root question would change. If the answer is no, the branch does not belong in the tree. Keeping it because the model's paragraph was convincing is the jagged-frontier trap.

### The widen–prune–structure loop

The operational loop is three passes.

- **Widen.** Give the model the root question, your context, and a request for N candidate branches per level — ask for more than you expect to keep. In practice: 8–10 top-level candidates; 4–5 children per candidate branch you provisionally retain. Explicitly ask for branches *from different framing traditions* (profitability tree, market-structure tree, capability tree, decision tree, stakeholder tree) so you are not just getting N variations of one framework Cosentino would have taught you.
- **Prune.** Apply the governing thought and the ME test. Reject branches that overlap (merge or drop); reject branches that would not change your view of the governing thought regardless of findings (keep them in a parking-lot list for a subsequent engagement, not the current tree). You are pruning *to the tree you will actually work*, which is typically 3–5 top-level branches and 2–4 children each.
- **Structure.** Apply the CE test. Walk the tree bottom-up: if every leaf came back with its answer, would the aggregated findings cover the root question? If not, name the gap, add the missing branch, and re-run the ME test on the enlarged tree. This is also where you decide the *testability* of the leaves — a leaf that cannot be answered by analysis you can commission this engagement is not a leaf, it is an assumption, and it belongs in the assumptions log, not the tree.

The loop is deliberately asymmetric: the model's contribution is concentrated in the widen pass; the consultant's is concentrated in the prune and structure passes. The common beginner mistake is to let the model do all three — accepting the first tree, which has not been pruned to the governing thought and has not been CE-tested against the client's specific context.

### A disciplined prompt shape for the widen pass

The widen-pass prompt has four parts. It is worth building muscle memory for all four, because omitting any one silently degrades the widening.

1. **Client-specific context.** Who the client is (sector, size, geography, business model), what the engagement is, what you already know. The more specific, the less generic the branches. Omitting this is the fastest way to a tree that would fit any client.
2. **Root question — verbatim.** State the governing question literally. Do not paraphrase; the model will drift toward what paraphrases sound like. If the client's phrasing is ugly, keep it ugly — the branches have to answer *their* question.
3. **Widening ask.** Request N candidates (concrete number — say 10), request them *from different framing traditions*, and request a one-line *why* for each (what makes that branch load-bearing to the root question, under what assumption). The *why* makes the prune pass faster and keeps the model from hiding weak branches behind confident phrasing.
4. **Negative constraints.** "Do not pre-structure into a tree; give me a flat list." "Do not use my current hypothesis — I will prune for that." "Flag any branch that depends on data you cannot verify." These constraints prevent the model from doing your job for you.

A skeleton you can keep in a prompt library:

```
Context: {client sector / size / business model / the engagement charter one-liner}
Root question: "{verbatim client question}"

Give me 10 candidate branches from different framing traditions
(profit/economics tree, capability tree, market-structure tree,
stakeholder/decision tree, operations tree, regulatory tree,
timing/sequencing tree — mix). Flat list, do not pre-structure.

For each, one line: "This branch is load-bearing because ___,
under the assumption that ___."

Flag any branch whose weight depends on data I cannot verify
in this engagement.

Do not use any specific hypothesis I may hold. I will prune for
that myself.
```

The prompt looks pedestrian. It is deliberate: you are using the model as a *widening instrument*, not an answer generator. Models trained on reasoning datasets (Anthropic, OpenAI, Google) all do this well when given room; the failure is prompts that ask for "the tree" and accept whatever the model produces.

### Pruning with the three questions

Pruning is the step where the governing thought comes in. For each candidate branch from the widen pass, ask three questions in sequence:

1. **Governing-thought relevance.** If I investigated this branch and found strong evidence, would my view of the root question change? If no, it is a parking-lot branch — real, but not for this engagement.
2. **ME against retained branches.** Does this branch share more than ~10% of its scope with another retained branch? If so, decide: merge, or re-cut the overlap into a new axis.
3. **Testable-leaf reachability.** Can I imagine the analyses (interviews, numbers, documents) that would answer this branch within the engagement's time and budget? If not, either rewrite the branch to be testable or route it to the assumptions log.

The output of the prune pass is a 3–5-branch provisional tree with every retained branch having (a) a one-line *why*, (b) a MECE-passing partition across siblings, and (c) a path to testable leaves.

### Structuring with the CE loop

The CE test is harder than the ME test, because missing dimensions do not look like anything — they look like the absence of a branch, which is invisible by construction. Three practical moves counter this.

- **Walk the tree bottom-up pretending every leaf returned a strong answer.** Write the aggregated conclusion in a sentence. If that sentence does not answer the root question — or, more commonly, if that sentence answers the root question but a hostile reviewer would say *"you did not address X"* — X is the missing branch.
- **Run a "what did we not ask the model" prompt.** After pruning, prompt the model again with the retained tree and the root question, and ask: *"What load-bearing branches are missing from this tree that a thoughtful outside reviewer would flag?"* The model is better at critiquing an existing tree than at generating a complete one from scratch — the critique pass surfaces CE gaps the widen pass missed. (See Chapter 4 for the full sceptic-prompt discipline; this is a narrow case of it.)
- **Name the client-specific landmines.** For this client, this sector, this moment — what are the things that *always* come up and would embarrass you if they were not in the tree? Regulatory posture, FX exposure, a specific lawsuit or policy, a known board obsession. These rarely come from the model; they come from your intake notes and conversations with the engagement partner. Add them explicitly before you accept the structure.

### Where the model stops — the governing-thought carry

The one thing the model will not do — reliably — is tell you what the governing thought should be. Minto makes this point explicitly: the pyramid is written *from* a governing thought you already hold. Rasiel makes it in cadence form: the morning hypothesis review is the ritual of carrying a view into the day's work. The AI co-pilot is useful at every other step; the governing thought is yours.

In practice, this means:

- Write your governing thought down, in one sentence, *before* you prompt the model. The prompt itself does not include the governing thought (as noted above — negative constraint). You keep it in your notebook; you prune against it.
- Do not let the model generate your governing thought by being asked "what do you think?" — the answer will be a well-constructed consensus view of the general shape of the problem, uninformed by what this specific client and this specific engagement actually need. The governing thought is a judgement call, in Likierman's sense: observable in choices, not derivable from the training distribution.
- Revise the governing thought as evidence arrives, not before. Chapter 5's end-of-day sanity check is where you ask whether the day's findings should move the governing thought and, if so, which branches of the tree now need to be re-pruned.

## Example: a mid-market retailer's merchandising AI question, widened then pruned

Return to the Chapter 1 example from [`mod-101/01`](../mod-101-role-ladder-and-engagement-contract/01-level-30-scope-and-the-ladder-around-you.md). The CDO of a mid-market retailer has asked: *"should we invest in AI for merchandising, and if so, where?"* Your engagement team is you plus one analyst; the deliverable is a go / no-go memo and a six-month pilot plan in eight weeks.

**Governing thought (written, held by you, not shared with the model yet):** *The client should invest in AI in merchandising, but only in demand-forecasting and assortment-planning this year, deferring price-optimisation and supplier-negotiation until the data foundations are in place.*

**Widen pass (model prompt as above; 10 candidate branches requested).** The model returns (abbreviated):

1. Demand forecasting — why: direct lever on inventory and markdowns.
2. Assortment planning — why: AI shows real productivity gains in SKU rationalisation.
3. Dynamic pricing — why: elasticity models mature; competitors deploying.
4. Supplier negotiation support — why: analyst-scale legwork well-suited to AI.
5. Customer personalisation — why: engagement/retention lever.
6. Store-level clustering — why: localisation of assortment drives margin.
7. Markdown optimisation — why: direct P&L lever, data usually exists.
8. Visual merchandising / planogram — why: image-model use case.
9. Workforce / labour scheduling in-store — why: AI-forecast adjacent use.
10. Data foundations (master data, feeds) — why: enabling layer, often the gate.

Each has a *why*; the model flagged (3) dynamic pricing and (4) supplier negotiation as *dependent on data you cannot verify this engagement* — honest caveat.

**Prune pass.** Apply the three questions:

- Governing-thought relevance. (1) demand forecasting, (2) assortment, (7) markdowns, (10) data foundations — all move my view of the governing thought regardless of what the analysis finds. (5) personalisation — would not change the memo's recommendation for *merchandising*; park it. (8) visual merchandising / planogram — real but immature at the client's scale; park. (9) labour scheduling — not merchandising; out of scope.
- ME against retained branches. (7) markdowns is a subset of (1) demand forecasting on some readings; decide to keep them separate because the client has an identified markdown problem the CDO flagged in intake, so they are different levers in this engagement. (3) dynamic pricing and (4) supplier negotiation — deliberately keep both as retained candidates to be CE-tested, even though my governing thought defers them.
- Testable-leaf reachability. (10) data foundations needs a lightweight maturity assessment, feasible. (1), (2), (7) reachable. (3), (4) feasible to scope at pilot-plan altitude, not at diagnostic depth — mark as *scope-to-pilot-plan branches*.

**Retained tree (provisional):**

- Should we invest in AI in merchandising?
  - Demand forecasting (deep this engagement)
  - Assortment planning (deep this engagement)
  - Markdowns (deep this engagement)
  - Pricing and supplier negotiation (pilot-plan altitude only)
  - Data foundations (enabling-layer check)

**CE loop.** Walk bottom-up: if every leaf returned a strong *yes*, the memo's conclusion would be: "invest in AI in merchandising, prioritised in forecasting / assortment / markdowns with a pilot-plan altitude on pricing and supplier negotiation, contingent on data-foundation readiness." A hostile reviewer would ask: *"what about workforce impact, change-management load, vendor-selection posture, and risk?"* The first three are engagement-scoped change framing ([`mod-111`](../mod-111-change-management-for-client-side-ai-adoption/)) and policy ([`mod-108`](../mod-108-client-side-ai-policy-and-vendor-selection/)) — they are *not* missing branches of *this* tree, but they are commitments the memo must make. The last — risk — is partly in-tree (data foundations) and partly cross-cutting; add a risk dimension as a column that cuts across every branch rather than as a new branch.

**Structure (final):** five branches above, with risk as a cross-cutting column in the eventual exhibit. Each branch has 2–4 testable leaves — the workplan the analyst will execute against, with you commissioning numbers in [`mod-105`](../mod-105-ai-augmented-quantitative-analysis-and-modelling/) and research in [`mod-103`](../mod-103-ai-augmented-research-and-competitive-intelligence/).

**What the model did and did not do.** It widened to ten candidates in thirty seconds; it flagged two for data-availability risk; it did *not* know that markdowns were a CDO-named problem (you did, from intake); it did *not* know your governing thought (deliberately withheld); it did *not* produce a CE-complete tree first-shot (you added the risk-column cut in the CE loop). The tree is better than the model's first draft; the prune and structure passes were human judgement work the model accelerated but did not replace.

## Summary

- Issue trees and driver trees are the analysis-phase backbone. MECE is the structural bar. AI drafts fail both the ME test (synonymy, near-duplicate branches) and the CE test (missing dimensions the model's training distribution underweights).
- The operational loop is three passes: *widen* with the model (8–10 candidate branches from different framing traditions, each with a one-line *why*); *prune* against the governing thought and the ME test; *structure* with a CE loop that walks the tree bottom-up and names what a hostile reviewer would flag as missing.
- The widen-pass prompt has four parts: client-specific context, root question verbatim, widening ask with framing diversity, negative constraints (no pre-structuring, no use of your hypothesis). Build muscle memory for all four.
- Pruning asks three questions per candidate branch: governing-thought relevance, ME overlap against retained branches, testable-leaf reachability.
- The CE loop uses a critique-pass prompt against the retained tree and names client-specific landmines that rarely come from the model.
- The governing thought is not the model's to generate. Hold it in the notebook; prune against it; revise it from evidence, not from model confidence.
- The next chapter operates the same widen–prune discipline on SCQA storylines for the deliverable's first paragraph.
