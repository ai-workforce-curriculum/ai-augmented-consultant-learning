# Chapter 4 — The AI-Disclosure Norm with the Client

> *The consultant tells the client how AI is in the engagement loop, honestly: specific enough that the client can judge the work, bounded enough that AI does not either over-claim capability or under-claim the consultant's own authorship.*

## Motivation

A client who hires a consulting firm pays for two distinct things: an **engagement** (a specific piece of advisory work, delivered to a specific decision) and a **relationship** (a defensible answer to the question "how was that work actually done"). The relationship question used to be answered by the firm's reputation and the partner's track record. In 2026, with AI co-pilots embedded in every engagement phase, the relationship question has an additional surface the client cares about: *what role did AI play in producing this deliverable?*

Three failure modes cluster at this surface:

- **Over-claiming AI capability.** The firm pitches the engagement as "AI-powered" in ways that imply more automation and less human judgement than actually operates. The client discovers the shape of the real workflow and either loses faith in the firm or — worse — accepts the overclaim and under-invests in its own in-house build. This is the pattern Dell'Acqua *et al.* and the AI-at-work literature (Chapter 7) warn about: the illusion of productivity that is actually a careful human-plus-model workflow being represented as the model doing the work.
- **Under-claiming the consultant's own authorship.** The firm hides AI use entirely — "no AI was used in producing this deliverable" or the omission equivalent. The client later learns otherwise (via a procurement conversation, a vendor DPA, or a direct question). The consultant is now in the position of having concealed a fact the client would have wanted to know, which is structurally worse than any AI-use fact itself.
- **Technically-true vacuous disclosure.** The firm says "we use AI across our engagements" at engagement start and never specifies what that means. The disclosure is unfalsifiable; it does not inform the client's decisions about data-sharing, source-review, or acceptance. The client's governance, legal, and SecOps teams are not armed to do their jobs on the client side.

The norm this chapter installs is **honest, specific, bounded disclosure, repeated at three engagement moments**: at kickoff (disclosing the engagement-time AI stack and policy), mid-engagement (disclosing any material change or incident), and at handover (disclosing the final AI inventory and the provenance of each deliverable). The disclosure is written in the consultant's voice, not the firm's legal-and-marketing voice, because the engagement surface the disclosure addresses is the engagement surface, not the firm-wide marketing one.

EU AI Act Article 50 (transparency obligations for providers and deployers of AI systems in consumer contexts) and the NIST AI RMF (Govern function, GV-5 transparency controls) each name disclosure as a load-bearing control; the disclosure norm in this chapter implements them at engagement scope. The vendor-side documentation and the firm-side AI-inventory artifact authored in `mod-108` Chapter 7 are the inputs to this chapter's disclosures.

## Core concepts

### What honest disclosure specifies

A disclosure that lands well is specific on five dimensions and silent on the rest:

1. **Which tools are in the loop.** Name the vendors (Anthropic Claude, OpenAI ChatGPT Team, Google Gemini / NotebookLM, Perplexity Deep Research, Microsoft Copilot, firm-internal AI assistants), the tiers (Enterprise, API, free, plus-via-personal-login — the last is a serious category to disclose), and the phases of the engagement each tool participates in. The AI inventory (`mod-108` Chapter 7) is the source document; the disclosure extracts its client-facing summary.
2. **Which data each tool sees.** Named data categories — client-provided documents, public research, interview notes, financial data, PII, identifiable client employees' statements. For each category, the vendor's data-retention and training-use posture per the DPA (`mod-108` Chapter 1). The client can now reason about data residency and training-use risk without reading six DPAs themselves.
3. **What the tool produces vs. what the human produces.** The division of labour by engagement phase — in which phases does the model generate first drafts that humans edit? In which phases does the model only surface candidates for human consideration? In which phases is the model absent? The honest answer is almost never "the model wrote this"; it is almost never "we used no AI." It is somewhere in between, and the disclosure says where.
4. **The verification discipline on output.** A one-paragraph summary of Chapter 2's register — what categories of claim are verified against primary sources, who verifies, who signs off. The client's governance partner recognises this as a control and can test it.
5. **Where errors would land first.** A pointer to the sign-off chain and the ledger (Chapter 5). If the client asks "who signed off on this chart," the disclosure answers how to find out.

What the disclosure does *not* specify:

- The proprietary prompts or prompt scaffolds — those are firm craft.
- The specific chat logs — those are engagement-internal artifacts, covered under confidentiality.
- The firm's commercial arrangement with the vendors — those are firm-level, not engagement-level, disclosures.

### The three disclosure moments

The disclosure is **not a one-off kickoff slide**. It runs at three engagement moments and refreshes each time.

**Moment 1 — Kickoff disclosure.**

Timing: within the first two weeks of the engagement, built into the kickoff memo or the opening steering-committee deck.

Contents: the five specifics above, with the AI inventory as of engagement start. Particular attention to data-handling — the client's legal and SecOps partners need to understand before the engagement begins. If the engagement will involve client data flowing to a vendor, the client's data-handling partner has to have approved the vendor and the tier, and the disclosure names the approval.

Shape: a half-slide in the kickoff deck or a one-paragraph section in the kickoff memo. Longer versions live in the appendix for the client's governance partner to read.

Voice: first-person engagement-team voice, not firm-wide marketing voice. "Across the diagnostic, our team will use Claude for first-pass research synthesis and Python modelling, under the firm's Enterprise agreement; we will share with the vendor only documents classified Internal or lower per your data-handling policy." Not: "Our firm employs state-of-the-art AI capabilities to accelerate delivery."

**Moment 2 — Mid-engagement disclosure on material change.**

Timing: whenever something material changes — a new tool is added mid-engagement (which should be rare and deliberate), a new data class is sent to a vendor, a vendor-side incident (outage, model-update, policy shift, breach) touches the engagement.

Contents: the change, the reason, the risk, the mitigation, the ledger entry.

Shape: a short note to the engagement sponsor and the client's AI-governance counterpart. Not a formal re-kickoff; the point is to keep the client in-the-loop without manufacturing drama.

Voice: operational and specific. "On Tuesday the firm's Anthropic console enabled extended thinking by default on our tier; we have reviewed the implications for our engagement and confirm no change to our data-handling posture — see note attached." If the change has a downside the client needs to know about, the note says so plainly.

**Moment 3 — Handover disclosure.**

Timing: in the final engagement artifact bundle and in the handover conversation.

Contents: the final AI inventory as a ship-with-the-deliverable artifact (per `mod-108` Chapter 7); the sign-off chain and ledger (per Chapter 5); a one-paragraph statement of the engagement team's own assessment of where AI helped and where it did not, inspired by Dell'Acqua *et al.*'s jagged-frontier framing (Chapter 7).

Shape: an appendix or a separate short memo. The memo is intentional — the client's in-house AI Transformation Lead / AI Enablement Lead (the destination of the `mod-111` handover) reads this memo as the honest record of what the consultant actually did.

Voice: reflective and specific. "AI co-pilots materially accelerated our research-synthesis and modelling phases; we found the model less useful in the final storyline refinement, and the voice of the deck is the engagement team's, not the model's. The two drafting errors we caught in pre-flight review are logged for your reference." The honest acknowledgment of a caught error is a trust-building move, not a trust-destroying one — it signals that the engagement team ran a discipline that worked.

### Over-claim and under-claim tells

Six specific phrasings signal a drift toward dishonesty in each direction. The engagement team catches them in pre-flight.

**Over-claim tells (model doing more than it did):**

- *"Our AI identified …"* — models do not identify; humans identify with model help. Rewrite: "we identified, using Claude as a first-pass scanner, …"
- *"AI-generated the market sizing."* — models help draft the sizing; the humans do the sizing. Rewrite: "the market sizing was built in Python with Claude as a code-generation co-pilot, verified against two independent sources."
- *"The model concluded that …"* — models do not conclude. Humans conclude. Rewrite: "based on the model-assisted analysis, the engagement team concludes …"
- *"We automated the analysis."* — if the analysis required verification, judgement, and storyline, it was not automated. Rewrite: "we used the firm's AI-augmented analysis workflow."
- *"AI validated our hypothesis."* — models do not validate; they can scout for counter-evidence. Rewrite: "we tested the hypothesis against model-surfaced counter-evidence; the counter-evidence we treated as decisive was verified against primary sources."
- *"Claude / GPT / Gemini reviewed the code."* — model code review is part of the workflow; it is not the review of record. Rewrite: "the code was co-reviewed by a human reviewer with model-assisted scanning."

**Under-claim tells (hiding AI involvement):**

- *"No AI was used in producing this deliverable."* — almost always technically false and risks the first vendor DPA the client reads. If actually true (a hand-produced appendix, say), it is an exception worth naming narrowly.
- *"All content is human-authored."* — unless the firm policy is explicit no-AI on this engagement, this is almost always wrong by Chapter 1's definition of AI output.
- *"Insights produced by our senior team."* — may be true; is also a common disguise for "senior team edited AI drafts."
- *Omitting the engagement AI inventory from the handover.* — the inventory is a deliverable; its absence is a signal.
- *Verbal reassurance to the client ("we don't really use AI on this engagement") that the written disclosure contradicts.* — the client checks; the inconsistency is the trust loss.
- *Disclosure in the master services agreement only.* — a client governance partner who has to ctrl-F the MSA for the AI section is not armed for their job.

### Handling client questions after disclosure

The client asks follow-up questions. The common five and the honest answers:

- *"Does the vendor train on our data?"* — Look up the DPA clause by name and quote it. If the clause is "no training on inputs or outputs," say so. If the clause is conditional, name the condition. The client's legal partner may want the clause screenshotted; include it in the appendix.
- *"Who signed off on this chart?"* — Point to the ledger (Chapter 5) and name the human on the sign-off row.
- *"Can you redo this without AI?"* — The honest answer is usually "yes, at a longer timeline and higher cost — the AI-augmented workflow is how this engagement fits in the eight weeks we scoped." Give the delta if the client wants it.
- *"Is the number right?"* — Walk the primary-source trace. The answer is in the ledger.
- *"What happens if the model is updated during the engagement?"* — Name the vendor's model-version policy (if the vendor pins versions for enterprise tiers, say so), name the engagement's mitigation (re-verify any still-open claim after a major version change), and name the ledger's record of which model version produced which draft.

Answering these questions well is the test of the disclosure's quality. A disclosure that cannot survive these questions is marketing copy, not disclosure.

### When to recommend the client **not** use AI for a decision

A specific sub-case of the disclosure surface: the client's own AI-use decision for the work that follows the engagement. The consultant does not always say "use AI for this." Honest counter-recommendations appear in three patterns:

- *"Keep this analysis manual."* — Some analyses have confabulation profiles the client's in-house team cannot afford to run the sign-off chain against (small team, no analyst pool to second-read). Say so.
- *"Use AI only for drafting."* — Some decisions (compensation design, specific layoffs, regulated-product claims) should not route AI into the decision loop. Say so.
- *"Wait for the next version."* — Some capabilities (long-context grounding in a specific domain; vendor-side sovereign-cloud residency) are approaching but not ready. Say so.

The pattern is Chapter 6's Likierman element of **options** meeting Chapter 2's per-category discipline: honest disclosure extends to honest recommendations about the client's own use.

### Disclosure under governance pressure

Three pressures routinely bend the disclosure in bad directions. Each has a specific counter.

- **Firm marketing wants an AI-forward public story.** The engagement-team disclosure to the client does not have to match the firm's public marketing. The engagement team speaks to the client's engagement surface, in the engagement team's voice, with the engagement's specifics. The firm's public story is downstream; the engagement is upstream.
- **Client sponsor does not want to spook their board.** The disclosure is still made — specificity is the control. Softening the disclosure to the sponsor's comfort level while leaving the actual stack unchanged produces exactly the over-/under-claim tells above. Instead, work with the sponsor to frame the disclosure accurately in the governance language their board responds to.
- **Procurement wants "no AI" in the contract.** Negotiate specifically. "No AI" is usually a procurement proxy for "no vendor trains on our data" or "no PII leaves our perimeter." Name the actual constraint, agree a mitigation, and update the disclosure to match. A contract that says no AI on an engagement whose workflow uses AI is a disclosure trap.

## Example: the kickoff disclosure for one engagement

The engagement is a six-week AI-governance advisory sprint for a US-headquartered SaaS company preparing for EU AI Act-adjacent product decisions. The kickoff deck has a slide titled "How this engagement uses AI." The slide reads:

> **How this engagement uses AI**
>
> *We will use AI co-pilots in defined ways across this engagement. The details:*
>
> - **Research (weeks 1–3).** Claude (Anthropic Enterprise, under your firm's reviewed DPA) and Perplexity Enterprise for triangulated desktop research. Both vendors are contractually prohibited from training on our inputs or outputs. Primary-source verification against every quantitative claim before it enters a deliverable.
> - **Interview synthesis (week 2).** NotebookLM (Google Cloud under your firm's DPA) for cross-interview synthesis of **anonymised** interview summaries. No raw transcripts, no identifiable employee statements, no PII sent to the vendor. Raw transcripts remain in the firm's client-side encrypted store.
> - **Drafting (weeks 3–6).** Claude as a drafting assistant for the policy exhibit and the exec memo; all text is edited and signed off by the engagement-team members whose names appear on the deliverable's sign-off ledger (shared with your AI governance counterpart).
> - **What AI will NOT do on this engagement.** AI will not draft the final recommendations unassisted. AI will not read regulatory text and have its paraphrase enter the deliverable without a human verifying the article against the EUR-Lex official text. AI will not be used to score or rank your employees, suppliers, or customers.
> - **Your AI-governance counterpart.** We share our engagement-team sign-off ledger with [named counterpart at the client], updated weekly, so you have a running record of who verified what. See the detailed AI inventory and DPA summary in Appendix A.

Three qualities of the slide:

- **Specific enough that the client's governance partner can act on it.** They know which vendor sees which data; they can check the DPA clause themselves; they know the escalation path.
- **Honest about both directions.** It names what AI does and what AI does not. The ban on AI-scored employees, suppliers, and customers is explicit because the EU AI Act Article 5 prohibition surface is live for this client.
- **In engagement-team voice.** First person plural, concrete nouns. The client reads it and can picture the workflow.

The slide is signed at the bottom by the engagement principal and the engagement consultant, with their initials. The ledger (Chapter 5) opens with this disclosure as row 1.

## Summary

- Honest disclosure to the client is specific on five dimensions — tools, data, labour-split, verification, where errors land first — and silent on firm-internal craft and commercial arrangements.
- Disclosure runs at three engagement moments: kickoff, mid-engagement material-change, and handover. Each has a tailored shape and voice.
- Over-claim tells (model doing more than it did) and under-claim tells (hiding AI involvement) each have a short list of recognisable phrasings the engagement team catches in pre-flight.
- Honest disclosure extends to honest recommendations about the client's own AI use, including recommending against AI use for specific decisions.
- The disclosure must survive the client's follow-up questions — on data-training, sign-off, re-do-without-AI, number-check, and model-version policy — or it is not disclosure.
- Three governance pressures (firm marketing, sponsor-comfort, procurement-no-AI) bend disclosure in bad directions; each has a specific counter.
- The disclosure composes with the AI-inventory artifact (`mod-108` Chapter 7) and the sign-off ledger (Chapter 5); together they form the engagement's honesty surface.
