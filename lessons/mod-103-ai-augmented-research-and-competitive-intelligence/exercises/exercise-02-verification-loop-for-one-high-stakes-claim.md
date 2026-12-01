# Exercise 02 — Verification Loop for One High-Stakes Claim

**Estimated effort:** 3 hours.

## Objective

Take a single load-bearing candidate claim from your triangulation memo (Exercise 01, or an equivalent) and run it end-to-end through the Chapter 2 verification loop — resolve each citation, read the primary source yourself, transcribe the verbatim text, compare to the AI reports, and produce the exact exhibit-footnote sentence that will carry the primary-source citation to a client-facing deliverable. The output is a verified-claim workpaper plus the deck-ready sentence and footnote; the point is to experience both the *discipline* and the *cost* of the loop on one high-stakes example, so that the Chapter 3 risk register's depth allocations feel honest rather than theoretical.

The exercise is deliberately single-claim. Doing it on one claim well is more instructive than doing it badly on ten.

## Prerequisites

- [Chapter 2](../02-source-triangulation-and-the-verification-loop.md) of this module.
- [Exercise 01 of this module](exercise-01-commission-two-ai-research-assistants-and-triangulate.md), or an equivalent prior output: a triangulation memo with at least one *high-stakes* candidate claim, two independent raw AI outputs, and the claim's citation pointers. If you are entering this exercise without Exercise 01 artifacts, pick a public claim of consulting-realistic stakes — a disclosed revenue figure from a public company, a specific regulator figure, a peer-reviewed research finding — and produce a lightweight Exercise 01 pair of runs first.
- Access to the primary-source infrastructure the specific claim requires: SEC EDGAR / equivalent regulator-filing search; the Internet Archive Wayback Machine; a DOI resolver for peer-reviewed work; the institutional-access path for any paywalled primary (your firm's or the client's).
- A workpaper folder from Exercise 01 you can extend with a `claims/` directory.

## Steps

1. **Pick the claim.** From the triangulation memo, choose one claim that (a) will visibly appear in a deliverable sentence or exhibit and (b) is in a high-confabulation-risk category (recent number, quote, projection, private-data adjacent, or a peer-reviewed finding specifically stated). Write the candidate sentence as it would currently appear in the deliverable, with AI-report wording, and mark the specific words that are factual load-bearing (figures, dates, scope, attribution).
2. **Build the claim entry.** Create `claims/{YYYY-MM-DD}-{slug}.md` seeded with the Chapter 5 schema: Entry ID, claim being established, tied issue-tree branch (where applicable), risk category, tool runs (copy from the Exercise 01 log entries). Leave the Verification and Disposition sections empty for now.
3. **Resolve each citation (Loop Step 1).** For every citation the two AI reports attach to this claim: open the URL. Record whether the URL resolves; whether the resolved page is the document the citation implies; and whether the page contains the specific passage the claim is drawn from. If a URL does not resolve, attempt the Wayback Machine capture nearest the AI run date. Note every citation's status in the claim entry (live-and-matches / resolves-but-wrong-page / 404-with-archive-rescue / 404-fabricated / paywalled-with-access / paywalled-no-access).
4. **Read the primary source (Loop Step 2).** Go to the most primary document the claim resolves to — a 10-K or equivalent filing, the full text of the regulation or standard, the peer-reviewed paper with DOI, the earnings-call transcript, the government statistical release. Read the specific passage *and its surrounding context*: the section introduction, the methodology footnote, the qualifying clauses, the next paragraph. You are looking for scope, caveats, date, and measurement-method details the paraphrase may have dropped.
5. **Transcribe verbatim (Loop Step 3).** Copy the exact passage(s) into the claim entry — not a paraphrase. Include enough surrounding context that the scope is unambiguous. Capture the speaker, section, page / timestamp / paragraph identifier, publication date, and the stable URL or EDGAR-style document identifier. If the passage requires reading a table rather than a sentence, transcribe the relevant cells and the table title / note.
6. **Compare to the AI reports (Loop Step 4).** Write a specific comparison, point-by-point: *what the AI reports claimed* vs. *what the primary source says*. For each point of difference — figure value, scope, date, qualifying clause, attribution — note the delta and whether the AI version is wrong, partially right (e.g., right figure, wrong scope), or a defensible summary. Where the primary source is silent on something the AI report asserted, treat that as wrong-by-fabrication.
7. **Write the deck-ready sentence (Loop Step 5).** Draft the sentence as it should appear in the deliverable, honest to what the primary source actually says — including the scope the paraphrase dropped, the range or qualifier the paraphrase collapsed, and the attribution at the specificity the source supports. The sentence should pass a hostile-reviewer sanity check: a sceptic reading only the sentence and the footnote, and then opening the footnote's source, should find the sentence defensible.
8. **Write the exhibit footnote.** The footnote names the primary source you personally read, at the level of specificity that would let a hostile reviewer open the document and find the passage. Follow the Chapter 2 patterns: *Company, Filing / Transcript / Release, Section, Date, Stable URL* for corporate sources; *Regulation / Act, Article, OJ Reference* for statutes; *Author(s), "Title", Journal, Vol(Issue), Page, doi:...* for peer-reviewed. The AI tools do **not** appear in the footnote.
9. **Record the disposition.** In the claim entry, record the discrepancies found with the AI reports; which AI-asserted claims were wrong, misattributed, or defensible-summary; the deck sentence; the footnote; the sign-off line for the consultant (yourself) with the date. If the primary source turned up a soft range or scenario spread, note the honest-uncertainty treatment the deck will preserve.
10. **Tally the cost.** Log the wall-clock minutes spent on each loop step. Note which step cost the most and why (dead URLs; needing to read a long filing to find one sentence; chasing an archived capture). This diagnostic feeds Exercise 03's register — the depth you set per category will be defensible only if you have actually priced the loop.

## Starter guidance

- The common failure is the "correct the AI report" shortcut: the primary says 200-300 bps and the AI report said 3.2 pp, so the consultant edits the AI report to match. This smuggles the AI's *framing* (retailer-wide, say) past the verification; it is the loop equivalent of pasting the Perplexity paragraph into the deck. The discipline is to write the deck sentence *from the primary source*, not from the AI paraphrase.
- Read more of the primary than you think you need. The qualifying clause two paragraphs away often changes the deck sentence meaningfully (segment-specific; FY vs. calendar; pro-forma vs. reported; constant-currency vs. headline).
- If the primary turns out to be behind a paywall you cannot access, do not substitute a tier-3 analyst-firm paraphrase quietly. Either escalate (firm / client access channels), find a tier-2 reputable-press account that quotes the primary (and cite the secondary as a paraphrase, with the limitation named), or discard the claim. The sign-off chain in [`mod-109`](../../mod-109-honest-uncertainty-and-anti-hallucination/) will not accept "we used the analyst-firm number because the primary was paywalled" without an explicit record of the limit.
- If the AI reports both cited the *same* source and the primary read contradicts them, treat the surrounding paragraphs of the AI reports with suspicion — one load-bearing fabrication is a signal to re-check the lighter claims that rode alongside it.
- Preserve ranges honestly. If the primary says "200-300 bps", the deck sentence does not say "250 bps" or "~3%". Pick a scope-faithful phrasing (*"roughly 200-300 bps"*, *"a 200-300 bps reduction"*) and keep the range in the exhibit.
- If you spent more than 60 minutes chasing a single fabricated citation chain, stop and discard. That minute-count is itself the signal the loop is working correctly, and the register (Exercise 03) will encode it.

## Acceptance criteria

The deliverables are complete when:

- `claims/{YYYY-MM-DD}-{slug}.md` exists and follows the Chapter 5 schema.
- Every citation from the two AI reports has a documented resolution status (live-and-matches / resolves-but-wrong-page / 404 with or without archive / paywalled with or without access).
- The primary source has been read directly (not via an AI paraphrase of it) and the relevant passage is transcribed verbatim into the claim entry with the specific page / section / paragraph identifier.
- The comparison between the AI reports and the primary source is itemised — figure, scope, date, qualifier, attribution — with each delta labelled (wrong / partially right / defensible summary / fabrication).
- The deck-ready sentence exists, is written from the primary source rather than from the AI paraphrase, preserves any honest range the source supports, and passes a hostile-reviewer sanity check against the footnote.
- The exhibit footnote names the primary source at the specificity that lets a hostile reviewer open the document; the AI tools used to find the source are not in the footnote.
- The disposition is recorded: discrepancies, deck sentence, footnote, sign-off, honest-uncertainty treatment.
- The time cost per loop step has been logged.
- If the claim could not be verified to a primary source, the discard is recorded and the reason is stated (fabricated citation chain / inaccessible primary / primary contradicts the claim beyond a defensible reshape).

## Stretch goals

- **Run a hostile-reviewer prompt against the verified sentence.** Paste the deck sentence and the footnote into a fresh session of your model of choice and prompt it as a sceptic ([`mod-102/04`](../../mod-102-hypothesis-driven-consulting-with-ai-copilots/04-the-model-as-sceptic-disconfirming-evidence-and-counter-hypothesis-prompting.md)): *"Try to refute this claim. What qualifying clauses would a hostile reviewer surface, given only the cited source?"* Capture the output; iterate the deck sentence where the sceptic raises a real objection.
- **Run the loop on a second claim and diff the time cost.** The second claim from the same category should be faster; the second claim from a different category may be very different. The diff is a direct input to the Exercise 03 register — you now have calibration points, not estimates, for per-category depth cost.
- **Build a verified-sentence pair.** For your verified claim, write both (a) the terse boardroom version (one sentence, one range, one footnote) and (b) the full workpaper version (the paragraph with scope, methodology, and limitations named). Partners often ask for both forms; practising the compression is cheap after the loop is done.
- **Save everything to the engagement workpaper.** The claim entry, the verbatim transcription, the time log, and the sign-off are consumed by Exercises 03 and 04 and by the engagement's eventual sign-off chain in [`mod-109`](../../mod-109-honest-uncertainty-and-anti-hallucination/).
