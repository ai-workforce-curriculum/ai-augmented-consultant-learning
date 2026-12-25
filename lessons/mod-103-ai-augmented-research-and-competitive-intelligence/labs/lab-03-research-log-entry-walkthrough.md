# Lab 03 — Research-Log Entry Walkthrough on a Pre-Supplied Claim

**Duration:** 75 minutes.
**Prerequisites:** Chapter 5 of this module. Chapter 2 is helpful (the verification loop) and Chapter 1 is helpful (the four-part commissioning act). None of the exercises are prerequisites — the exercises embed research-log work inside larger artifacts; this lab runs the full Chapter 5 log-entry schema end-to-end on one fixture claim.

## Objective

Walk a single candidate claim through the Chapter 5 **research-log entry** schema from prompt to sign-off, in enough detail that a partner spot-audit would read it in one minute and sign it off. The chapter names the one-minute audit question — *"how did this claim reach the deck?"* — and the one-entry answer shape: prompt → two independent tool runs (with model / version) → triangulation result → primary-source read with verbatim excerpt → disposition → deck sentence with primary-source footnote → sign-offs. This lab compresses that work into 75 minutes using a pre-supplied fixture (two raw AI-report excerpts, a primary-source passage, and a workshop-provided context). The outcome is one complete log entry plus a written reflection on which parts of the schema are the slowest and why.

This lab is **not** Exercise 02. Exercise 02 asks you to run the full five-step verification loop on a real high-stakes claim with real primary-source access; the log entry is a by-product. This lab inverts the emphasis: the verification work is already scripted for you (the "primary source" passage is provided), and your job is to produce the Chapter 5 **log entry** in its load-bearing form — the audit artifact that a partner, a client legal reviewer, and a hostile regulator each use to reconstruct provenance. Install the pattern here; use it on your next engagement when the real work starts.

## Setup

Materials you need open before you start:

- Chapter 5 of this module (closed during the walk-through, open during Step 6 review).
- Chapter 2 of this module (closed during the walk-through, open during Step 4).
- A workspace file for the log entry (Step 2).
- A timer (optional; the duration is a guideline, not a drill constraint).

You will **not** use an AI co-pilot during this lab. The two raw AI-report excerpts and the primary-source passage below are fixture; you are producing the log entry from them.

### The fixture

**Engagement.** A six-week AI-investment diagnostic for a mid-market US grocery retailer's CDO (continuing the retailer example from Chapters 1–5). It is Thursday of week four; the pre-read for the week-six steering is being drafted. The partner will spot-audit five log entries at pre-read.

**Governing thought (current).** *"The client should fund a pilot in AI-assisted demand-forecasting in the two highest-volume grocery categories; expansion is gated on a month-six markdown-rate and master-data-completeness milestone."*

**The claim being established.** *"Peer retailers deploying AI demand-forecasting report markdown reductions in the range of X–Y percentage points over Z months."* The X, Y, and Z are what the research is meant to settle; the deck sentence will scope the claim to the specific peer evidence found.

**Issue-tree branch.** Demand forecasting → peer deployment evidence.

**Claim risk category (from the engagement's Chapter 3 register, drafted in Exercise 03).** *Peer-retailer disclosed figures* — full loop, min tier 1 (regulator / earnings transcript), note on verbatim scope-match in the deck sentence.

**Perplexity Deep Research raw output (abbreviated to the load-bearing passage).**

> *"Retailer A has publicly reported strong results from AI-assisted demand forecasting. On the Q3 2024 earnings call, the company disclosed a 3.2 percentage-point reduction in markdown rate attributable to AI forecasting over the prior twelve months, an industry-leading result for the mid-market grocery segment. Source: Retailer A Investor Relations, Q3 2024 earnings materials: `https://retailer-a.example.com/ir/q3-2024`."*
>
> Run metadata: Perplexity Deep Research, 2026-12-22 09:14 UTC, Pro subscription, model surfaced as "sonar-deep-research-latest".

**Gemini Deep Research raw output (abbreviated to the load-bearing passage).**

> *"Retailer A's Q3 FY2024 earnings call noted a markdown reduction of 'over 300 basis points' attributed to AI forecasting, reflecting the company's ongoing investment in operational analytics. Source: Reuters summary of the earnings call: `https://reuters.example.com/retailer-a-q3-fy2024-earnings-summary`."*
>
> Run metadata: Gemini Deep Research, 2026-12-22 09:41 UTC, Advanced subscription on Workspace, research-plan version date 2026-12-22, model version surfaced as "2.5-pro".

**What you find when you resolve the two citations.**

- Perplexity's URL: opens Retailer A's IR landing page, a static index of recent earnings releases. The index does not contain the claimed passage; the phrase "markdown" does not appear on the index page. The index does link to the Q3 2024 earnings-release PDF.
- Gemini's URL: opens the Reuters summary. The article exists; it contains the paraphrase "over 300 basis points attributable to AI forecasting," scoped — by Reuters, in the article's second paragraph — to Retailer A's *North American grocery category*, not retailer-wide.

**The primary-source passage (Retailer A, Q3 2024 earnings call transcript).** From the company's own transcript PDF, CFO prepared remarks, p. 4 of 11, time-stamped 06:18 into the call recording (recording URL: `https://retailer-a.example.com/ir/q3-2024/transcript.pdf`):

> *"Our AI-assisted forecasting pilot in the North American grocery category contributed roughly 200 to 300 basis points of reduction in excess markdowns over the prior year, within that category. The pilot does not yet extend to the general-merchandise categories, and we have not seen comparable improvements in categories where the pilot has not yet been deployed."* — CFO prepared remarks, 2024-11-07, p. 4.

**Sign-off chain for this engagement (from the research charter).** Consultant → EM mid-phase review → Partner at pre-read with five-entry spot-audit. Today, the consultant (you) is the originating sign-off; the EM will counter-sign after the mid-phase review on Friday.

## Steps

### Step 1 — Read the fixture carefully (10 min)

Read everything in Setup twice. In particular:

- Note the exact wording differences between Perplexity ("3.2 percentage-point reduction in markdown rate," retailer-wide), Gemini ("over 300 basis points," Reuters scope-adjusted to North American grocery), and the primary ("roughly 200 to 300 basis points of reduction in excess markdowns within that category").
- Note which AI report's URL does *not* contain the claimed passage (Perplexity's — the IR index does not carry the claim text).
- Note that the primary-source passage adds a qualifier the AI reports dropped ("we have not seen comparable improvements in categories where the pilot has not yet been deployed") — this will affect whether the deck sentence can generalise.
- Note the run-metadata granularity each tool surfaced — this goes into the log and matters for a partner audit in six months.

### Step 2 — Open the log entry workspace (3 min)

Create a single file `claims/2026-12-22-retailer-a-markdown-forecasting.md` (or equivalent in your workpaper storage). Lay it out with the Chapter 5 schema sections, each as an empty heading:

```
Entry ID: 2026-12-22-003
Claim being established: <to fill>
Tied to issue-tree branch: <to fill>
Risk category: <to fill>

Tool run 1:
Tool run 2 (independent):
Triangulation result:
Verification:
Disposition:
Sign-off:
```

### Step 3 — Fill the header (5 min)

From the fixture, populate the four header fields (Entry ID, Claim being established, Tied to issue-tree branch, Risk category). Follow the Chapter 5 schema shape literally — the Entry ID is a date-sortable identifier; the claim is written *as it would appear in the deliverable* with figures blanked by placeholder (X, Y, Z) if that is what the research will settle; the tied branch is from the issue tree; the risk category is from the register row with the depth specified.

Resist the temptation to pre-write a specific figure in the "Claim being established" line (that collapses the audit purpose — the header is the *question*, not the resolved answer).

### Step 4 — Fill Tool Run 1 and Tool Run 2 (10 min)

For each AI run, populate the Chapter 5 sub-schema. The chapter is explicit: *"When a tool surfaces the model name and version … capture it in the run log. Where the tool does not surface a version, record the tool name, the subscription tier, and the date of the run."* The log must enable a six-months-later question ("did we use the current-generation model for this?") to be answered in ten seconds.

Required sub-fields per tool run (from the Chapter 5 schema):

- **Tool** — name as surfaced (Perplexity Deep Research / Gemini Deep Research / Claude Research / NotebookLM / bespoke RAG with index version).
- **Model / version (if surfaced)** — the version string from the fixture.
- **Date-time** — UTC timestamp from the run metadata.
- **Subscription tier** — Pro / Advanced / Enterprise / internal, from the run metadata.
- **Prompt file** — path to the versioned prompt artifact that was used (invent a plausible relative path — `prompts/retailer-a-markdown-shape-A.md` — and note that on a real engagement this path resolves).
- **Raw output file** — path to the verbatim raw output (invent a plausible relative path — `runs/perplexity-2026-12-22-001.md` — and note that on a real engagement the raw file is the complete model response, saved verbatim with no edits).
- **Key AI-asserted claim** — one line summarising what the run said and what it cited. Do **not** paste the whole report body into the log entry — the raw output file carries it; the log entry carries the pointer plus the key assertion.

**Honesty check.** If your Tool Run 1 entry does not make it obvious that Perplexity cited a URL that does not contain the claim, the entry is under-written. The log is for audit, not for making the triangulation look cleaner than it was.

### Step 5 — Fill the Triangulation result (7 min)

Write one short paragraph (2–4 sentences) naming what the two runs *agreed* on, *disagreed* on, and what flag this surfaces for verification. From the fixture:

- Agreement: both reports confirm Retailer A disclosed a markdown-reduction figure attributable to AI forecasting in Q3 2024 reporting.
- Disagreement on *scope*: Perplexity framed the figure as retailer-wide; Gemini (via Reuters) scoped it to North American grocery. This is the Chapter 2 scope-mismatch pattern.
- Disagreement on *figure*: Perplexity's 3.2 pp is outside the "over 300 bps" paraphrase and outside what the primary says (200–300 bps).
- Citation resolution flag: Perplexity's cited URL does not contain the claim text; this is `resolves-but-wrong-page` per the Chapter 2 sub-cases. Gemini's Reuters citation resolves live and carries the paraphrase; Reuters' own scoping is tighter than Perplexity's.

The triangulation result is explicitly *not* an answer yet — it is a disposition pointer to the primary-source verification step. State that explicitly in the entry.

### Step 6 — Fill the Verification section (15 min)

This is the heart of the entry. Populate the Chapter 5 Verification sub-schema with:

- **Primary source** — document identifier at the specificity that would let a hostile reviewer open it: *Retailer A, Q3 2024 earnings call transcript, CFO prepared remarks, 2024-11-07, p. 4, {stable URL from the fixture}*.
- **Verbatim excerpt** — paste the primary passage verbatim, in a block quote. Include the qualifying sentence that follows ("we have not seen comparable improvements in categories where the pilot has not yet been deployed"); dropping that sentence re-introduces the exact scope-collapse the two AI reports made.
- **Discrepancies with AI reports** — itemise, point-by-point:
  - Both AI reports overstated scope (retailer-wide vs. North American grocery category only) — mark this delta as *wrong, scope-generalisation*.
  - Perplexity's figure (3.2 pp) is outside the primary's stated range (200–300 bps) and outside Gemini's paraphrase — mark as *wrong, figure-fabrication-adjacent*.
  - Perplexity's cited URL does not contain the claim — mark as *misattributed*, per the Chapter 2 sub-case.
  - Gemini's figure ("over 300 bps") is at the top end of the primary's range and arguably over-claims (the primary says "roughly 200 to 300 basis points", with no "over" framing) — mark as *partial, upper-bound-drift*.
  - Both reports dropped the "pilot does not yet extend to general-merchandise categories" qualifier — mark as *wrong-by-omission*; the deck sentence must not generalise beyond the pilot's scope.

Each item in this itemisation must be a *specific delta*, not a general "the AI reports overstated" summary. The itemisation is what the partner spot-audit opens and reads first.

### Step 7 — Fill the Disposition (10 min)

Write the Disposition sub-schema:

- **AI paraphrases discarded** — a one-line statement that both AI paraphrases are retained in the research log as provenance but neither enters the deliverable.
- **Claim as it will appear in the deck** — write the deck sentence from the *primary source*, not from either AI paraphrase. A defensible version: *"In North American grocery, Retailer A reported markdown reductions of roughly 200–300 basis points attributable to an AI-assisted forecasting pilot in FY2024; the pilot has not yet extended to general-merchandise categories, where Retailer A reports it has not seen comparable improvements."*
- **Exhibit footnote** — write the footnote at Chapter 2 specificity: *Retailer A, Q3 2024 earnings call transcript, CFO prepared remarks, 2024-11-07, p. 4 (recording at 06:18), {stable URL}.* The AI tools do **not** appear in the footnote.
- **Honest-uncertainty treatment** — note that the deck preserves the primary's range (200–300 bps, not a point estimate) and does not generalise beyond the pilot's scope. This is the Chapter 2 "honest uncertainty" discipline applied at the exhibit layer.
- **Downstream implications** — if the deck is tempted to generalise the figure to retailer-wide or industry-wide lift, name that explicitly and route the question to a different research artifact (a peer-reviewed research row from the register; a client-corpus model from `mod-105`; or a known-unknown annotation in the landscape).

### Step 8 — Fill the Sign-off block (3 min)

Write the sign-off lines as in the Chapter 5 schema:

- **Consultant verified:** your initials, 2026-12-22.
- **Manager / EM reviewed:** to be filled on Friday (leave the line present; EM-pending is itself a status).
- **Partner spot-audit (if sampled):** to be filled at pre-read.

The incomplete lines are not a defect — they are the shape of the sign-off chain mid-phase. A log entry with *no* EM-pending line is an entry whose provenance stops at the consultant and will not survive a partner audit.

### Step 9 — Review against Chapter 5 (10 min)

Open Chapter 5. Walk the four checkpoints below against your log entry:

1. **One-minute audit.** Would a partner opening *only this log entry* be able to answer *"how did this claim reach the deck?"* in one minute, without needing to ask you follow-up questions? If a sub-field is missing or vague (prompt file not named, run metadata skipped, verbatim excerpt paraphrased rather than quoted, deck sentence pasted from the AI report), note what is missing and fix it.
2. **Prompt-and-output provenance.** The entry points to a versioned prompt file and verbatim raw-output files. If you only wrote inline paraphrases without a file-path pointer, the entry fails the Chapter 5 "prompts as versioned artifacts, outputs as frozen artifacts" rule. Add the pointers.
3. **Discrepancy specificity.** The Chapter 2 "two-report, one-source" and the Chapter 2 scope-mismatch patterns are both present in this fixture. Are both named in your Discrepancies itemisation? A log entry that says only "AI reports overstated" fails the Chapter 2 discipline; itemise the specific deltas.
4. **Honest-uncertainty carry-through.** Does the deck sentence preserve the 200–300 bps range (not collapse to a midpoint) and the pilot's scope (not generalise)? If your sentence says "250 bps" or "retailer-wide," rewrite before the entry is considered complete.

### Step 10 — Red-flag pre-check (2 min)

Chapter 5 names four mid-phase red flags that a well-kept log surfaces. For this entry, walk a mini-version:

- **Fabricated-URL flag.** Perplexity's citation is `resolves-but-wrong-page`. Note on the entry: *"Perplexity cited an IR landing page that does not contain the claim; patterns of this on peer-retailer disclosed-figure rows should be tracked across the engagement — if two more occur on this category, tighten the register row and change Perplexity's triangulation partner for this category."*
- **Triangulation-agreement-rate flag.** This claim's two tools agreed on the direction and the quarter but disagreed on scope and figure. Note on the entry: *"scope / figure disagreement on peer-retailer disclosed figures is category-normal; keep watching."*
- **Issue-tree-branch coverage flag.** The entry ties to the "demand forecasting → peer deployment evidence" branch. If this is the first and only entry on that branch, the deck is going to argue the pilot's case on one peer's evidence. Note on the entry: *"second and third peer disclosures still needed before the governing thought rests on this branch."*
- **Verification-time flag.** Note how long the end-to-end entry took you (the full 75 minutes, less read time). Compare to the Chapter 3 register's budget for this category. If the entry took much longer than budgeted, the register's depth may be too high or the category is harder than scoped; name the diagnostic.

## Expected output

A single-file log entry that follows the Chapter 5 schema verbatim. Skeleton (filled from the fixture):

```
Entry ID: 2026-12-22-003
Claim being established: "Peer retailers deploying AI demand-forecasting
  report markdown reductions in the range of X-Y percentage points over
  Z months."
Tied to issue-tree branch: Demand forecasting > peer deployment evidence
Risk category: Peer-retailer disclosed figure (full loop; min tier 1)

Tool run 1:
  Tool: Perplexity Deep Research
  Model / version: sonar-deep-research-latest
  Date-time: 2026-12-22 09:14 UTC
  Subscription tier: Pro
  Prompt file: prompts/retailer-a-markdown-shape-A.md
  Raw output file: runs/perplexity-2026-12-22-001.md
  Key AI-asserted claim: "3.2 pp markdown reduction over 12 months,
    attributable to AI forecasting; cited to Retailer A IR index URL
    which, on resolution, does not contain the claim passage."

Tool run 2 (independent):
  Tool: Gemini Deep Research
  Model / version: 2.5-pro
  Date-time: 2026-12-22 09:41 UTC
  Subscription tier: Advanced on Workspace
  Prompt file: prompts/retailer-a-markdown-shape-A.md (same prompt)
  Raw output file: runs/gemini-2026-12-22-001.md
  Key AI-asserted claim: "Over 300 bps attributed to AI forecasting;
    cited to Reuters summary, which itself scopes the figure to
    North American grocery."

Triangulation result:
  Both reports confirm a disclosed Retailer A markdown reduction tied
  to AI forecasting in Q3 2024 reporting. Scope disagreement
  (retailer-wide vs. North American grocery) and figure disagreement
  (3.2 pp vs. "over 300 bps"). Perplexity citation resolves to the
  wrong page (IR index, not the transcript). Reuters paraphrase scope
  (North American grocery) is tighter than the Perplexity framing.
  Status: triangulated, not verified; flag for primary-source
  verification per Chapter 2 scope-mismatch and misattributed-URL
  sub-cases.

Verification:
  Primary source: Retailer A, Q3 2024 earnings call transcript,
    CFO prepared remarks, 2024-11-07, p. 4 (recording at 06:18),
    https://retailer-a.example.com/ir/q3-2024/transcript.pdf.
  Verbatim excerpt:
    "Our AI-assisted forecasting pilot in the North American grocery
    category contributed roughly 200 to 300 basis points of reduction
    in excess markdowns over the prior year, within that category.
    The pilot does not yet extend to the general-merchandise
    categories, and we have not seen comparable improvements in
    categories where the pilot has not yet been deployed."
    — CFO prepared remarks, 2024-11-07, p. 4.
  Discrepancies with AI reports:
    - Both overstated scope (retailer-wide vs. North American grocery
      category only) — wrong, scope-generalisation.
    - Perplexity's 3.2 pp is outside the primary's stated range
      (200-300 bps) — wrong, figure-fabrication-adjacent.
    - Perplexity's URL is `resolves-but-wrong-page` — misattributed.
    - Gemini's "over 300 bps" is upper-bound-drift from the primary's
      "roughly 200 to 300 bps" — partial.
    - Both dropped the pilot-only, no-general-merchandise qualifier —
      wrong-by-omission.

Disposition:
  AI paraphrases discarded; retained in `runs/` for provenance.
  Claim as it will appear in the deck:
    "In North American grocery, Retailer A reported markdown reductions
    of roughly 200-300 basis points attributable to an AI-assisted
    forecasting pilot in FY2024; the pilot has not yet extended to
    general-merchandise categories, where Retailer A reports it has
    not seen comparable improvements."
  Exhibit footnote:
    Retailer A, Q3 2024 earnings call transcript, CFO prepared remarks,
    2024-11-07, p. 4 (recording at 06:18),
    https://retailer-a.example.com/ir/q3-2024/transcript.pdf.
  Honest uncertainty:
    Range (200-300 bps) preserved; scope (NA grocery, pilot) preserved.
    Not generalised retailer-wide or industry-wide without further
    peer-disclosure evidence.
  Downstream implications:
    Deck should not claim retailer-wide or industry-wide lift from
    this fact alone; a second peer disclosure (or peer-reviewed row
    from the register) is required before the demand-forecasting
    branch rests on this evidence. Retailer-level model impact for
    the client's own P&L is routed to mod-105.

Sign-off:
  Consultant verified: <initials>, 2026-12-22.
  Manager / EM reviewed: pending Friday 2026-12-26 mid-phase review.
  Partner spot-audit: eligible for pre-read sample 2027-01-05.

Red flags surfaced:
  - Perplexity citation on peer-retailer disclosed-figure row was
    `resolves-but-wrong-page`; watch for a cluster across the engagement.
  - Triangulation scope / figure disagreement is category-normal;
    continue monitoring.
  - This branch currently rests on one peer disclosure; commission
    two more before the governing thought is deck-ready.
  - End-to-end entry time: <N> minutes; compared to register budget
    for this category: <within / over> budget.
```

## Checkpoint

You have passed the lab when all of the following are true:

- The log entry follows the Chapter 5 schema literally, with every sub-field populated or explicitly marked "pending" with a reason.
- Both AI tool runs are captured with tool name, model / version where surfaced, date-time, subscription tier, and file pointers to the prompt and raw-output files.
- The Discrepancies itemisation names each specific delta between the AI reports and the primary source — scope, figure, citation resolution, missing qualifier — not a general "overstated" summary.
- The deck sentence is written from the primary-source verbatim excerpt, not from the AI paraphrase; the range and the pilot's scope are preserved.
- The exhibit footnote names the primary source at the specificity Chapter 2 requires; the AI tools do not appear in it.
- The sign-off block carries the consultant line and leaves the EM / partner lines explicitly pending rather than blank.
- The red-flag pre-check names at least two patterns the entry surfaces (fabricated URL / triangulation disagreement / branch-coverage / verification time) with a specific next action.

If you want to stretch:

- **Install the schema as a template file** in your engagement workpaper — `claims/_template.md` with the Chapter 5 sub-fields as empty headings. Copying the template is then a 30-second move at the start of each new claim, and the discipline becomes a reflex rather than a deliberate act.
- **Walk a second entry on a different category.** Pick one of the Chapter 3 lower-risk rows — standard-clause paraphrase, historical event, or stable canonical reference — and write a log entry at the lighter verification depth the register prescribes. The diff between this full-loop entry and a `spot-check` entry is the operational meaning of "per-category depth." Both are legitimate log entries; they differ by exactly the verification work the register sanctions.
- **Run a mock partner spot-audit on your own entry.** Close the entry for an hour, come back, and read it cold as if you were the partner opening it on Tuesday afternoon with three minutes to decide whether to sign off the deliverable. What do you find missing, vague, or paraphrased? Rewrite before the real audit.
- **Pair with Exercise 02 and Exercise 03.** When you run the full verification loop on a real claim (Exercise 02) and build the one-page register (Exercise 03), the log entry schema from this lab is what carries both forward into the Chapter 5 workpaper. The three artifacts — register, claim entry, charter — travel together to the engagement archive and to the `mod-109` sign-off chain.
