# Chapter 4 — Demo Discipline and the Hostile-Reviewer Pre-Flight

> *Before you walk into the partner review, run the deck through a prompted sceptic. Half the issues you will be asked about by a real sceptic will surface here, cheaply, in the room you control.*

## Motivation

A frequent failure mode on AI-assisted deliverables is not that the model produces false output — it is that the model produces *selectively true* output. Asked to "summarise the evidence for the consolidation recommendation", the model will faithfully produce the three strongest pieces of evidence, phrased in the most favourable light. The three weakest pieces of evidence — the vendor interview that pushed back, the pentest finding the enterprise tier does not close, the one segment where the capability loss matters more than expected — are absent, not because the model is deceiving you but because *you asked for the supporting case* and the model gave it to you.

This is the cherry-picking failure mode. It is distinct from hallucination (the model makes up facts) and from confabulation (the model fills in gaps with plausible fiction). Cherry-picking is the model telling the subset of the truth the prompt asked for, and the consultant failing to prompt for the other subset.

Over a whole deliverable — twelve slides, three body paragraphs, four exhibits, a scorecard, a roadmap — the cherry-picked slices compound. The resulting artifact tells a cleaner story than the engagement's actual analysis supports. That cleaner story is what a hostile reviewer at the client (procurement, security, a sceptical VP, a board member with their own view) will pull on in the meeting. If the deliverable's story collapses in the meeting, the engagement burns — not because the analysis was wrong, but because the deliverable asserted more than the analysis supported.

**Demo discipline** is the name for the operating practice that catches cherry-picking before it ships. The core move is the **hostile-reviewer pre-flight prompt** — a specific AI prompt, run against the near-final draft, that forces the model into the sceptic's seat and asks it to find the three strongest attacks on the artifact. The pre-flight is cheap (fifteen minutes), repeatable, and specifically addresses the failure mode AI co-pilots make worse.

This chapter is the operating discipline for the pre-flight. The stance is adversarial — but adversarial-in-advance, in a room you control, where the cost of finding a problem is a rewrite, not a meeting.

## Core concepts

### Cherry-picking vs hallucination vs confabulation

Keep three failure modes distinct; the fix is different for each.

- **Hallucination.** The model asserts a fact that is not true — a statistic, a citation, a quote. Fix: verification discipline ([`mod-103`](../mod-103-ai-augmented-research-and-competitive-intelligence/), [`mod-105`](../mod-105-ai-augmented-quantitative-analysis-and-modelling/)). Every load-bearing claim traces to a source.
- **Confabulation.** The model fills a gap in your prompt with a plausible-sounding completion. Fix: tighter prompts, named sources, explicit "if you do not know, say so". [`mod-103/03`](../mod-103-ai-augmented-research-and-competitive-intelligence/03-the-ai-confabulation-risk-register.md) is the register.
- **Cherry-picking.** The model says only what the prompt asked for, and the prompt asked for the supporting case. The individual claims are true; the picture is not whole. Fix: the hostile-reviewer pre-flight — the move that forces the model to produce the *other* subset of the truth.

The three failure modes co-occur. A cherry-picked deliverable can also contain a hallucinated number and a confabulated quote. But the fixes are compositional: verification catches hallucination; constrained prompting catches confabulation; pre-flight catches cherry-picking. All three are needed.

The specific empirical warning is Dell'Acqua *et al.*'s finding that AI-using consultants were *more confident* in incorrect outputs on outside-the-frontier tasks. The confidence-without-accuracy risk is exactly what demo discipline guards against — consultants who feel sure, because the AI-assisted deliverable reads sharp, that the artifact is tighter than it is.

### The hostile-reviewer pre-flight prompt

The pre-flight is a single prompt (or a short prompt sequence) run against the near-final deliverable, after Chapter 1's draft-judge-rewrite loop and before the Chapter 5 provenance sign-off.

The canonical pre-flight prompt has five parts. The parts are stable across formats; what varies is the artifact pasted in and the specific hostile persona.

> **Role.** You are a hostile reviewer about to attack this deliverable in a partner review. You have read every slide, every exhibit, every number. You are a specific person: \[name a specific hostile persona — e.g., "the client's VP of Procurement who has a vendor loyalty to Zendesk and will try to kill the consolidation recommendation", or "a board member at the client who has seen three prior consolidation projects fail and will look for the reason this one will fail too", or "the client's CISO who will test every security claim against their own threat model"\]. You are not being helpful. You are being adversarial.
> **Context.** The deliverable is \[paste the one-page memo, or the slide titles plus the exhibits, or the full deck text\]. The engagement is \[one sentence of engagement context\]. The audience of record is \[named audience\]. The decision requested is \[one sentence\].
> **Task.** Produce *the three strongest attacks on this deliverable from your persona's seat*. For each attack: name the specific slide, paragraph, or exhibit; name the specific claim being attacked; state the attack in one paragraph as the persona would state it in the meeting; state what the deliverable would need to add, change, or remove to survive the attack.
> **Second task.** Produce a list of every claim in the deliverable that is stated with more confidence than the underlying evidence supports. For each: the sentence, the hedge or caveat you would add, the reason.
> **Third task.** Produce a list of every claim or exhibit that uses selective evidence — i.e., where you can see a stronger piece of evidence on the other side that the deliverable does not engage with. For each: what the counter-evidence is likely to be, and whether the deliverable should engage with it directly or acknowledge it.
> **Negative constraints.** Do not be polite. Do not praise the deliverable. Do not list what the deliverable does well. Your job is to find what will get the recommendation killed in the room.

The prompt produces a structured list of attacks. The consultant then triages:

- **Must fix.** The attack is legitimate and the deliverable will not survive it. Rewrite.
- **Must acknowledge.** The attack is legitimate but the deliverable's position is defensible if the counter is named and addressed. Add the acknowledgement (often as a sentence inside the memo, a bullet on a slide, or a risk register row).
- **Can defend in the room.** The attack is answerable but adding the answer to the deliverable would dilute it. Note the attack on the pre-reads for the partner and the consultant; be ready in the room.
- **Not a real attack.** The model produced a weak or off-target attack. Discard.

A good pre-flight produces three to eight attacks. If the pre-flight produces fewer than three, the hostile persona is too soft or the deliverable is too thin for the prompt to find anything (unlikely); run the prompt again with a sharper persona. If it produces more than ten, the deliverable may have systemic issues; stop, re-run Chapter 1's judge step, and come back.

### Choosing the hostile persona

A generic "hostile reviewer" prompt produces generic attacks. A specific persona — named role, named interests, named prior experience — produces the attacks that will actually land.

Three persona sources to draw from:

1. **The client's named sceptic.** Every engagement has one or two client-side stakeholders who are unconvinced of the engagement or hostile to the recommendation. Name them. Describe their interests. Prompt the model to attack from their seat.
2. **The partner you are pre-wiring.** A senior partner at the firm who will read the draft before it goes to the client is also running an attack pass. Prompt as them.
3. **The abstract hostile role.** When there is no named sceptic, prompt as the archetypal role most likely to attack the recommendation — the CFO for cost claims, the CISO for security claims, the Chief Legal Officer for compliance claims, a board member for strategic-fit claims, the COO for operational-feasibility claims.

Where the engagement is high-stakes (board, regulator, PE deal partners), run the pre-flight from *two* different personas and reconcile the two attack lists. A security persona and a procurement persona will find different issues on the same consolidation deck; both need addressing.

### What the pre-flight catches

Empirical categories of issue the pre-flight finds that the Chapter 1 loop does not:

- **Confidence-without-evidence sentences.** The draft says "the consolidated tier is more secure"; the pre-flight catches that the memo asserts this as a universal when the evidence is specific to three of the Q3 pentest findings. Rewrite to the specific claim.
- **Selective-sample quotes.** The interview section cites three quotes supporting consolidation; the pre-flight catches that the interview set included two pushbacks the deliverable does not mention. Add the pushback as a counter-evidence bullet or address it in the body.
- **Buried risks.** The risk register names "migration risk" as "medium" with a one-line description; the pre-flight catches that the engagement's own analysis estimates a two-week workflow disruption during migration. Rewrite the risk description with the specific number and the mitigation plan.
- **Capability-loss under-statement.** The recommendation acknowledges "one capability loss" in a dependent clause; the pre-flight catches that the capability is in daily use by a specific team the memo does not name. Add the specific team and the compensating workflow.
- **Dependency claims not verified against workpapers.** The deck claims "closes three pentest findings" against a workpaper that actually supports "two of three immediately, one after configuration change". The pre-flight catches the overstatement; the rewrite matches the workpaper exactly ([`mod-105/02`](../mod-105-ai-augmented-quantitative-analysis-and-modelling/02-the-number-verification-discipline.md) verification tie-back).
- **Exhibit framing that overstates the headline.** A chart whose annotation reads "consolidation yields $220k savings" when the exhibit's own footnote notes the savings are gross of migration costs ([`mod-106/02`](02-exhibits-that-pass-the-tufte-knaflic-bar.md)). The pre-flight catches the framing; the rewrite moves the migration cost into the annotation or into the body.
- **Decision line that over-reaches.** The memo's decision line asks for approval of "consolidation and migration execution"; the pre-flight catches that the client's approval authority stops at consolidation — migration execution needs a separate approval downstream. Split the ask.

The pre-flight does not catch everything. It does not catch hallucinated numbers (the model will often reproduce its own hallucinations); it does not catch pyramid structure issues (the model's attacks tend to be on claims, not shape). Those are Chapter 1 and Chapter 2's domain. The pre-flight catches cherry-picking specifically.

### A second pre-flight: the AI-origin audit

A second pre-flight pass addresses an AI-specific risk: the deliverable may contain AI-drafted paragraphs or exhibits that the consultant did not sufficiently rewrite or verify. The prompt:

> *You are reviewing a deliverable for honest provenance. For each paragraph, slide, bullet, number, and exhibit, flag items that read as unmodified AI-drafted output — common signatures: generic nouns ("the organization", "stakeholders"), consulting cliché ("unlock", "leverage", "best-of-breed"), hedge chains ("may potentially"), and bullet lists that mix cause, effect, and example at the same level. For each flag: cite the specific location and recommend a rewrite target.*

The output is a punch list of items that still need the voice rewrite from Chapter 1 or the exhibit review from Chapter 2. Treat it as a checklist, not a verdict.

### When the pre-flight disagrees with the consultant

The model's hostile persona will sometimes find an attack the consultant believes is unfair or wrong. Three ways this happens:

- **The model is confabulating the attack.** Its hostile-persona attack rests on a claim about the engagement or the data that is not true. Discard and move on.
- **The model's attack is weak in reality but would still land in the room.** A hostile stakeholder may raise a weak attack because of their prior interests; the deliverable still needs to address it. Add an acknowledgement sentence; be ready in the room.
- **The model's attack is correct and the consultant is defending a position that will not hold.** This is the painful case. If the consultant catches themselves rationalising why the attack is wrong, the attack is probably right. Rewrite.

The Likierman-style "detachment" element of judgement ([mod-101/02](../mod-101-role-ladder-and-engagement-contract/02-the-operating-contract-classical-canon-plus-ai-augmented-specifics.md)) is the discipline here. Treat each pre-flight attack like a note from an adversarial reviewer whose incentives are aligned with yours: they want the deliverable to be unassailable in the real meeting. Fighting the pre-flight is fighting the work.

### Running the pre-flight as a team

The pre-flight is usually a solo move. On high-stakes engagements, promote it to a team move:

- **Thirty minutes, four people.** The drafting consultant, the EM, one peer analyst, and one peer consultant from a different workstream on the same engagement. One person runs the pre-flight prompt live and reads out each attack; the team triages.
- **Each team member prompts a different persona.** CFO persona for one, CISO for another, hostile board member for a third. Reconcile the attack lists on a shared page.
- **Partner is not in the room.** The partner reviews the deliverable *after* the pre-flight — the pre-flight exists to make the partner review efficient, not to replace it. Doing the pre-flight with the partner present is like asking your sparring partner to be your trainer at the same time.

The team-mode pre-flight is especially valuable before board-ready work, regulator submissions, and partner-review on diligence engagements. On routine steering-committee work the solo pre-flight is sufficient.

### Demo discipline across the deliverable lifecycle

The pre-flight is one specific move in a larger practice. Demo discipline covers:

- **During drafting.** The Chapter 1 judge step kills claims unsupported by the workpaper; the Chapter 2 exhibit review kills dishonest scales.
- **Before partner review.** The pre-flight (this chapter) catches cherry-picking and under-hedged claims.
- **During partner review.** The partner is a human hostile reviewer; the artifacts they are reading have already been through the pre-flight, so partner time goes to judgement, voice, and pre-wiring, not to catching the obvious.
- **During the client meeting itself.** The consultant is prepared for the attacks the pre-flight surfaced; the deliverable has been rewritten where necessary; the counter-evidence is in hand.
- **After the engagement.** [`mod-109`](../mod-109-honest-uncertainty-and-anti-hallucination/) is the engagement-team-level sign-off chain and the honest-disclosure norm; this chapter's pre-flight is the per-deliverable move inside that chain.

The pre-flight is the single highest-leverage move in the whole module. It takes fifteen minutes and prevents the specific failure mode that AI co-pilots make worse.

## Example: the pre-flight on the consolidation memo

The memo from Chapter 3 is nearly final. The EM is scheduled to review it at 2 pm; it is 1 pm. You have an hour.

**Pre-flight (Claude, 15 minutes).**

You paste the near-final memo into a fresh Claude context (no prior conversation) and run the pre-flight prompt with the persona set as *"the client's VP of Procurement, who has a five-year working relationship with Zendesk and whose annual KPIs include minimising vendor switching costs; will try to kill the consolidation recommendation."*

The model returns three attacks, a confidence list, and a selective-evidence list. Edited excerpt:

- **Attack 1.** "The memo claims the consolidated tier is $220k cheaper over three years. The number is net of enterprise security premium but gross of migration costs. If migration costs exceed $220k, the savings disappear. The procurement team has seen similar three-year TCO claims from other consolidation projects that did not include migration."
- **Attack 2.** "The capability loss — Zendesk QA sampling — is treated as a single-sentence trade-off. QA sampling is the primary quality-assurance control my team runs on support interactions; losing it affects compliance reporting to the retail regulator. The memo does not address compliance impact."
- **Attack 3.** "Two of three Q3 pentest findings close immediately; the third closes after a vendor-side configuration change. The memo's phrasing invites the reader to count three closes; the body paragraph is softer but the memo's headline claim overstates."
- **Confidence-without-evidence list:** flags "the one capability loss ... is approximated by the engagement-side scorecard" — model notes "approximated" is doing load-bearing work the memo does not define; what does approximation cost in sampling fidelity?
- **Selective-evidence list:** flags that the memo cites three interviews supporting consolidation and zero interviews that pushed back; asks whether any interviewee expressed concerns.

**Triage (you, 15 minutes).**

- **Attack 1 — must fix.** Add migration cost estimate to the memo body — the engagement analyst's workpaper has a range of $40–80k for a 60-day migration. The $220k three-year saving is $140–180k net of migration. Rewrite the headline Answer sentence to state the gross and the migration range.
- **Attack 2 — must acknowledge.** Add one sentence on the regulatory-reporting compliance impact of losing Zendesk QA sampling; cite the engagement-side scorecard's coverage of the compliance metric, or flag that the gap is open and needs a plan. (Check the workpaper; the gap turns out to be real; add the sentence.)
- **Attack 3 — must fix.** Rewrite "closes three Q3 pentest findings" to the Chapter 3 rewrite phrasing already applied in the EM-reviewed body — the memo's opening Answer sentence still said "closes three" and was out of sync with the body. Fix.
- **Confidence-without-evidence — must clarify.** Define "approximated" in one phrase: the engagement-side scorecard samples at 20% of ticket volume vs Zendesk QA's 100% on agent-flagged tickets; the compensating workflow is the daily audit by the QA team.
- **Selective-evidence — must acknowledge.** The engagement interviewed twelve support and ops leads; eleven supported consolidation on operational grounds; one (the QA lead) pushed back on the capability loss. Add one sentence naming the pushback and the plan.

**Rewrite (you, 25 minutes).**

The rewrite targets each triaged item. The final memo:

- Opening SCQA's Answer sentence states both the gross savings ($220k) and the net range after migration ($140–180k).
- Body paragraph 1 cites migration cost range.
- Body paragraph 2 acknowledges the QA lead pushback and names the compensating workflow.
- Body paragraph 3 names the two-of-three immediate close and the third-closes-after-configuration — not the headline overstatement.
- Risk register row for the regulatory-reporting compliance gap, with the plan.

**EM review (2 pm).**

The EM reads the updated memo. Her comment: "The pre-flight caught the migration cost. If you had not caught it and I had, we would have needed another day — this is a meeting-killer if the CFO's CoS raises it, and they will. Ship."

The memo ships Wednesday 5 pm, intact and attack-resistant.

**Counterfactual.** Without the pre-flight, the memo lands at 5 pm with the overstatement intact. The CFO's CoS reads it Thursday 7 am. The 10 am steering opens. Procurement, who was briefed by the CoS before the meeting, raises Attack 1 in the first ten minutes. The consultant answers in the room — correctly — but the recommendation now looks under-prepared. The decision is deferred to the next steering. The engagement loses two weeks.

That failure mode is the specific thing the pre-flight prevents. Fifteen minutes.

## Summary

- Cherry-picking is the AI-specific failure mode: individually true claims that together tell a cleaner story than the analysis supports.
- Keep cherry-picking distinct from hallucination (verification catches it) and confabulation (constrained prompting catches it). The hostile-reviewer pre-flight catches cherry-picking specifically.
- The pre-flight prompt has five parts: hostile role, context, three strongest attacks, over-confidence list, selective-evidence list; the negative constraints forbid politeness and praise.
- Choose a specific hostile persona — a named client-side sceptic, the pre-wiring partner, or an archetypal hostile role. Generic hostility produces generic attacks.
- Triage every attack into *must fix*, *must acknowledge*, *can defend in the room*, *discard*. Fighting the pre-flight is fighting the work.
- Run a second pre-flight for AI-origin signatures: generic nouns, consulting cliché, hedge chains, unrewritten bullet lists.
- On high-stakes work, promote the pre-flight to a 30-minute team move with multiple personas; reconcile the attack lists.
- The pre-flight is a 15-minute move that prevents the specific failure mode AI co-pilots make worse. It is the highest-leverage single move in the module.
- Dell'Acqua *et al.* on confidence-without-accuracy is the empirical warning this chapter operates on. Treat each pre-flight run as the detachment element of judgement, specialised to AI-drafted artifacts.
