# Exercise 01 — DPA Reading and Redline List for One Vendor

**Estimated effort:** 3 hours.

## Objective

Produce the week-one DPA reading pack for **one named AI vendor** on a specific engagement context: a five-document inventory, a clause scan against the seven classical and three AI-specific clauses from Chapter 1, and a short redline list (up to six candidates) with explicit routing to counsel. The output is the artifact the engagement principal and the client's legal partners would actually read before signing a vendor on week two.

The goal is not to produce legal opinion. The goal is to practise the advisor-level reading that *enables* legal opinion — flag the clause, propose the change, name the reason, name the owner of the decision. A clean exercise output shows that you can read one vendor's contract stack end-to-end in half a day and hand a legal partner a list that is ready to be opined on, not re-read.

## Prerequisites

- Chapter 1 of this module (the five-document inventory, the seven classical clauses, the three AI-specific clauses, the redline-and-routing discipline).
- A specific engagement context to anchor on: either (a) one you are on or starting, (b) one you have recently finished, or (c) a representative hypothetical built from one of the three project outlines in [`projects/`](../../../projects/) in this track. Pick one and be specific about client sector, data classes in scope, and the vendor-tier you expect to use.
- A **named vendor** from the six vendor families in Chapter 1 — Anthropic, OpenAI, Google, Microsoft, Meta, or a specialist provider (Perplexity, Cursor, Cohere, Mistral, xAI, Hugging Face, a note-taking assistant, a model-routing aggregator). Choose one; do not try to do multiple vendors in this exercise.
- Access to the vendor's current public DPA, enterprise privacy page, acceptable-use policy, and trust-center attestations list (links are the vendor's canonical pages — do not paraphrase from third-party summaries).
- Two hours of focused reading time; 45 minutes to draft; 15 minutes for self-review.

## Steps

1. **Fix the engagement context in one paragraph.** Name the client sector, the engagement charter in one sentence, the data classes you expect this specific vendor to see, and the vendor-tier you are planning to use (from the Chapter 2 tier taxonomy). This paragraph is the scope-of-reading for everything below. Without it, the clause scan is a theoretical exercise.
2. **Collect the five documents** named in Chapter 1 — MSA/order form status, DPA, enterprise privacy page, AUP, trust-center attestation list. Link each as the vendor's canonical URL. Where a document does not exist for the tier you are using (common on free / Pro tiers), state so explicitly — the absence is part of the reading.
3. **Produce the clause scan as a 10-row table.** Seven rows for the classical clauses — training on data, retention, residency, sub-processors, security attestation scope, breach notification, deletion at termination. Three rows for the AI-specific clauses — precise meaning of "improvement," output IP / infringement indemnity, use-case restrictions. For each row: the cell value (*yes* / *no* / *silent* / *see note*), one-line citation of the clause or page where the answer sits, one-line summary of what the vendor commits.
4. **Build the redline list.** Up to six redline candidates. For each: the clause (document + section), the proposed change in plain language, the reason tied to the engagement context, and the explicit routing line stating who opines (counsel) and who approves (authorised signatory on client side, engagement principal on firm side). If you find fewer than six issues worth redlining, say so — not every DPA needs six redlines.
5. **Write the one-paragraph summary.** Open the pack with a two-to-three-sentence summary a busy engagement principal can read without opening the clause scan. State the vendor, the tier, the posture ("ZDR on, EU residency, SOC 2 Type 2 scope includes product X, BAA available on request"), and the headline risk ("sub-processor list includes two new entries since last review; redline #3 raises that").
6. **Write the explicit routing paragraph.** One short paragraph that names, in order: what the consultant has done (flagged clauses, proposed redlines), what counsel is asked to do (opine on enforceability, counter the vendor on language), what procurement is asked to do (close the order form with the agreed changes), and who signs (authorised client signatory, engagement principal).
7. **Self-review.** Read the pack as if you were the client's legal partner. Flag anywhere the pack reads like you are opining on law rather than flagging clauses. Rewrite.

## Starter guidance

- Begin with the vendor's current enterprise privacy page as the orientation layer. It is marketing-flavoured, but it tells you what the vendor's own narrative is about training / retention / residency. Then open the DPA and read against that narrative — gaps between the two are the first redline candidates.
- When a clause is **silent** on something (no training-on-data position, no breach-notification window), that silence is the redline, not a reason to skip the row. Clients will want an explicit commitment, not an implied one.
- When a vendor documents the posture on a web page but **not in the DPA itself**, raise a redline: "move the posture from the web page into the signed DPA." Web pages change without notice.
- Trust-center attestations come with **scope-of-report** statements — a SOC 2 Type 2 may cover Product A but not Product B. Read the scope. If the product you plan to use is not in scope, that is a redline candidate.
- Resist writing in legal voice. The pack is in advisor voice; counsel's voice goes on top of yours.
- Keep the pack to three pages total: one page for inventory + summary, one page for the 10-row clause scan, one page for the redline list + routing paragraph.

## Acceptance criteria

The pack is complete when:

- The engagement context paragraph names sector, charter, data classes, and vendor-tier explicitly.
- All five documents are collected and linked (or their absence is explicitly noted).
- The 10-row clause scan covers seven classical plus three AI-specific clauses with cell value, citation, and one-line summary per row.
- The redline list has between one and six candidates, each a four-field entry (clause, proposed change, reason, routing).
- Every "silent" entry in the clause scan is either (a) addressed in a redline candidate or (b) explicitly stated as *acceptable silent for this engagement because \[reason]*.
- The summary paragraph can be read in 90 seconds and still conveys the posture.
- The routing paragraph states the hand-off to counsel, procurement, and the signatory explicitly, without overstating what the consultant decides.
- The pack fits on three pages.
- A reader can orient — what vendor, what tier, what engagement, what to decide — in under three minutes.

## Stretch goals

- Repeat the exercise for a **second vendor from a different family** (if you did Anthropic, do Microsoft; if you did OpenAI, do Google) and produce a 4×10 cross-vendor clause-scan table. Note the clauses on which the two vendors meaningfully differ — this is the shape of the consultant's vendor-comparison instinct over time.
- For the vendor you chose, **cross-read the AUP against the engagement's planned use cases** and flag any AUP clause that could prevent an intended use. These AUP conflicts are often missed in the DPA-first reading.
- For the vendor you chose, **extend the DPA pack with a sub-processor migration note** — list all sub-processors named today, flag the ones that are themselves AI vendors or hyperscalers in regions of concern, and draft the clause the client's privacy office would want added to the DPA for advance-notice of sub-processor changes.
- If the engagement's deliverable depends on a **vendor feature in preview or beta**, read the preview/beta terms (usually a separate agreement) and extend the redline list to cover the preview-tier gap. This is the single most common week-six surprise on engagements that use preview features.
- Walk the completed pack past a real legal partner (at your firm, your client, or a trusted counsel) and capture the one correction you did not see. Add it as a note at the end of the exercise.
