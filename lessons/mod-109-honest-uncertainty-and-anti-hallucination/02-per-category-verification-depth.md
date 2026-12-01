# Chapter 2 — Per-Category Verification Depth: The Confabulation Risk Register

> *Verification depth is not uniform. Each claim category has a known confabulation risk and a matching verification protocol. The engagement team runs the protocol by claim type, not by gut feel.*

## Motivation

A uniform verification policy — "verify everything to the same depth" — fails in two directions at once. On the high-risk end, it under-verifies the categories that destroy an engagement: a confabulated regulation citation, a wrong recent number, a quote that was never said. On the low-risk end, it over-verifies the categories that are essentially stable — a one-line paraphrase of what MECE means, a definition of SCQA, a reminder of how a VAR works. The engagement that over-verifies the low end has no time left to do the real work; the engagement that under-verifies the high end puts a confabulated regulation citation in front of General Counsel.

The practical answer is a **risk register by category**. Chapter 1 installed the norm; this chapter installs the policy that operationalises the norm at tempo. The register names the categories, states the confabulation risk per category, and specifies the verification protocol — source type, reviewer role, evidence of verification — that each category requires before a claim crosses the engagement boundary.

The register in this chapter is a starter. Every engagement adapts it: a governance-advisory engagement treats regulatory text differently from a go-to-market engagement; a PE diligence treats target-company private claims differently from an internal transformation. Exercise 01 at the end of the module is to produce the engagement's own version.

## Core concepts

### The seven categories

Every claim in an AI-augmented engagement falls into one of seven categories by the kind of statement it is and where its truth-conditions live. The categories are approximately ordered by confabulation risk, high to low, in the current frontier-model generation. The risk ranking is informed by Dell'Acqua *et al.* (2023) and the broader hallucination-benchmark literature (see [`resources.md`](resources.md)); the ranking is not a benchmark score — it is a working ordering a consultant uses to shape policy.

1. **Recent numbers.** A specific quantitative claim with a date within the last 18 months or depending on data the model was not trained on. "US retail-media ad spend in 2024," "the EU AI Act's final fine ceiling," "the number of OpenAI enterprise customers as of Q3." These are the most dangerous category because the fluency of the model's response does not degrade when the training data has gaped.
2. **Direct quotes.** Any claim of the form "X said Y" where Y is reported as a direct quotation. The combination of fluent-sounding paraphrase and verbatim-looking formatting is the signature of this category's failure mode.
3. **Regulatory and legal text.** Specific articles, clauses, sections, section numbers, and effective dates of a law, regulation, standard, or executive order. The model often has approximately the right language and the wrong article number, or the right article and the wrong jurisdiction, or the right jurisdiction and a repealed version.
4. **Private-data claims.** Any statement about a specific private company's internal numbers, strategy, staffing, contracts, or incidents that is not a public-market disclosure. "ACME's ERP migration costs rose by \$12M after their Oracle re-negotiation" falls here. The model will produce fluent, specific, and often entirely invented claims in this category.
5. **Future projections.** Any claim with a date in the future — market sizes, adoption curves, cost forecasts. Models produce point estimates where the underlying forecast is either a range or non-existent, and the model does not label the distinction.
6. **Case citations and public-record references.** Court cases, regulator enforcement actions, standards numbers, academic papers, book chapters. Confabulation here is common and asymmetric: the model invents plausible-sounding case names and paper titles that do not exist.
7. **General-knowledge paraphrase.** Textbook-level restatement of a non-current, non-contested, non-specific claim: what MECE is, what Minto's SCQA stands for, what a driver tree is, what NIST AI RMF 1.0's four functions are. The lowest-risk category; still verified, but with lighter protocol.

A claim that spans categories is treated at the risk level of its highest category. "The EU AI Act's Article 50 requires transparency about AI-generated content in consumer-facing contexts, which Microsoft has implemented across Copilot since Q2 2024" is a regulatory-text claim plus a private-data claim plus a recent-numbers claim; it gets the regulatory-text protocol *and* the private-data protocol *and* the recent-numbers protocol.

### The verification protocol by category

Each category has three fields: **required source type**, **required reviewer role**, and **required evidence of verification** (what shows up in the sign-off ledger). The matrix below is the policy. Chapter 5 encodes how the policy runs.

| Category | Required source type | Required reviewer | Evidence of verification |
|---|---|---|---|
| Recent numbers | A single named primary source (regulator filing, audited financial statement, industry report with report ID, vendor earnings release) **plus** a sanity-check against one independent secondary source | Analyst verifies; consultant or principal second-reader | Linked primary source, linked secondary source, screenshot or PDF excerpt, delta note if the two sources disagree |
| Direct quotes | Original transcript (recording, published transcript, sworn testimony, cited interview) with timestamp or page | Analyst verifies; consultant second-reader on any quote appearing in a client-facing deliverable | Timestamp or page, link to transcript, note confirming the quote is unedited (ellipses explicit) |
| Regulatory and legal text | The official publication of the regulation (EUR-Lex, Federal Register, NIST publication, ISO catalogue entry) at the specific article / section / clause cited | Analyst verifies; consultant second-reader; **engagement-partner or client-side legal partner** for any clause that drives a client recommendation | Link to the official source at the specific article, effective date confirmed, consolidation history noted if the text has been amended |
| Private-data claims | Either (a) a public primary source (SEC filing, court record, trade press with the actual datum, vendor case study), or (b) a non-public source the client has explicitly provided, or (c) the claim is dropped | Analyst verifies for (a) and (b); consultant second-reader; if (c), consultant removes the claim and leaves a research-log note | Link to the source, or the engagement-provided document reference, or the ledger note recording the drop |
| Future projections | The underlying forecast's primary source (McKinsey / BCG / IDC / Gartner published report with the methodology appendix accessible) **and** the range, not just the point estimate; if the model provided a point estimate, the primary-source range is substituted into the deck | Analyst verifies; consultant second-reader on the range's methodology (bottom-up? expert-panel? extrapolation?) | Linked primary source, methodology summary, range as authored by the original forecast |
| Case citations and public-record references | A link to the case / paper / enforcement action **that opens and shows the content claimed**; "Google says there's a case called X" without the case opening is not verification | Analyst verifies that the cited artifact exists; consultant verifies that the cited artifact says what the deliverable says it says | Working link, PDF or snippet, re-read confirmation |
| General-knowledge paraphrase | Any reasonable secondary source will suffice (textbook, authoritative reference, firm's internal knowledge base) | Consultant alone; no second reader required unless the paraphrase is the governing thought of a slide | Named source; no screenshot required |

Two meta-rules sit above the matrix:

- **The second reader must be a different human than the first.** Even if the second reader "just reads over it," two humans in the chain is the policy. This is not redundancy for its own sake — it is the specific check against the failure mode where the first reader inherits the model's framing and reads the primary source looking for confirmation, which the brain supplies.
- **The engagement partner, or their delegate, signs off on everything in the top three categories before external exposure.** Not everything in every category; the top three (recent numbers, direct quotes, regulatory and legal text), because those are the categories where an error ends an engagement. Chapter 5 implements this via the sign-off chain.

### What "primary source" means in each category

The register's effectiveness depends on a shared, specific definition of "primary source" per category. Loose definitions are where the discipline leaks.

- **For recent numbers:** the authoring body of the datum — the regulator who published the filing, the firm whose earnings call it is, the research house whose industry report has the number. A Perplexity summary that repeats the number is not the primary source; the report ID the summary links to is the primary source, and the consultant has opened it.
- **For direct quotes:** the recording or the published transcript; if neither exists, a signed note from the person who conducted the interview confirming the quote is accurate and the context is not misrepresented. A journalist's article quoting the person is secondary; the journalist's recording or original notes are primary (and typically unavailable), so the journalist's article plus a second independent quote of the same substance is the normal working approximation.
- **For regulatory and legal text:** the publisher of record — EUR-Lex for EU regulations, the Federal Register for US federal regulations, NIST's publication portal for NIST publications, ISO's catalogue for ISO standards, the relevant national gazette for other jurisdictions. A model's paraphrase of what the regulation says is a draft; the official text at the specific article is the primary source.
- **For private-data claims:** a public filing (10-K, 10-Q, 8-K, S-1, prospectus, regulator order), a court filing, a trade-press article with a named source and a named datum, a vendor-published case study. The client's own documents when the client has provided them. Importantly: a *second* model's agreement is not a source; two models from the same training-distribution may confabulate identically.
- **For future projections:** the authoring research house's methodology appendix, not the executive-summary number. "McKinsey projects \$4.4T of annual GenAI value" is a model-friendly line; the primary source is the report that specifies the range, the scenarios, and the sector decomposition, and the deliverable uses the range.
- **For case citations and public-record references:** the case docket, the published paper's canonical URL (DOI, arXiv ID, publisher page), the enforcement action's regulator release page. The citation must resolve to the content.
- **For general-knowledge paraphrase:** an authoritative reference. The firm's internal knowledge base is typically fine; a textbook is fine; Wikipedia may be fine for definitional claims but not for current-state ones.

### The category-by-tier decision shortcut

Some teams find a second cut useful: for each category, decide the verification tier before the engagement starts, not inside each claim.

| Tier | Protocol | Typical categories |
|---|---|---|
| **T0 — fail-closed** | Claim does not enter the deck without the primary source linked, second-reader verified, and partner sign-off | Regulatory and legal text that drives a recommendation; recent numbers that anchor a sizing; direct quotes on-the-record |
| **T1 — standard** | Primary source linked, second-reader verified; no mandatory partner sign-off at claim level (partner signs off on the slide) | Recent numbers in context; private-data claims from public filings; future projections with the range |
| **T2 — light** | Named secondary source; no second-reader required | General-knowledge paraphrase |
| **T3 — labelled-speculative** | Claim is explicitly marked in the deliverable as model-generated or model-suggested; no load-bearing use | Hypothesis-candidate lists, counter-argument explorations, synthesis-draft content held aside for refinement |

The tier is a planning tool; the matrix is the operational rule. Both live in the engagement's verification policy artifact (Exercise 01).

### Common failure modes and the specific counter

Patterns that appear repeatedly in post-mortems of AI-augmented engagements. The matrix exists to catch them; the engagement team runs the checks explicitly.

- **The plausible citation.** A model output says "per the IBISWorld 2023 US Industrial Distribution report." The report may not exist, may exist but not contain the referenced datum, may contain the datum at a different year, or may be the right source with the wrong figure. Counter: the citation does not count as a citation until a human has opened it and matched the datum. If the model cannot produce a resolvable report ID or URL, the citation is dropped.
- **The off-by-year.** A model output puts a 2023 number on a 2024 slide, or paraphrases a 2024 version of a regulation using the 2023 wording. Counter: date-field discipline in the matrix — every number carries its year on the slide, and the primary-source trace confirms the year.
- **The transcribed quote.** A model summary of an interview puts quote marks around a paraphrase. Counter: direct-quote category policy — anything in quote marks has a timestamp or page. If the timestamp or page is not available, the quote marks come off and the claim is reframed as paraphrase.
- **The projection point-estimate.** A model output says "projected at \$4.4T by 2030" where the underlying forecast is "between \$2.6T and \$4.4T, central-scenario \$3.5T." Counter: future-projection category policy — the range, not the ceiling, enters the deck; the central-scenario and the sensitivity drivers are named.
- **The composite confabulation.** A model output combines a real paper, a real author, a wrong year, and a wrong page number. The citation looks right because every component is plausible. Counter: three independent elements verified — author, title, year — with the paper opened and the claim traced.
- **The silent extrapolation.** A model takes a public datum (US retail ad spend) and silently extrapolates to an adjacent datum (US retail-media ad spend) without saying it did. Counter: scope-field discipline in the matrix — every number carries its scope, and the primary-source trace confirms the scope matches.

### How the register relates to the three sibling-module practices

Three other modules in this track each operate one slice of this register's surface. They are not duplicates; they are the implementations for their respective phases.

- **`mod-103` (research and competitive intelligence)** runs the source-triangulation loop on research-phase claims. The two-tool triangulation it specifies is the operational primary-source check for the recent-numbers and private-data categories when the source is a research-house report.
- **`mod-104` (interviews and qualitative synthesis)** runs the raw-quote provenance discipline on interview output. The transcript-timestamp artifact it specifies is the operational primary-source check for the direct-quotes category.
- **`mod-105` (quantitative analysis and modelling)** runs the number-verification discipline on sized / modelled numbers. The reproducible-path artifact it specifies is the operational primary-source check for the recent-numbers category when the source is an internal analysis rather than a published datum.

The register in this chapter is the cross-phase layer. It names what every phase's output has to produce before it crosses into the deliverable, and it is why the sign-off chain in Chapter 5 is not twelve different ledgers — one per phase — but a single engagement ledger.

## Example: one slide, four claims, four category protocols

The slide is the second page of the market-sizing section in a strategy diagnostic. Four claims appear on the slide:

1. "The US industrial-MRO distribution market was \$88B in 2023 (IBISWorld)."
2. "The CEO of a top-5 distributor said in a 2024 analyst call, 'e-commerce penetration has plateaued at roughly 30%.'"
3. "FTC consent order 2024-04 requires MRO platforms to disclose supplier affiliations within 90 days of listing."
4. "McKinsey projects the sector will reach \$112B by 2028, central scenario."

Four category protocols run:

1. **Recent number.** Priya (analyst) opens IBISWorld, confirms the \$88B is the 2023 figure (not 2022-restated), cross-checks against US Census ASM for sanity. You (consultant) second-read. Ledger: linked IBISWorld report ID, linked Census datum, two-source delta note.
2. **Direct quote.** Priya pulls the analyst-call transcript from the firm's licensed Factset / Bloomberg feed, finds the quote at timestamp 24:12, confirms no ellipsis distortion. You second-read on the context (what did the CEO *also* say?). Ledger: transcript link, timestamp, context note.
3. **Regulatory text.** Priya opens the FTC consent-order PDF on the FTC's site, finds the 90-day disclosure clause, confirms the order number. You second-read. Partner signs off because the clause drives a client recommendation. Ledger: FTC document URL, order number, effective date, partner initials.
4. **Future projection.** Priya pulls the McKinsey report from the firm's licensed access, finds that McKinsey states a 2028 range of \$102B–\$122B with a central scenario of \$112B and names the two sensitivity drivers. You rewrite the slide to carry the range and the central scenario, not the central scenario alone. Ledger: McKinsey report URL, methodology summary, range as-authored.

The slide now has four verification traces. The slide now also carries the range on the projection — a small change that preserves the engagement's honesty when the client tests the number against their own forecast. The hostile-reviewer pass in Chapter 3 is now a one-pass check, not a crisis.

## Summary

- Verification depth is per category; uniform policy over- and under-verifies simultaneously.
- Seven categories, approximately ordered by confabulation risk: recent numbers, direct quotes, regulatory and legal text, private-data claims, future projections, case citations and public-record references, and general-knowledge paraphrase.
- Each category has a named primary source, a named reviewer, and named evidence of verification — summarised in the matrix.
- Two meta-rules: the second reader is a different human than the first; the partner signs off on anything in the top three categories before external exposure.
- "Primary source" has a category-specific definition — the publisher of record for the regulation, the recording for the quote, the report with the methodology appendix for the projection — and the register fails if the definitions are left vague.
- The six common failure modes — plausible citation, off-by-year, transcribed quote, projection point-estimate, composite confabulation, silent extrapolation — each have a specific counter in the matrix.
- The register composes with `mod-103`'s source-triangulation loop, `mod-104`'s raw-quote provenance, and `mod-105`'s number verification; it is the cross-phase layer those feed into.
