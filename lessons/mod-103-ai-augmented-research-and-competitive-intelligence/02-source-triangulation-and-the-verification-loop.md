# Chapter 2 — Source Triangulation and the Verification Loop

> *An AI assistant's citation is a hypothesis about where a fact came from. The verification loop is what turns the hypothesis into a footnote.*

## Motivation

The triangulation of [Chapter 1](01-commissioning-the-ai-research-assistant-stack.md) tells you where the two assistants agree and where they disagree. It does not tell you that the agreed-on fact is true. Both assistants can retrieve the same miscounted figure from the same aggregator; both can paraphrase the same quote into the same misattribution; both can agree that a paper says X when the paper says the opposite.

The verification loop is the discipline that closes the gap between *the assistants agreed* and *the primary source actually says*. It has one invariant: **no AI-generated fact enters a deliverable unverified against a primary source, and the raw-source citation carries through to the exhibit footnote**. That sentence is the operating rule for this module; everything in this chapter operationalises it.

The failure mode the rule exists to prevent is not rare. In the Dell'Acqua *et al.* field experiment on consultants with GPT-4, participants who accepted AI output uncritically on tasks *outside* the model's reliable frontier produced worse outputs than peers who did not use AI at all — and did so with higher confidence. A deck full of AI-sourced facts, each defensible only "because the model cited it", is the archetype of that failure mode at engagement scale. The verification loop is what keeps you on the useful side of the jagged frontier.

## Core concepts

### The five source-tiers, from primary to AI-paraphrase

Not every citation is equal. Make the hierarchy explicit on your workpaper and in the exhibit footnote, so a partner can see at a glance how heavy the evidence is. Rough tiers from most-trusted to least:

1. **Primary sources.** The document the fact originates in. Regulator filings (SEC 10-K, 20-F, 8-K; EDGAR; equivalent in the client's jurisdiction); audited annual reports; court decisions; original statutory texts; peer-reviewed research papers reporting original findings; government statistical releases from the originating office; raw transcripts of earnings calls or public speeches; original interview transcripts where you were in the room.
2. **Authoritative secondary sources.** Reporting that quotes and cites primary sources traceably. Reputable trade press with named reporters and explicit citation (FT, WSJ, Reuters sector reporting, Nikkei, Bloomberg, NYT business reporting); major-outlet reference works with editorial correction practices.
3. **Analyst-firm and research-house reports.** Secondary synthesis with their own editorial filters (Gartner, Forrester, IDC, McKinsey Global Institute, BCG, Bain publications, Deloitte Insights). Treat as hypotheses with named sources, not as primary. Analyst firms occasionally publish primary research of their own; when so, note it as such and look for the methodology appendix.
4. **Vendor and advocacy content.** Content whose author has a position (vendor whitepapers, trade-association briefs, lobbying submissions, advocacy-NGO reports). These may be accurate — they are not automatically wrong — but their provenance is the *source's own interest*. Cite only when nothing more primary exists; label them explicitly as *vendor / advocacy* in the footnote.
5. **AI-generated paraphrase.** The output of a Perplexity / Gemini / Claude report. *Not a source*. A pointer to possible sources that must be followed to tier 1–3.

The exhibit footnote in a client-facing deck cites tier 1 ideally; tier 2 when tier 1 is behind a paywall the client has access to but you cannot reproduce; tier 3 with the caveat; tier 4 with the label; tier 5 **never**. Any slide whose footnote resolves to "per Perplexity" or "per Gemini Deep Research" is a slide that failed the verification loop and should not have shipped.

### The verification loop, in five steps

Given a candidate claim (from a triangulated pair of AI reports, or from a single tool when the risk category is low — see [Chapter 3](03-the-ai-confabulation-risk-register.md)), the loop is:

1. **Resolve each citation.** Open the URL. If the URL does not resolve, the citation is dead — note it and either find a live replacement or discard the fact. If the URL resolves but the page does not contain the claimed passage, the citation is misattributed — same disposition.
2. **Read the primary source yourself for the specific claim.** Not the whole document — the passage the claim is drawn from, plus enough context to know you are not ripping it out of a qualifying clause. If a figure is reported as "$3.2B in 2024 revenue" and the source is a 10-K, you read the revenue table and its note, not just the summary line.
3. **Transcribe the exact wording and figure into your workpaper.** Not a paraphrase — the verbatim text. The paraphrase goes into the deck later and is a separate act; the workpaper record is what you will defend in a partner pre-read or a client challenge.
4. **Compare to the AI report.** If they match, the fact is verified at the source. If they differ — figure, date, scope, qualifying clause — the AI report is wrong and is discarded. Do not "correct the AI report" and move on; the whole point of the loop is that you are now working from the source, not from the report.
5. **Carry the citation forward.** The verified primary source — document identifier, section / page / paragraph, publication date — is what the exhibit footnote will cite. The AI report is retained in the research log (Chapter 5) as part of the provenance chain but is *not* what the footnote says.

Each step is cheap in isolation. Running the loop for 50 facts across a two-week desktop phase is not cheap; this is why [Chapter 3](03-the-ai-confabulation-risk-register.md)'s per-category verification depth exists — you spend the budget where the confabulation risk is highest, and spend less where the general-knowledge paraphrase is of the kind the model reliably gets right.

### The "two-report, one-source" pattern that catches fabricated citations

A specific pattern the verification loop surfaces, which is easy to miss without discipline:

- Perplexity reports *figure X* citing *source A*.
- Gemini reports *figure X* citing *source A*.
- Source A, when opened, says *figure Y* (or does not say anything about this question at all).

Both AI reports were anchored on the same training-data paraphrase of source A; neither actually consulted the source freshly; both produced the same wrong figure with the same citation. This is not a triangulation victory. It is the *same* mistake repeated — and it is the most common way that a confident, cited, triangulated fact turns out to be wrong.

The procedural counter is simple: *every* flagged load-bearing fact, even when the two independent reports agree, gets step 2 of the loop (read the source yourself) before it enters the deliverable. "They both said the same thing" is not a verification. "They both said the same thing and the source actually says that" is.

### When citations do not resolve — the four sub-cases

The most time-consuming part of the verification loop is dead or wrong citations. Each has a different disposition.

- **URL rot.** The original source existed and now 404s. If the fact is otherwise important, search for an archived copy (Internet Archive / Wayback Machine for public pages; specific archival services for regulator filings) and cite the archived version with the capture date. If the Wayback capture does not show the claimed passage, treat as the next case.
- **Misattributed URL.** The URL resolves but the page does not contain the claim. The AI assistant produced a plausible-looking citation that is not real. Search for the actual source by phrase; if found, use it; if not, discard the fact.
- **Fabricated URL.** The URL does not resolve and no archived version exists. Treat as hallucinated; discard the fact. Do not take the surrounding paragraph on faith just because the fact that was fabricated was only a small part.
- **Paywalled / access-gated.** The URL resolves to a paywall. If the client or your firm has institutional access, read it there; if not, locate a tier-2 secondary source that quotes it and cite the secondary explicitly as a paraphrase of the primary, or discard. Do not cite the paywalled URL without having read what is behind it — the same AI assistant has often never read what is behind it either.

Keep a short note next to every discarded fact. The pattern of discards (many fabricated URLs from one tool; a cluster of URL rot in a specific sector) is diagnostic for how the tool is behaving this quarter and informs the per-category depth settings in Chapter 3.

### Carrying the citation to the exhibit footnote

The *exhibit footnote* — the small-print line under a chart or quote in a client deliverable — is the terminus of the verification loop. The invariant is:

> The footnote names the primary source that *you personally read*, at the level of specificity that would let a hostile reviewer open the document and see the passage.

Operationally:

- A figure from a 10-K → *Company name, 10-K for fiscal year X, filed YYYY-MM-DD, "Results of Operations", p. NN* (with the EDGAR / regulator URL for electronic access).
- A regulation clause → *Regulation 2024/1689 (EU AI Act), Article 50(2), OJ L 12 July 2024* (not "per the EU AI Act").
- A peer-reviewed finding → *Authors (Year), "Title", Journal, Vol(Issue), p. NN, doi:...*.
- A regulator statistic → *Office / Agency, Publication, Year, Table NN* (with the stable URL for the release).
- A trade-press paraphrase (tier 2) → *Reporter name, Outlet, Headline, YYYY-MM-DD, section link* (not "per news reports").
- A vendor report (tier 4, with label) → *Vendor name, Publication title, Year, p. NN (vendor publication — directional)*.

The footnote is not where you show how clever the research was. It is the contract with the reader: *this is the document where this fact lives, and I have read it.* The AI tools that helped you find the document do not appear in the footnote; they appear in the research log ([Chapter 5](05-the-research-charter-and-the-research-log.md)).

### Honest uncertainty — what to do when the primary source says "it depends"

Sometimes the verification loop reveals that the fact is softer than the AI report made it appear. The primary source gives a range; the methodology is contested; the figure is historical and a current equivalent does not exist; different regulators report the same quantity differently. The honest response in the deliverable is to *carry the range through*, not to collapse it for presentation. Exhibit patterns that preserve honest uncertainty:

- A central figure with a stated range in the subtitle or footnote.
- Scenario columns (low / central / high) with the method per column named.
- A "figure disputed across sources" annotation when two authoritative primaries disagree, with a one-line account of why.

This is the [`mod-109`](../../mod-109-honest-uncertainty-and-anti-hallucination/) discipline applied at the exhibit layer, and the Likierman "delivery" element — that judgement is observable in how you present what you do and do not know. Collapsing an honest range to a single confident point number *because the AI report did* is a specific form of the confidence-without-accuracy failure.

### When to re-prompt vs. when to move on

A triangulated pair does not always produce a verifiable fact. Three situations occur regularly:

- **Both reports disagree, both claim the same framing.** Re-prompt with a *scoped* Shape A query asking each tool for the single most primary source for the specific disagreement. Often one tool finds the primary and the other does not; the primary resolves the disagreement.
- **Both reports produce only tier-3 or tier-4 sources.** The fact may not be well-established publicly. Decide whether the claim is load-bearing. If yes, escalate — a targeted interview ([`mod-104`](../../mod-104-ai-augmented-interviews-and-qualitative-synthesis/)), a client data-room query via NotebookLM, or scoping the claim out of this deliverable. If no, soften the deck sentence and label the tier.
- **Both reports produce a confident fabricated chain.** The discipline is simply to discard, not debug. A fabricated primary citation is a signal to distrust the surrounding paragraph of the AI report. Re-prompting on the same tool is not useful; prompt a third independent tool or go directly to the source (regulator search, PubMed / Google Scholar, EDGAR). If no primary source exists after a good-faith look, the claim does not reach the deliverable.

The budget move is to set a *verification-depth budget* up front per claim category (Chapter 3) so you do not spend a half-day chasing a single fabricated citation that should have been discarded in minutes.

## Example: one claim through the full loop

Continue the retailer worked example. The claim at the end of [Chapter 1](01-commissioning-the-ai-research-assistant-stack.md): *"Peer retailers deploying AI demand-forecasting report markdown reductions in the range of X–Y percentage points over Z months."*

**Perplexity report says:** "Retailer A reported a 3.2-percentage-point reduction in markdown rate over 12 months after deploying AI demand-forecasting, per its Q3 2024 earnings call." Citation: a URL to Retailer A's investor-relations page.

**Gemini report says:** "Retailer A disclosed a markdown reduction of 'over 300 basis points' attributable to AI forecasting in its Q3 FY2024 earnings call." Citation: a URL to a Reuters summary of the earnings call.

**Step 1 — resolve each citation.** The Perplexity URL goes to Retailer A's IR page, which lists recent earnings releases but is a static index; it does not contain the claim text. The Gemini URL goes to a Reuters article, which exists and contains the paraphrase cited.

**Step 2 — read the primary source.** Find Retailer A's Q3 2024 earnings call transcript (the company's own transcript PDF or a transcript on SEC EDGAR / an investor-service transcript). Search for "markdown" and "forecasting". The CFO's prepared remarks include: *"Our AI-assisted forecasting pilot in the North American grocery category contributed roughly 200 to 300 basis points of reduction in excess markdowns over the prior year, within that category."*

**Step 3 — transcribe the verbatim text.** Copy the quoted sentence and its context (the next and previous paragraphs) into the workpaper. Note the speaker, the date of the call, and the page / timestamp.

**Step 4 — compare to the AI reports.** Both AI reports overstated the scope ("retailer-wide", not "within North American grocery category"); one of them overstated the figure (3.2 pp vs. 200–300 bps, i.e. 2–3 pp); one of them cited a URL that did not actually contain the claim. The AI reports are wrong, in specific scopable ways. Discard both paraphrases.

**Step 5 — carry the citation forward.** The deck sentence becomes: *"In North American grocery, Retailer A reported markdown reductions of ~200–300 bps attributable to AI-assisted forecasting in FY2024.* ¹*"* Footnote: *Retailer A, Q3 2024 earnings call transcript, CFO prepared remarks, {date}, {page or timestamp}, {stable URL}*. The AI reports are retained in the research log.

**Honest uncertainty carried through.** The deck does not claim retailer-wide or industry-wide lift. The sentence is scoped as the source scopes it. The slide notes the category-specific nature of the figure and does not generalise it to the full P&L without additional evidence — which is a call-out to commission further analysis in [`mod-105`](../../mod-105-ai-augmented-quantitative-analysis-and-modelling/) for the client's own P&L.

**What the loop cost.** About 45 minutes for one load-bearing fact. For a diagnostic memo with ~20 such facts, the verification pass is a day; for a steering-committee deck with 60–80, it is the better part of the week before partner review. That cost is what the [Chapter 3](03-the-ai-confabulation-risk-register.md) risk register lets you allocate deliberately — spending it where the confabulation category is high, not uniformly.

## Summary

- The verification loop closes the gap between *the assistants agreed* and *the primary source actually says*. Its invariant: no AI-generated fact enters a deliverable unverified against a primary source; the raw-source citation carries to the exhibit footnote.
- Make the five source-tiers explicit on your workpaper (primary → authoritative secondary → analyst-firm → vendor / advocacy → AI paraphrase). Footnotes resolve to tier 1 by preference; tier 5 never.
- The loop has five steps: resolve each citation; read the primary source yourself; transcribe the verbatim text; compare to the AI report; carry the primary-source citation to the footnote.
- The "two-report, one-source" pattern — both AI reports confidently citing the same source for a wrong fact — is specifically what the "read the source yourself" step catches.
- Dead and wrong citations have four sub-cases (URL rot, misattributed, fabricated, paywalled) with different dispositions; keep a note on the pattern of discards as a signal about tool behaviour.
- The exhibit footnote names the primary source you personally read, at the specificity that lets a hostile reviewer open the document. The AI tool that found the source does not appear in the footnote; it appears in the research log.
- Honest uncertainty — ranges, scenario spreads, disputed-across-sources annotations — carries through from the verification loop to the exhibit. Do not collapse a soft range because the AI report presented a hard number.
- The verification budget per claim is set by the per-category confabulation risk register in [Chapter 3](03-the-ai-confabulation-risk-register.md).
