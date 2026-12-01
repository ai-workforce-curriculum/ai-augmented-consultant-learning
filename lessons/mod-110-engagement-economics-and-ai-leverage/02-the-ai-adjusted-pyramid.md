# Chapter 2 — The AI-Adjusted Pyramid: Staffing Design Under Co-Pilot Leverage

> *The pyramid is not vanishing; it is deforming. Some analyst work moves to AI co-pilots, some analyst work stays with a smaller analyst pool, consultants absorb some former analyst responsibilities, and the ratios rebalance. Chapter 2 is the staffing-design chapter: how to draw the new pyramid for a specific engagement and defend it against procurement.*

## Motivation

In 2026, procurement has read the trade press and heard the claim that "AI will cut consulting work in half." They will not ask the consultant whether the claim is true; they will ask the consultant why the SOW still proposes nine people. The answer that wins the engagement is not "the claim is wrong"; the answer that wins the engagement is a specific, plausible pyramid for *this* work, with AI co-pilot capacity named per phase, with the residual human roles justified, and with the resulting price defended with the same precision the firm has always used.

This chapter is the staffing-design surface of that answer. It names which analyst work is genuinely AI-substitutable today (per the jagged frontier read in `mod-109` Chapter 7), which is AI-augmented but not substituted, which is consultant-level work pulled down to AI instead, and what the resulting ratios look like for the three canonical engagement shapes from Chapter 1. Chapter 3 then turns this into a WBS and burn plan; Chapter 4 defends the pricing.

The chapter deliberately does not claim a universal new ratio ("the pyramid is now 1-1-2-2 + AI"). The honest statement is that the new ratio depends on the engagement's work mix and the firm's current AI stack maturity. The method — not the number — is what the consultant has to carry.

## Core concepts

### What AI co-pilots actually substitute at the analyst level

The jagged-frontier reading from `mod-109` Chapter 7 is the controlling read. Three categories of former-analyst work fall on three sides of the frontier.

- **Genuinely substituted.** Work the AI co-pilot can do credibly end-to-end with light human verification. First-pass desktop research sweeps (per `mod-103`), first-pass interview coding on clean transcripts (per `mod-104`), first-pass code and model scaffolding for well-scoped quantitative work (per `mod-105`), first-pass slide bodies on known patterns (per `mod-106`), first-pass workshop pre-reads on familiar formats (per `mod-107`). These were historically analyst-weeks; they are now analyst-hours or AI-hours plus consultant-review-minutes.
- **Augmented but not substituted.** Work where the AI accelerates the analyst but does not replace them. Primary-source triangulation and verification (the verified-numbers discipline from `mod-109` Chapter 2 means the human remains the signature on every claim), sizing debates where the choice of methodology is the work, interview synthesis where the raw-quote-level provenance matters, and modelling where the engagement-specific context is thick and the model lacks grounding. The analyst's day here speeds up perhaps 20–40%; it does not evaporate.
- **Still outside the frontier.** Work that the AI harms more than it helps. Novel-methodology work, judgement calls on which number to trust when two primary sources disagree, client-specific storyline shaping, workshop live-facilitation decisions. These remain human work — and importantly, they are often the work the consultant and manager were already doing, not the analyst.

The staffing implication is specific. The analyst pool shrinks by the fraction of the engagement's historical analyst-weeks that fall into the first category. For a strategy diagnostic as of 2026, that fraction is credibly 30–50% on the research and first-draft surfaces; it is credibly 10–20% on the verification and context-heavy synthesis surfaces. The engagement-specific math is the exercise, not the industry-average claim.

### The three ways the pyramid actually deforms

Not every AI-adjusted engagement deforms the same way. Three distinct patterns recur in current firm experimentation; a consultant should be able to name which one the engagement is using.

- **The thin-base pyramid.** 1-1-3-2 + AI co-pilot capacity. Half the analyst seats removed; the remaining analysts cover the augmented-not-substituted work and the sign-off chain on the AI-produced drafts. Suitable when the engagement work mix is heavy on substituted categories (a research-heavy benchmarking engagement, a quick-turn landscape sweep).
- **The compressed middle pyramid.** 1-1-2-3 + AI co-pilot capacity. One consultant and one analyst removed; the manager picks up some former-consultant workstream oversight, the remaining consultants cover more workstreams, and AI picks up first-draft work across the stack. Suitable when the engagement work mix is split evenly across the frontier and the firm's AI stack is mature enough to be trusted across phases.
- **The constant-headcount pyramid.** 1-1-3-4 unchanged, with AI co-pilot capacity added and the deliverable broadened. The same team, with AI, ships more scope in the same calendar — an eight-week diagnostic that now covers twelve weeks' worth of research-and-synthesis depth. Suitable for competitive engagements where the firm is defending the engagement against a lower-priced AI-heavy bid by demonstrating more depth, not a lower price.

Each shape has a different procurement conversation and a different pricing defence. A thin-base pyramid at a slightly lower price shows savings; a compressed middle at the same price shows preserved margin with preserved depth; a constant-headcount at the same price shows more scope. Chapter 4 is the defence; Chapter 2 is the choice.

### How AI co-pilot capacity is costed

A key point procurement will press on: if AI is doing the work, why isn't the price lower? The honest answer has three parts, each with a line item the engagement can defend.

- **AI-stack cost is real.** Enterprise licences for the frontier models (Anthropic Claude Enterprise, OpenAI ChatGPT Enterprise / API, Google Gemini Enterprise), the deep-research tools (Perplexity Enterprise, Elicit, specific industry databases with AI overlays), the vector-store / RAG tooling, and the firm's internal AI platform all carry per-seat or per-usage costs. A strategy-firm estimate in the current public literature runs in the hundreds to low thousands of dollars per consultant per month across the stack; the engagement absorbs a share proportional to its team size and intensity. <!-- needs-research: current published per-seat enterprise pricing for Claude Enterprise, ChatGPT Enterprise, Gemini Enterprise for 2026; cite primary vendor pricing pages where available -->
- **Verification labour is real.** Every AI output is a draft (per `mod-109` Chapter 1). The engagement that uses AI heavily spends material time on verification. The verification is consultant-level work in the thin-base pyramid (because analysts have been reduced), which is more expensive per hour than the analyst work it replaced. The net hour savings is positive but smaller than the raw substitution math suggests.
- **AI-related overhead is real.** Prompt libraries, engagement-specific AI inventories (per `mod-108` Chapter 7), model-choice decisions per phase, demo-discipline passes (per `mod-109` Chapter 3), and the sign-off chain (per `mod-109` Chapter 5) are all engagement-level overheads that did not exist in the pre-AI pyramid. The firm amortises some across engagements; the rest sits in the engagement's manager and consultant time.

A defensible SOW line-item structure makes the AI-stack cost visible rather than hiding it inside the rate card. A client who sees "AI tooling allocation: $18K across eight weeks" understands where the value is coming from and where the cost is going; a client who sees only the headline hours wonders why the headcount matters.

### Preserving apprenticeship under a thinner pyramid

The pyramid in Chapter 1 does two jobs simultaneously: produce the deliverable and train the next generation. An AI-adjusted pyramid that cuts analyst seats without replacing the apprenticeship surface is signing up the firm for a six-year principal shortage. The design choices that preserve apprenticeship under thinner staffing:

- **Keep remaining analysts on the verification-and-judgement surface, not the mechanical-draft surface.** The analyst who verifies AI outputs against primary sources is learning the primary-source landscape, the methodology bar, and the model's failure modes — all of which are what makes a future consultant. The analyst reduced to "running the AI prompts and pasting outputs" is learning nothing.
- **Explicitly budget consultant time for analyst mentorship.** In the thin-base or compressed-middle pyramid, the ratio of senior to junior guidance shifts in favour of the junior; use that ratio. Weekly 1:1s, workstream reviews, and written feedback on verification work are the apprenticeship surface, not casual osmosis.
- **Rotate analysts across the frontier.** An analyst who only ever verifies AI-generated research sweeps is learning only one category of verification. Rotate across research, modelling, interview synthesis, and deliverable craft so each analyst builds the breadth that the pre-AI pyramid gave them by default.
- **Cross-engagement second-reader pairings.** Pair an analyst on this engagement with an analyst on another to co-review the hardest verification work. The firm's methods-and-tools partner can run this; `mod-109` Exercise 1's stretch goal flags it.

Firms that treat the AI-adjusted pyramid as a cost play without the apprenticeship design will see the consequence in 2030–2032 when the current analyst cohort becomes the current manager cohort and realises it was never trained on the judgement surface.

### How the three engagement shapes deform specifically

The three canonical pyramid variants from Chapter 1 deform differently under AI leverage.

- **Strategy diagnostic (classical 1-1-3-4, eight-to-twelve weeks).** The thin-base pattern is the most defensible first move: 1-1-3-2 with AI capacity in the research and first-draft phases, analysts concentrated on verification and primary-source work. Price decreases ~10% from list, hours realisation stays at ~95%, contribution margin improves because AI-stack cost is lower per billable hour than the removed analyst cost. This is the shape that clears procurement without costing the firm.
- **Due diligence (classical 1-1-2-6, three-to-six weeks).** More aggressive substitution: 1-1-2-3 with heavy AI use on the commercial-file read, the management-pack synthesis, and the market-sizing draft. The verification work becomes the analyst's day; the pace of the engagement makes this the hardest shape to compress safely, and firms that have over-compressed here have shipped IM-level findings with AI-confabulated numbers (`mod-109` Chapter 2's risk register applies with full force). <!-- needs-research: document two or three specific public cases of AI-substituted diligence work producing findings errors, to attach to Chapter 2's cautionary read -->
- **Transformation / implementation (classical 1-2-4-6 or 1-3-6-8, multiple months).** The hardest to deform because implementation work has the thickest engagement-specific context. Thin-base substitution of 10–20% is credible; more than that typically breaks because the AI stack cannot carry the client-specific institutional knowledge across multiple workstreams. The common pattern is instead the compressed-middle variant: a steady team, with AI concentrated on the cross-cutting content work (comms, change-management artefacts, workshop pre-reads) rather than the core implementation.

Each shape has a different vocabulary with the client. Clients buying a strategy diagnostic are more tolerant of a leaner pyramid in exchange for a slightly lower fee; clients buying a transformation are more concerned about the implementation team's continuity and institutional memory. The consultant tailors the pyramid to the engagement, not to the trade-press headline.

### Defending the pyramid against procurement

Procurement will ask three specific questions. Rehearse them.

- **"Why does this engagement still have nine people when AI can do most of the work?"** Answer: name the fraction of the work that is in each frontier category, cite the Dell'Acqua *et al.* read as the empirical anchor, and show the pyramid design that corresponds to this specific work mix. Do not argue the premise; honour it, then specialise it.
- **"Your competitor's bid has four people. Why are you charging for nine?"** Answer: ask what the competitor's bid assumes about verification depth, sign-off chain, and AI-stack scope. If the competitor has not priced in verification labour, their engagement will ship AI-confabulated findings and the client will discover the gap late. The firm's bid is priced to the honest shape of the work; procurement can choose the risk.
- **"Can you guarantee the same deliverable at a 30% lower price if we agree AI does more?"** Answer: name the specific deliverable component that would shrink or disappear at the lower price (fewer interviews, no primary-source triangulation on sizing, a thinner workshop series, a lighter sign-off chain), not a vague "yes, AI handles it." The client who hears a specific trade is empowered; the client who hears a vague guarantee is being set up for a disappointment.

The common structure across the three answers: do not pretend AI has not changed the pyramid, and do not pretend AI has deleted the pyramid. Name the specific change, specific to this engagement, with specific trade-offs the client can choose.

## Example: the baseline engagement, AI-adjusted

Return to Chapter 1's eight-week strategy diagnostic for the mid-market industrial distributor. Original pyramid: 1-1-3-4 at $800K list / $916.8K rate-card value.

A thin-base AI-adjusted version:

| Level | People | 8-week hours | Illustrative rate | 8-week billing |
|---|---|---|---|---|
| Partner | 1 | 96 | $900/hr | $86.4K |
| Manager | 1 | 256 | $600/hr | $153.6K |
| Consultants | 3 | 864 | $450/hr | $388.8K |
| Analysts | 2 | 576 | $250/hr | $144.0K |
| AI-stack allocation | — | — | — | $18.0K (explicit line item) |
| **Total billable** | **7 humans + AI** | **1,792** | | **$790.8K** |

Two analyst seats removed; AI-stack allocation of $18K added as an explicit line item ($2.25K/week × 8 weeks across the stack). Total hours drop by ~24% (from 2,368 to 1,792); total billing drops by ~14% (from $916.8K to $790.8K). The engagement is now priced at $720K (vs. $800K before) — a 10% price reduction that clears procurement.

The consulting-hours plan has to cover the added verification burden on the thin-base shape; each consultant now carries ~10–12 hours/week of verification oversight that was previously an analyst's work. The contribution margin on this engagement is similar to or slightly better than the pre-AI version because the removed analyst cost was higher per billable hour than the added AI-stack cost; this is the firm's incentive to adopt the pattern.

Compare to a hypothetical competitor bid at $500K with four people (1-1-1-1 + AI). The competitor's bid is 30% below the firm's — but the competitor has not priced in verification labour, and their engagement is likely to miss the firm's standard sign-off bar. Procurement is making a quality-vs.-price choice, not a price-only choice; the firm's defence is to name that choice clearly.

## Summary

- The AI-adjusted pyramid is a rebalancing, not a deletion. The specific rebalancing depends on the engagement's work mix along the jagged frontier (`mod-109` Chapter 7) and the firm's AI stack maturity.
- Three recurring AI-adjusted shapes: thin-base, compressed middle, constant headcount with broader scope. Each fits a specific engagement shape and a specific procurement conversation.
- AI-stack cost, verification labour, and AI-related overhead are real line items; a defensible SOW surfaces them explicitly rather than hiding them in the rate card.
- Preserving apprenticeship under a thinner pyramid requires deliberate design — keep remaining juniors on judgement-surface work, budget mentorship time, rotate across the frontier, use cross-engagement pairings.
- Each of the three canonical engagement shapes (diagnostic, DD, transformation) deforms differently; the method is engagement-specific, not industry-average.
- Defending the pyramid against procurement means honouring the premise ("AI changes things") while specialising to this engagement ("here is the specific change, with specific trade-offs").
- The baseline engagement in this module's running example moves from 1-1-3-4 at $800K to 1-1-3-2 + AI at $720K, with a specific $18K AI-stack line item and preserved contribution margin.
