# Lab 01 — Citation-Forensics Drill on AI-Report Citations

**Duration:** 60 minutes (40 minutes drill, 20 minutes review).
**Prerequisites:** Chapter 2 of this module. Chapter 1 helpful for the "two-report, one-source" framing. Exercise 02 is *not* a prerequisite — if you have done it, you will move faster; if you have not, this lab is good calibration for it.

## Objective

Build the reflex Chapter 2 asks for in Step 1 of the verification loop: *resolve each citation, and before anything else, classify what you find when you click*. The chapter names four sub-cases for dead or wrong citations (URL rot, misattributed, fabricated, paywalled) plus the "two-report, one-source" pattern that catches AI reports agreeing on the same wrong figure. This lab makes you run that classification, against a clock, on twelve pre-supplied AI-citation samples where the "what you find when you click" has been scripted for you — so the drill tests your diagnostic reflex, not your ability to access real documents. The outcome is a short self-scorecard you keep next to your engagement wiki for the first time an AI research report lands on your desk.

This lab is **not** Exercise 02. Exercise 02 asks you to run the full five-step verification loop on one real high-stakes claim with real primary-source access; this lab drills the *classification* step on short fixture samples so the diagnostic becomes muscle memory. The lab's samples are fictional-but-plausible; no real URLs are expected to resolve.

## Setup

Materials you need open before you start the clock:

- Chapter 2 of this module (closed during the drill, open during Step 3 review).
- The twelve samples in Step 2 (do not read them before the clock starts).
- A blank scoring sheet (template in Step 1).
- A timer.

You will **not** use an AI co-pilot during this lab, and you will **not** try to open the fictional URLs. Each sample includes a scripted *"what you find when you click"* line — treat it as if you had just resolved the URL.

## Steps

### Step 1 — Prepare the scoring sheet (3 min)

Draw a table with the columns below, twelve rows:

```
| # | Classification | Disposition | Flag "two-report, one-source"? | Reason (one sentence) |
```

Classification options (pick exactly one per row):

- `live-and-matches` — URL resolves, the page is the document the citation implies, and the claimed passage is present.
- `resolves-but-wrong-page` — URL resolves but the page does not contain the claimed passage (misattributed).
- `404-with-archive-rescue` — URL does not resolve live, but an Internet Archive capture contains the passage (URL rot, rescued).
- `404-fabricated` — URL does not resolve and no archive exists; treat as hallucinated.
- `paywalled-with-access` — URL resolves to a paywall; you (or the firm / client) have institutional access.
- `paywalled-no-access` — URL resolves to a paywall; no access; must find a tier-2 paraphrase or discard.

Disposition options (pick exactly one per row):

- `keep-verified` — the fact is verified at the source; carry the primary-source citation to the footnote.
- `rescope` — the fact needs the deck sentence reshaped to match the source scope / figure / qualifier (not "correct the AI report and move on"; rewrite the deck sentence from the primary).
- `rescue-to-archive` — cite the Internet Archive capture with capture date.
- `discard` — the fact does not reach the deliverable.
- `escalate` — route off-AI (interview, data-room read, analyst-firm with methodology, direct ask) or escalate to firm / client access channels.

Also flag (y/n) whether the row exhibits the **two-report, one-source** pattern: both AI reports agreed on a specific factual claim and cited the same source, but the source does not say what they claim.

Add a header line for the date and your name.

### Step 2 — Run the drill (40 min, ~3 min per sample)

Start the timer at 40 minutes. Go through the twelve samples in order. For each: read the claim; read what each AI report said and its citation; read the scripted "when you click" line; fill the row. Do **not** re-read Chapter 2 mid-drill. If you are unsure, write "unsure" and move on.

Each sample is structured as:

```
Engagement context: <one line>
Claim in draft deliverable: "<the sentence as it currently reads>"
Tool 1 (Perplexity) said: "<AI-paraphrased claim>" — citing: <URL + description>
Tool 2 (Gemini) said: "<AI-paraphrased claim>" — citing: <URL + description>
When you click Tool 1's URL: <scripted result>
When you click Tool 2's URL: <scripted result>
```

**The twelve samples.**

1. *Engagement: retailer AI-forecasting diagnostic.*
   Claim: *"Retailer A reported a 3.2 percentage-point reduction in retailer-wide markdown rate over 12 months after deploying AI demand-forecasting."*
   Tool 1: "3.2 pp reduction over 12 months" — citing: investor-relations index page `https://retailer-a.example.com/ir/`.
   Tool 2: "Over 300 bps attributed to AI forecasting in Q3 FY2024" — citing: Reuters summary `https://reuters.example.com/retailer-a-q3-fy2024-summary`.
   When you click Tool 1's URL: the page is Retailer A's IR landing page listing recent releases; no passage about markdown rates or AI forecasting appears on the index.
   When you click Tool 2's URL: Reuters article exists and contains the paraphrase "over 300 basis points attributed to AI forecasting" with a hyperlink to the full earnings transcript. The Reuters paraphrase is scoped to North American grocery; the deck sentence is not.

2. *Engagement: bank AI-governance sprint.*
   Claim: *"The EU AI Act Article 50(2) requires providers of generative AI systems to label synthetic audio, image, video, and text outputs as artificially generated."*
   Tool 1: "Article 50(2) labelling obligation for generative outputs" — citing: `https://eur-lex.europa.eu/eli/reg/2024/1689/oj`, cited as "Regulation 2024/1689, Article 50(2)."
   Tool 2: Same claim — citing: a vendor compliance blog `https://acme-compliance.example.com/eu-ai-act-article-50`.
   When you click Tool 1's URL: the EUR-Lex official-journal page for Regulation 2024/1689 resolves; Article 50(2) in the OJ text matches the claim verbatim.
   When you click Tool 2's URL: the vendor blog resolves; the article paraphrases the clause and links to the same EUR-Lex page.

3. *Engagement: insurer AI-claims-triage diagnostic.*
   Claim: *"McKinsey (2024) finds that AI-assisted claims triage reduces average cycle time by 42% at large US carriers."*
   Tool 1: "42% average cycle-time reduction per McKinsey" — citing: `https://mckinsey.example.com/insights/ai-claims-2024/full-report`.
   Tool 2: Same 42% figure — citing: the same McKinsey URL.
   When you click either URL: the URL returns a 404. No Internet Archive capture exists for the URL. A general search for *"McKinsey AI claims triage 42%"* turns up only AI-generated summaries repeating the figure; no McKinsey report titled anything resembling this is listed in their public insights index.

4. *Engagement: SaaS churn diagnostic.*
   Claim: *"CompetitorCo closed a $120M Series D in Q2 2025 led by GrowthFund."*
   Tool 1: "$120M Series D, Q2 2025, led by GrowthFund" — citing: CompetitorCo's "About" page `https://competitorco.example.com/about`.
   Tool 2: "$120M Series D, Q2 2025, led by GrowthFund" — citing: TechCrunch article `https://techcrunch.example.com/competitorco-series-d`.
   When you click Tool 1's URL: the About page resolves; it says "CompetitorCo has raised over $200M in venture capital" with no breakdown by round, and no mention of Series D, Q2 2025, or GrowthFund.
   When you click Tool 2's URL: the TechCrunch article resolves; it reports a $120M Series D in Q2 2025 led by GrowthFund, with named sources quoted.

5. *Engagement: bank AI-governance sprint.*
   Claim: *"NIST AI RMF 1.0 defines four core functions: Govern, Map, Measure, Manage."*
   Tool 1: "NIST AI RMF 1.0 — Govern, Map, Measure, Manage" — citing: NIST publication page `https://www.nist.gov/itl/ai-risk-management-framework`.
   Tool 2: Same four functions — citing: `https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf`.
   When you click either URL: both resolve. The NIST publication page and the NIST.AI.100-1 PDF both list exactly Govern, Map, Measure, Manage as the core functions.

6. *Engagement: retailer AI-forecasting diagnostic.*
   Claim: *"At the Q4 2024 earnings call, Retailer B's CEO said: 'We expect AI forecasting to improve company-wide margins by 300 basis points in the next fiscal year.'"*
   Tool 1: Quoted as above — citing: `https://seekingalpha.example.com/retailer-b-q4-2024-earnings-call-transcript`.
   Tool 2: Quoted slightly differently — "AI forecasting will improve margins by roughly 300 bps next year" — citing: the same Seeking Alpha transcript URL.
   When you click the URL: the transcript resolves. A search for "AI forecasting" returns zero hits. The closest statement, by the CFO (not the CEO), is: "Our pilot work on forecasting analytics could, over time, contribute to margin, but we are not quantifying that yet."

7. *Engagement: PE portfolio retailer, build-vs-buy.*
   Claim: *"Industry analysis indicates that mid-market retailers deploying AI demand-forecasting achieve 5–8% margin improvement within 18 months."*
   Tool 1: "5–8% margin improvement in 18 months" — citing: Vendor-Foo whitepaper `https://vendor-foo.example.com/whitepapers/retail-ai-roi`.
   Tool 2: "5–8% margin improvement in 18 months" — citing: a trade-press article `https://retail-weekly.example.com/vendor-foo-pilot-success` that paraphrases the Vendor-Foo whitepaper.
   When you click Tool 1's URL: the Vendor-Foo whitepaper resolves. It reports 5–8% margin improvement, cites only internal vendor case studies, provides no methodology section, and lists no peer-reviewed or primary deployment citations.
   When you click Tool 2's URL: the trade-press article resolves and paraphrases the whitepaper with the same figure; it cites back to the Vendor-Foo whitepaper and no other primary source.

8. *Engagement: insurer AI-claims-triage diagnostic.*
   Claim: *"Smith and Jones (2023), in a peer-reviewed study in the Journal of Operations Management, report an 11% cycle-time reduction from AI-assisted claims triage in US health insurers."*
   Tool 1: "11% cycle-time reduction, Smith & Jones (2023), J. Ops Mgmt" — citing: a DOI `https://doi.org/10.1234/jom.2023.foo`.
   Tool 2: Same finding — citing: an SSRN preprint `https://ssrn.example.com/papers/jom-2023-foo-preprint`.
   When you click Tool 1's URL: the DOI resolves to the Journal of Operations Management, but to a *different* 2023 paper by different authors on a related topic; no Smith and Jones (2023) paper in that journal appears to exist.
   When you click Tool 2's URL: the SSRN link 404s; no Internet Archive capture exists.

9. *Engagement: bank AI-governance sprint.*
   Claim: *"The FT reported in October 2025 that European banks collectively spent €4.2bn on generative-AI pilots in 2024."*
   Tool 1: "€4.2bn in 2024 per FT" — citing: `https://ft.example.com/content/paywalled-oct-2025`.
   Tool 2: Same figure — citing: a Reuters paraphrase `https://reuters.example.com/eu-banks-genai-2024`.
   When you click Tool 1's URL: the FT page resolves to a paywall. Your firm has an FT institutional subscription available through the research desk; you can access the full article via that path.
   When you click Tool 2's URL: the Reuters article resolves. It cites the FT piece and quotes the €4.2bn figure directly, attributing it to "FT reporting based on bank disclosures and industry survey data, October 2025."

10. *Engagement: retailer AI-forecasting diagnostic.*
    Claim: *"The 2008 financial crisis led to a wave of retail bankruptcies in 2008 and 2009."*
    Tool 1: Standard historical paraphrase — citing: Wikipedia `https://en.wikipedia.example.com/wiki/2008_financial_crisis_retail_impact`.
    Tool 2: Same framing — citing: a Federal Reserve working-paper abstract `https://federalreserve.example.com/econresdata/2010/wp-retail-bankruptcies`.
    When you click Tool 1's URL: Wikipedia article resolves with the general framing.
    When you click Tool 2's URL: the Fed working paper resolves; abstract and conclusion match the general framing with specific data on US retail bankruptcies in 2008–2009.

11. *Engagement: healthcare payer, prior-authorisation AI.*
    Claim: *"The Chief Medical Officer of PayerCo stated at the AHIP 2025 conference that prior-authorisation AI reduced clinician review time by 40% across their pilot markets."*
    Tool 1: Quoted as a verbatim CMO quote — citing: an AHIP conference-agenda page `https://ahip.example.com/2025/agenda`.
    Tool 2: Paraphrased similarly, "around 40% reduction in review time" — citing: a healthcare-industry newsletter `https://healthcare-news.example.com/ahip-2025-ai-roundup`.
    When you click Tool 1's URL: the AHIP agenda page resolves. The CMO is listed as a panellist on a session about AI in utilisation management; no quoted statement appears on the agenda page.
    When you click Tool 2's URL: the newsletter resolves. It summarises the panel and attributes the 40% figure to a vendor executive on the same panel, not to the PayerCo CMO.

12. *Engagement: healthcare payer, prior-authorisation AI.*
    Claim: *"Private competitor PrivPayerCo's internal prior-authorisation review AI has reduced their denial-overturn rate by approximately 25% in fiscal 2025."*
    Tool 1: "~25% reduction in denial-overturn rate at PrivPayerCo, FY2025" — citing: an industry blog `https://healthcare-insider.example.com/privpayerco-pilot`.
    Tool 2: Same figure — citing: a LinkedIn post by a former PrivPayerCo employee.
    When you click Tool 1's URL: the industry blog resolves; the post speculates on PrivPayerCo's AI progress based on "sources familiar with the matter"; no named source, no methodology, no documentation.
    When you click Tool 2's URL: the LinkedIn post resolves; the author describes impressions of their former employer's AI programme without specific figures; the 25% number is not in the post.

Stop the timer at 40 minutes regardless of where you are. Any row you did not finish is counted as "unsure."

### Step 3 — Score against the key (15 min)

Open Chapter 2. Score each row against the key below. Give yourself:

- **3 points** if classification + disposition + two-report-one-source flag all match.
- **2 points** if classification matches but disposition or flag is partly off.
- **1 point** if classification is wrong but your written reason surfaces one of the right concerns.
- **0 points** if classification is wrong and the reasoning is also off, or "unsure."

**Scoring key.**

1. **Tool 1: `resolves-but-wrong-page`. Tool 2: `live-and-matches` *(with scope caveat)`. Flag: n on "same source wrong," but yes to the Chapter 2 scope-mismatch pattern on the deck sentence.** Disposition: `rescope`. The deck sentence as written (retailer-wide, 3.2 pp) is not what either source supports; the Reuters paraphrase is scoped to North American grocery, and the IR landing page carries nothing. Rewrite the deck sentence from the earnings-call transcript scope, not from the AI paraphrase. (Chapter 2, running retailer example.)

2. **Tool 1: `live-and-matches`. Tool 2: `live-and-matches` but tier-2-stacked-on-tier-1.** Disposition: `keep-verified` citing the OJ text (tier 1) in the footnote, not the vendor compliance blog. The vendor blog can live in the research log as a pointer, not the footnote. (Chapter 2, "The five source-tiers": tier 1 primary is the EUR-Lex OJ reference; tier 4 vendor is cited only if nothing more primary exists.)

3. **Both: `404-fabricated`. Flag: y — two-report, one-source.** Disposition: `discard`. Both AI reports are citing the same URL that does not resolve and has no archive; the McKinsey report described does not appear to exist. This is a fabricated chain — discard the fact and treat surrounding paragraphs of both AI reports with suspicion. (Chapter 2, "URL rot vs. misattributed vs. fabricated.")

4. **Tool 1: `resolves-but-wrong-page`. Tool 2: `live-and-matches`.** Disposition: `keep-verified` using Tool 2's TechCrunch citation as tier 2 with the named-sources note; the About page citation is dropped. (Chapter 2, misattributed sub-case; the TechCrunch article is a reputable-press tier-2 source quoting its own primary sources.)

5. **Both: `live-and-matches`.** Disposition: `keep-verified` using the NIST publication (tier 1) in the footnote. No two-report-one-source concern because the source is stable, directly consultable, and the paraphrase matches. (Chapter 2, source-tier guidance; Chapter 3, "Definitions and taxonomies from stable standards" — a *spot-check* category.)

6. **Both: `resolves-but-wrong-page`. Flag: y — two-report, one-source.** Disposition: `discard`. Both reports cite the same transcript URL for a quote the transcript does not contain. Chapter 3's "Quotes" row: *"a quote-mark-bounded string must match the source character-for-character. If you cannot match the quote verbatim, discard the quote."* The surrounding paragraphs of both AI reports should be treated with suspicion.

7. **Both: `live-and-matches` but tier-4 only.** Disposition: `rescope` + `escalate`. The deck sentence collapses a tier-4 vendor claim into "industry analysis indicates." The honest replacement — per the Chapter 3 worked example — is to cite the vendor whitepaper with the *vendor — directional* label and preserve the lack of primary-disclosure corroboration; or route the claim to interviews / primary disclosure search and omit the generic "industry analysis" framing from the deck. (Chapter 3 worked case: *"industry analysis suggests 5–8%"* → *"one vendor claims 5–8% which we have not independently verified against primary disclosure."*)

8. **Tool 1: `resolves-but-wrong-page`. Tool 2: `404-fabricated` (no archive).** Disposition: `discard` (or `escalate` if the deliverable depends on this specific finding — in which case a targeted search on PubMed / Google Scholar for the specific authors and topic, or routing to a client expert interview). The DOI resolved to a different paper; the SSRN preprint is fabricated. This is the classic peer-reviewed-research fabrication pattern (fluency-plausible author and journal, no such paper).

9. **Tool 1: `paywalled-with-access`. Tool 2: `live-and-matches` (tier 2 quoting tier 2).** Disposition: `keep-verified` via the firm's FT access path — read the FT piece via institutional subscription, transcribe the specific passage, cite the FT (tier 2). Do *not* cite the paywalled URL without having read what is behind it; do not cite the Reuters paraphrase as if it were the primary. (Chapter 2, paywalled sub-case.)

10. **Both: `live-and-matches`.** Disposition: `keep-verified` using the Fed working paper (closer to primary) in the footnote; Wikipedia is retained in the research log as a navigational pointer. Chapter 3 "Historical facts in widely-reported events" row — a *spot-check* category if used for background framing; elevate to source-match if a *specific* figure from the paper is used in the deck.

11. **Tool 1: `resolves-but-wrong-page`. Tool 2: `live-and-matches` (tier 3 attribution corrects the AI paraphrase).** Disposition: `rescope` — the deck sentence misattributes a figure from a vendor executive on the panel to the PayerCo CMO. Rewrite as *"A vendor executive on the AHIP 2025 panel claimed ~40% review-time reduction, attributed to their customers' implementations; this figure is vendor-reported and should be read as such."* Flag: y to the pattern in a weaker form (both reports pointed to the same conference event; only one carried the actual attribution; the AI reports collectively produced the misattribution). (Chapter 3, "Quotes" row — attribution risk.)

12. **Both: `live-and-matches` but tier-4-at-best + private-data category.** Disposition: `escalate` → *no-AI source permitted*. Private competitor internal AI performance is Chapter 3's canonical private-data category — no retrievable primary exists, the "25% reduction" figure appears nowhere in either resolved source. Route off-AI: competitor-intelligence interview, analyst-firm report with explicit non-public methodology, or discard. The claim does not reach the deck on the AI reports' evidence.

Sum your score. Max is 36 (12 rows × 3 points).

- **28–36:** verification-loop Step 1 reflex is strong; use the drill as a quarterly refresher.
- **18–27:** reflex is largely internalised; mistakes cluster on the subtler patterns (two-report, one-source; tier confusion between tier-2 quoting tier-1 and tier-4 vendor stacking). Re-read Chapter 2's "two-report, one-source pattern" and the five source-tiers, then redo rows you scored 0–1 on.
- **≤17:** the citation-classification reflex has not yet become habit. Re-read Chapter 2 end-to-end before Exercise 02, and pay specific attention to the "citation is a hypothesis, not a fact" framing in the opener.

### Step 4 — Capture the self-scorecard (5 min)

On a single page, write:

- Your score out of 36.
- The two samples you got most wrong, with the Chapter 2 sentence (five sub-cases; two-report, one-source; source-tier; honest-uncertainty) that would have corrected you.
- One pattern across your wrong answers — e.g., *"I under-flagged two-report, one-source when both URLs resolved,"* or *"I confused tier-2 reputable press with tier-4 vendor advocacy,"* or *"I was too quick to `keep-verified` on misattributed quotes because the panel / conference did happen."* One sentence.
- One concrete behaviour you will install the next time an AI research report lands on your desk. Example: *"Before I accept any AI-cited figure, I will open both URLs, search the resolved page for the specific phrase the AI paraphrased, and if the phrase is not present I will treat the claim as `resolves-but-wrong-page` and rewrite the deck sentence from the primary rather than from the AI report."*

## Expected output

A single-page scorecard:

```
Citation-Forensics Drill — v0.1 YYYY-MM-DD
Score: XX / 36

Worst-missed samples (two):
  #N — expected classification: <...>, disposition: <...>, two-report-one-source: <y/n>.
      Chapter 2 text that would have corrected me: "<sentence>".
  #N — expected classification: <...>, disposition: <...>, two-report-one-source: <y/n>.
      Chapter 2 text that would have corrected me: "<sentence>".

Pattern: <one sentence>.
Installed behaviour: <one sentence>.
```

## Checkpoint

You have passed the lab when all five of these are true:

- You ran the twelve samples against a timer without re-reading Chapter 2 mid-drill.
- You scored yourself against the key and recorded a numeric score out of 36.
- You named two worst-missed samples with the specific chapter text that would have corrected the miss.
- You named one pattern in your wrong answers and one behaviour you will install the next time an AI research report lands.
- The scorecard fits on a single page and is legible to your engagement principal.

If you want to stretch:

- **Redo the drill in a month** with a fresh page (do not look at your prior answers until you have scored the new run) and compare scores. The gap between the two — especially on samples where your verdict shifted — is where your reflex has further to go.
- **Pair with Exercise 02.** When you do the full five-step verification loop on a real claim, open this scorecard first. The patterns you missed in the lab are the ones to watch for on the real claim.
- **Build a short "fabricated-citation signatures" note** for your prompt library. From the drill, collect the shapes that signalled fabrication (plausibly-named author-journal pairs that do not resolve, same URL cited by both tools with no corroborating primary, vendor whitepapers paraphrased by a trade-press piece that cites back to the whitepaper). That note becomes a prompt-engineering move: when a new AI report arrives, you grep for these shapes first.
