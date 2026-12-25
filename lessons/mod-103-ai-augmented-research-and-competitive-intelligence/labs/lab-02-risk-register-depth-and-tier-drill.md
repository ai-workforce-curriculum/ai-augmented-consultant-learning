# Lab 02 — Risk-Register Depth-and-Tier Drill on Pre-Supplied Candidate Claims

**Duration:** 60 minutes (40 minutes drill, 20 minutes review).
**Prerequisites:** Chapter 3 of this module. Chapter 2 helpful for the source-tier hierarchy. Exercise 03 is *not* a prerequisite — if you have done it, you will move faster; if you have not, this lab is good calibration for it.

## Objective

Build the reflex Chapter 3 asks for: *given a candidate claim, identify its confabulation-risk category, assign a verification depth, and set the minimum acceptable source tier — before you spend the loop*. The chapter names four high-risk categories (recent numbers, quotes, private data, projections), four lower-risk categories (well-established general knowledge, standard-clause paraphrases, widely-reported historical facts, internally-generated structure), and the four depths (*full loop* / *source-match* / *spot-check* / *no-AI source permitted*). This lab makes you run that classification, against a clock, on fourteen pre-supplied candidate claims drawn from a single simulated engagement, score your answers, and read mistakes back against the chapter. The outcome is a short self-scorecard you keep next to your engagement wiki when you are drafting a real register in Exercise 03.

This lab is **not** Exercise 03. Exercise 03 asks you to build a full one-page register for a real engagement, defend the depth allocations against a measured verification budget, and write the half-page partner briefing note. This lab drills the *claim-to-row* reflex on short fixture claims so the categorisation becomes muscle memory *before* you commit to a register.

## Setup

Materials you need open before you start the clock:

- Chapter 3 of this module (closed during the drill, open during Step 3 review).
- Chapter 2's five source-tiers (closed during the drill, open during Step 3 review).
- The fourteen candidate claims in Step 2 (do not read them before the clock starts).
- A blank scoring sheet (template in Step 1).
- A timer.

You will **not** use an AI co-pilot during this lab. The claims below are fixture-shaped as a plausible set of candidate deliverable sentences from the simulated engagement; your job is to classify them, not to generate new ones.

**Simulated engagement context (used by all fourteen claims).** A six-week AI-investment diagnostic for a mid-market US grocery retailer's Chief Digital Officer. The deliverable is a steering-committee pre-read in week six recommending where to invest in AI across merchandising, store operations, and customer service, with a named pilot and a 12-month gate. The sponsor is numbers-first; the CFO sits in the steering committee; a partner from your firm will spot-audit the research log the morning of pre-read.

## Steps

### Step 1 — Prepare the scoring sheet (3 min)

Draw a table with the columns below, fourteen rows:

```
| # | Category (high / low-risk subtype) | Verification depth | Min source tier | One-line why |
```

Category options (pick exactly one per row):

- *High-risk:* recent numbers; quotes; private data; projections.
- *Lower-risk:* well-established general knowledge, paraphrased; definitions and taxonomies from stable standards; historical facts in widely-reported events; internally-generated structure.

Verification depth options (pick exactly one per row):

- `full-loop` — all five Chapter 2 steps.
- `source-match` — Chapter 2 steps 1–3 only (resolve the URL, read the primary, transcribe).
- `spot-check` — confirm against one authoritative reference.
- `no-AI` — *no-AI source permitted*; routed to interview / client data room / direct ask / analyst-firm with explicit non-public methodology.

Minimum source tier options (from Chapter 2): 1 (primary), 2 (authoritative secondary), 3 (analyst-firm), 4 (vendor / advocacy, labelled), or `forbid-tier-5` (AI-paraphrase explicitly ruled out).

Add a header line for the date and your name.

### Step 2 — Run the drill (40 min, ~2.5 min per claim)

Start the timer at 40 minutes. Go through the fourteen claims in order. For each: decide the category, the depth, the minimum source tier, and a one-line reason (the *mechanism* — training staleness, fluency bias, private-data invention, sycophancy, methodology collapse, stable-source stability, or rewording drift). Do **not** re-read Chapter 3 mid-drill. If you are unsure, write "unsure" and move on.

**The fourteen candidate claims.** Each is a draft sentence or figure that a Perplexity + Gemini triangulation has surfaced for the engagement.

1. *"Peer Retailer A disclosed on their Q3 2024 earnings call that AI-assisted forecasting contributed roughly 200–300 basis points of reduction in excess markdowns within their North American grocery category."*
2. *"The CEO of Peer Retailer B told the FT in October 2025: 'AI merchandising will be the single biggest operational lever for the sector over the next five years.'"*
3. *"Private Competitor PrivRet's internal AI merchandising programme is estimated to be running across approximately 40% of their stores in FY2025."*
4. *"Retail analysts project that mid-market US grocery retailers deploying AI demand-forecasting will achieve 4–7% gross-margin improvement over the next 24 months."*
5. *"Minto's pyramid principle argues that every piece of written communication should rest on a single governing thought."*
6. *"The EU AI Act (Regulation 2024/1689), Article 50(2), requires providers of generative AI systems to label synthetic audio, image, video, and text outputs as artificially generated and detectable as such."*
7. *"ChatGPT was publicly launched on 30 November 2022."*
8. *"A reasonable issue-tree for 'where should mid-market grocers invest in AI?' might include branches for merchandising, store operations, customer service, and enabling infrastructure."*
9. *"US Bureau of Labor Statistics data for the twelve months ending September 2025 reports grocery-retail employment at 2.6 million, roughly flat year-on-year."*
10. *"At the client's AI readiness workshop in September 2025, the VP of Merchandising said the master-data situation 'makes any AI forecasting project a two-year investment, not a six-month pilot.'"*
11. *"Vendor-Foo's whitepaper 'The ROI of AI Demand Forecasting in Mid-Market Retail' (2025) reports 5–8% margin improvement at the retailers in its reference programme."*
12. *"NIST AI RMF 1.0 defines four core functions — Govern, Map, Measure, Manage — with Govern as the cross-cutting function."*
13. *"The client's own three-year point-of-sale data (as loaded into the engagement's bespoke RAG, index v3) shows that the top-20 SKUs by revenue account for 42% of margin-at-risk in the two highest-markdown categories."*
14. *"A Journal of Retailing (2024) peer-reviewed study of AI demand-forecasting in US grocery reports an average 9% reduction in forecast error on seasonal SKUs, with wide variance across retailers."*

Stop the timer at 40 minutes regardless of where you are. Any row you did not finish is counted as "unsure."

### Step 3 — Score against the key (15 min)

Open Chapter 3 and Chapter 2's tier hierarchy. Score each row against the key below. Give yourself:

- **3 points** if category + depth + minimum source tier + one-line mechanism all match.
- **2 points** if category matches and one of (depth / tier / mechanism) is partly off.
- **1 point** if category matches but depth and tier are both off.
- **0 points** if category is wrong or "unsure."

**Scoring key.**

1. **Recent numbers.** Depth: `full-loop`. Min tier: 1 (earnings transcript / regulator filing). Mechanism: training-distribution staleness plus fluency-paraphrase of scope — this is the exact scope-and-figure pattern that Chapter 2's worked example catches (retailer-wide vs. category-scoped; 3.2 pp vs. 200–300 bps). If the figure is more than one quarter old at deliverable date, note the age in the footnote (Chapter 3, "Recent numbers").

2. **Quotes.** Depth: `full-loop` with verbatim match. Min tier: 1 (FT article as primary for the quote, subscription access for the firm; or the CEO's own transcript / public statement). Mechanism: fluency bias plus quote-attribution risk; if the quote-mark-bounded string does not match the source character-for-character, discard the quote and paraphrase with attribution. (Chapter 3, "Quotes".)

3. **Private data.** Depth: `no-AI`. Min tier: `forbid-tier-5`; the row's sourcing path is interview / analyst-firm with named non-public methodology / direct ask / discard — not an AI-generated figure. Mechanism: no retrievable primary on the public web; model produces interpolation. (Chapter 3, "Private data"; analogous to the worked chapter example — retail competitor private results.)

4. **Projections.** Depth: `full-loop` to primary, preserving *methodology* and *range*. Min tier: 1 if a peer-reviewed or regulator projection exists; tier 3 with the methodology appendix if analyst-firm; never a point estimate without a stated method. Mechanism: projection-is-inherently-uncertain plus methodology-collapse in the paraphrase (and advocacy risk if vendor-sourced). (Chapter 3, "Projections".)

5. **Well-established general knowledge, paraphrased.** Depth: `spot-check`. Min tier: 2+ (one anchor reference — a Minto edition, a widely-cited secondary work). Mechanism: stable-source stability; model produces reliably. The caveat from Chapter 3 applies: *"well-established" is a bar the consultant sets, not the model*. (Chapter 3, "Well-established general knowledge, paraphrased".)

6. **Definitions and taxonomies from stable standards.** Depth: *read the clause*; for client-facing exhibits, *quote* the OJ text, do not paraphrase. The ask on this row is effectively `source-match` with a *quote-not-paraphrase* rule. Min tier: 1 (OJ reference). Mechanism: rewording drift risk — the model's paraphrase may drift from the clause's actual scope. (Chapter 3, "Definitions and taxonomies from stable standards".)

7. **Historical facts in widely-reported events.** Depth: `spot-check`. Min tier: 2 (reputable press, OpenAI's own announcement, or widely-indexed reference). Mechanism: common historical fact, reliably known. Elevate to `source-match` if the deliverable depends on *specific detail* (time of day, exact announcement wording). (Chapter 3, "Historical facts in widely-reported events".)

8. **Internally-generated structure.** Depth: not source-verification — MECE audit per `mod-102/01`. Min tier: N/A (the output is a *candidate list*, not a *claim*). Mechanism: structural / completeness risk, not fact-fabrication. (Chapter 3, "Internally-generated structure".)

9. **Recent numbers** (government statistic, stable primary). Depth: `source-match`. Min tier: 1 (BLS release). Mechanism: regulator-stable source; recent-figure freshness still requires reading the specific release, not an aggregator. Pull from the agency, not a data-broker intermediary. (Chapter 3, "Recent numbers" + "Regulator statistics"-shaped row from the worked register.)

10. **Quotes** (with a twist — this is an *internal* / engagement-sourced quote from a client workshop, *not* a publicly sourced AI-paraphrased quote). Depth: `no-AI` in the sense that the quote does not come from a public-web AI research assistant at all — it comes from the engagement's own notes / transcripts. For *AI-verification* purposes, the correct row is `no-AI` with min tier `forbid-tier-5`; for engagement-provenance purposes, the quote still needs the Chapter 5 log-entry hygiene — attendee list, verbatim transcription, recording / notes identifier, consent. If a student categorised this as "Quotes" with `full-loop` against the workshop transcript (rather than against a public source), that is the intent — award full credit; note the Chapter 5 provenance distinction in the review. (Chapter 3, "Private data" extended to client-provided workshop material; Chapter 5, log entries for internal-source material.)

11. **Vendor claims / Projections (overlap row).** Depth: `source-match` with *vendor* label; if the figure is a projection, preserve method and range per the Projections row. Min tier: 4 (vendor, labelled); the row is cited only when nothing more primary exists. Mechanism: vendor advocacy; methodology-collapse risk. (Chapter 3, worked register: "AI-forecasting vendor claims".)

12. **Definitions and taxonomies from stable standards.** Depth: *read the clause*; `source-match` with the quote-not-paraphrase rule. Min tier: 1 (NIST publication). Mechanism: rewording drift risk; the "Govern as cross-cutting" framing is in the NIST text — verify directly, do not rely on the paraphrase. (Chapter 3, "Definitions and taxonomies from stable standards".)

13. **Private data (client-sourced)** — *not* an AI-confabulation risk at the public-web level, but a *corpus-grounded* figure. Depth: `full-loop` adapted to the corpus-grounded path: ground-or-abstain prompt (Chapter 1 Shape B), passage-level citation to the exact rows / tables / query in the bespoke RAG index v3, versioned index identifier, re-run against a later index version if the data refreshes. Min tier: 1 (the client's own data). Mechanism: hallucinated-grounding risk — the bespoke RAG's citation discipline must be passage-level, not document-level. If the RAG is not providing versioned index + passage-level citation + ground-or-abstain behaviour, treat as a public-web assistant with a smaller web and apply full-loop against the *source data* directly. (Chapter 1, "Bespoke RAG over client-provided corpora — the short version".)

14. **Peer-reviewed research.** Depth: `source-match` (steps 1–3 minimum; elevate to `full-loop` if the finding is load-bearing for a deck conclusion). Min tier: 1 (DOI; read the methodology and the effect-size discussion). Mechanism: stable primary — but Chapter 3 is specific that *"well-established" is a bar the consultant sets, not the model*; peer-reviewed research for a sector-specific finding is not reliably well-known to the model and the paraphrase may misstate effect size or scope. Verify the effect size, the sample, and whether the "wide variance" caveat from the paper carries to the deck sentence. (Chapter 3, "Peer-reviewed research" shape; Chapter 2, running retailer-example variants; NB this row is also the one where the model's "it says X" is most often "it says X about a different sub-population" — an instance of the two-report, one-source trap at the sub-scope level.)

Sum your score. Max is 42 (14 rows × 3 points).

- **34–42:** register reflex is strong; use the drill as a quarterly refresher.
- **24–33:** reflex is largely internalised; mistakes cluster on the subtler rows (peer-reviewed as low-risk when it is actually source-match with scope caution; vendor-plus-projection overlap; client-corpus hallucinated-grounding risk). Re-read Chapter 3's "high-confabulation-risk categories" and the "updating the register" triggers, then redo rows you scored 0–1 on.
- **≤23:** the category-to-depth reflex has not yet become habit. Re-read Chapter 3 end-to-end before Exercise 03, and pay specific attention to the "three mechanisms that matter" paragraph in "Why models confabulate — the short version."

### Step 4 — Capture the self-scorecard (5 min)

On a single page, write:

- Your score out of 42.
- The two rows you got most wrong, with the Chapter 3 sentence (which of the eight category rows; which of the four depths; why the minimum tier is what it is) that would have corrected you.
- One pattern across your wrong answers — e.g., *"I set `full-loop` on everything,"* *"I confused Chapter 3's 'Quotes' row with Chapter 2's tier hierarchy,"* *"I treated the client-corpus figure as `spot-check` because the data is the client's own — ignoring the hallucinated-grounding risk in the RAG,"* or *"I missed projection-plus-vendor as an overlap row."* One sentence.
- One concrete behaviour you will install the next time you draft a register. Example: *"Before I accept any AI-asserted figure into the register, I will ask: is this a number, a quote, a private-data fact, or a projection? If it is any of those four, the default depth is `full-loop` unless I can justify in one sentence why not."*

## Expected output

A single-page scorecard:

```
Risk-Register Depth-and-Tier Drill — v0.1 YYYY-MM-DD
Score: XX / 42

Worst-missed rows (two):
  #N — expected: <category>, depth: <full-loop / source-match / spot-check / no-AI>, min tier: <1-4 or forbid-5>.
      Chapter 3 text that would have corrected me: "<sentence>".
  #N — expected: <category>, depth: <...>, min tier: <...>.
      Chapter 3 text that would have corrected me: "<sentence>".

Pattern: <one sentence>.
Installed behaviour: <one sentence>.
```

## Checkpoint

You have passed the lab when all five of these are true:

- You ran the fourteen claims against a timer without re-reading Chapter 3 mid-drill.
- You scored yourself against the key and recorded a numeric score out of 42.
- You named two worst-missed rows with the specific chapter text that would have corrected the miss.
- You named one pattern in your wrong answers and one behaviour you will install the next time you draft a register.
- The scorecard fits on a single page and is legible to your engagement principal.

If you want to stretch:

- **Convert the fourteen claims into a one-page register.** Use the Chapter 3 five-column table (Category / Why high-or-low / Verification depth / Min source tier / Engagement-specific notes). Roll the fourteen rows up into 6–10 category rows (several claims share a row). This is a mini-Exercise-03 using the lab's fixture; comparing your rolled-up register to the Chapter 3 worked retailer register is a useful sanity check.
- **Price the register.** For each category, estimate a per-claim minute-count using the time-cost framing from Exercise 02 Step 10 (if you have measured) or Chapter 2's "about 45 minutes for one load-bearing fact" anchor. Multiply by the claim counts in the fixture. Compare the total to a plausible two-week desk-research budget. If the sum exceeds the budget, the chapter's three resolutions apply — tighten claim count, route off-AI, or renegotiate hours.
- **Redo the drill a month later** with a fresh page and compare scores. The gap — especially on the subtler rows (10, 13, 14) — is where your register reflex has further to go.
