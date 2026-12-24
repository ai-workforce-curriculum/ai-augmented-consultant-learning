# Lab 01 — MECE Spot-the-Error Drill

**Duration:** 60 minutes (40 minutes drill, 20 minutes review).
**Prerequisites:** Chapter 1 of this module. Exercise 01 is *not* a prerequisite — if you have done it, you will move faster; if you have not, this lab is good calibration for it.

## Objective

Build the reflex Chapter 1 asks for: running the ME test and the CE test on an AI-drafted tree *before* the engagement commits weeks of analysis. Chapter 1 names two independent failure modes — overlapping branches (ME) and missing dimensions (CE) — and gives you the two explicit tests ("can any two leaf branches be merged into one sentence?"; "is there a plausible driver of the root that lives in none of the branches?"). This lab makes you run both tests, against a clock, on twelve short AI-drafted tree fragments, score your answers, and read the mistakes back against the chapter. The outcome is a short self-scorecard you keep next to your engagement wiki for use when any model hands you a tree in the first weeks of an engagement.

This lab is **not** Exercise 01. Exercise 01 produces a complete tree for a real engagement question with a full widen–prune–structure workpaper trail; this lab drills the pruning-and-structuring *reflex* on short fragments so the test becomes muscle memory.

## Setup

Materials you need open before you start the clock:

- Chapter 1 of this module (closed during the drill, open during review).
- The twelve fragments in Step 2 (do not read them before the clock starts).
- A blank scoring sheet (template in Step 1).
- A timer.

You will **not** use an AI co-pilot during this lab. The fragments below have already been drafted in the way an AI co-pilot would plausibly draft them; your job is to score them, not to generate new ones.

## Steps

### Step 1 — Prepare the scoring sheet (3 min)

Draw a table with the columns below, twelve rows:

```
| # | Verdict (clean / ME-fail / CE-fail / both) | Where the failure sits (one phrase) | Fix (one sentence) |
```

Add a header line for the date and your name.

### Step 2 — Run the drill (40 min, 3 min per fragment)

Start the timer at 40 minutes. Go through the twelve fragments in order. For each, decide:

- **Clean** — the tree passes both the ME test and the CE test as written.
- **ME-fail** — at least two branches overlap (can be merged into one sentence) *or* a child overlaps with a non-sibling's scope.
- **CE-fail** — there is a plausible driver of the root that lives in none of the branches.
- **Both** — the fragment fails both tests.

Write a short phrase naming *where* the failure sits (the specific branches that overlap, or the specific dimension that is missing) and a one-sentence fix. Do **not** re-read Chapter 1 mid-drill. If you are unsure, write "unsure" and move on.

**The twelve fragments.** Each fragment states a root question and 3–6 top-level branches, abbreviated. Assume the engagement is a six-to-twelve-week strategy diagnostic for the sector named in the fragment, with a mid-market-to-enterprise sponsor.

1. *Root: "Why are our DTC margins declining?" (apparel brand).* Branches: (a) customer acquisition cost; (b) product-mix shift; (c) returns rate; (d) digital-marketing spend; (e) wholesale channel pressure.
2. *Root: "Where should we invest in AI across the bank over the next 18 months?" (regional bank).* Branches: (a) retail; (b) commercial; (c) wealth; (d) risk and compliance.
3. *Root: "Should we enter the Southeast Asia market?" (US mid-market SaaS).* Branches: (a) market attractiveness; (b) competitive dynamics; (c) go-to-market fit.
4. *Root: "How do we cut 10% of SG&A in 18 months?" (industrial manufacturer).* Branches: (a) headcount in corporate functions; (b) procurement; (c) IT and software; (d) real-estate footprint; (e) travel and entertainment; (f) third-party consulting and legal spend.
5. *Root: "What is driving customer churn in our mid-market segment?" (B2B SaaS).* Branches: (a) product fit in the segment; (b) customer-success coverage; (c) pricing-and-packaging for the segment; (d) competitive displacement; (e) accounts churning after renewal negotiations.
6. *Root: "Why is the forecast-accuracy initiative under-delivering?" (specialty retailer).* Branches: (a) model quality; (b) data quality; (c) adoption at category-manager level; (d) governance.
7. *Root: "Should the client's new AI customer-service agent launch to all segments in Q2?" (telco).* Branches: (a) agent quality on representative conversations; (b) risk and compliance posture; (c) operational readiness (handoff to human, monitoring).
8. *Root: "How should we restructure the pricing team?" (healthcare payer).* Branches: (a) team size; (b) reporting line; (c) decision rights; (d) operating cadence; (e) tooling.
9. *Root: "Why is our e-commerce conversion rate below peer benchmarks?" (home-goods retailer).* Branches: (a) traffic quality; (b) site speed; (c) checkout UX; (d) product-page content; (e) merchandising decisions on the homepage.
10. *Root: "Should the PE portfolio company build or buy an AI forecasting capability?" (PE portfolio, specialty retailer).* Branches: (a) time-to-value; (b) total cost of ownership over three years; (c) differentiation vs commoditisation; (d) risk / lock-in.
11. *Root: "Where should the CAIO focus in the first 90 days?" (Fortune-500 bank).* Branches: (a) establishing the AI-use policy; (b) use-case portfolio prioritisation; (c) data-foundation gaps; (d) talent and operating model; (e) vendor and tooling landscape.
12. *Root: "Why did the last two product launches miss revenue targets?" (consumer electronics).* Branches: (a) product-market fit; (b) go-to-market execution; (c) launch marketing; (d) channel readiness.

Stop the timer at 40 minutes regardless of where you are. Any row you did not finish is counted as "unsure."

### Step 3 — Score against the key (15 min)

Open Chapter 1. Score each row against the key below. Give yourself:

- **2 points** if verdict + failure location + fix all match.
- **1 point** if verdict matches but the failure location or fix is partly off.
- **0 points** if verdict is wrong or "unsure."

**Scoring key** (each item names the Chapter 1 failure mode that applies, plus the location and a representative fix).

1. **ME-fail.** (a) customer-acquisition-cost and (d) digital-marketing-spend overlap heavily — digital marketing is the dominant lever on CAC. Fix: either merge into a single "demand-side cost of acquisition" branch or re-cut the axis as *cost side of demand* vs. *revenue side of demand*.
2. **CE-fail.** The branches are the client's business-line structure, which reproduces the org chart; cross-cutting enabling-layer drivers (data, platform, talent, governance) live in *none* of the branches. Fix: add a cross-cutting enabling-layer branch, or re-cut the axis so enablers are explicitly present.
3. **CE-fail.** Classical market-entry trees are missing *mode-of-entry* (direct / partner / M&A) and *regulatory / data-sovereignty posture* — both routinely load-bearing in SEA SaaS entry. Fix: add at least one of mode-of-entry and regulatory posture; validate against the client's specific landmines.
4. **Clean.** Standard SG&A cost tree with top line items accounted for, no obvious overlap across the five branches. (If you called ME-fail on travel vs. third-party, read the branches again — they are distinct.)
5. **ME-fail.** (e) "accounts churning after renewal negotiations" overlaps with (c) pricing-and-packaging — renewal-driven churn is almost always a pricing / packaging symptom, not an independent branch. Fix: fold (e) into (c), or re-cut (e) as a *timing of churn* dimension across all branches.
6. **Clean.** Model / data / adoption / governance is a MECE partition of a forecasting initiative's performance drivers. (The fragment is clean; if you called CE-fail, name what is missing — if you cannot, you were pattern-matching rather than testing.)
7. **CE-fail.** Missing *customer-segment-specific failure modes* — "launching to *all* segments" means the decision turns on where the agent would be worst, not where it is best on representative conversations. Fix: add a segment-level performance branch, or re-cut (a) to be segment-stratified.
8. **Clean.** Size / reporting / decision rights / cadence / tooling is a standard operating-model partition without obvious overlap. Note: *talent / capability* is sometimes a missing branch here, but "team size" and "tooling" together pick up most of its surface; if you called CE-fail and named talent-capability, award yourself partial credit and note the judgement call.
9. **ME-fail.** (d) product-page content and (e) merchandising decisions on the homepage are both *merchandising content decisions* on different surfaces; the ME line is thin. Fix: re-cut as *content surface* × *content quality*, or merge. Also mild CE-fail risk on *checkout trust signals / payment options* — flag as a parked check.
10. **CE-fail.** Build-vs-buy trees routinely miss the *fit with existing team's capability and operating model* — the "build" option has an organisational-capability branch that is load-bearing. Fix: add a capability-fit branch, or re-cut (c) to include organisational differentiation.
11. **Clean.** Standard first-90-days-for-a-CAIO partition. (Policy / portfolio / data / talent / vendor is MECE at the altitude a CAIO operates. If you called CE-fail on *risk / security*, that is a defensible partial credit — risk sometimes rides on policy, sometimes needs its own branch; name your reasoning.)
12. **ME-fail.** (c) launch marketing is a sub-branch of (b) go-to-market execution; they overlap. Fix: fold (c) into (b), or re-cut (b) explicitly as *channel / sales motion / pricing-at-launch* so the launch-marketing surface lives in one place.

Sum your score. Max is 24.

- **19–24:** MECE reflex is strong; use the drill as a quarterly refresher.
- **14–18:** reflex is largely internalised; mistakes cluster on CE-fail (the harder test — missing dimensions are invisible by construction). Re-read Chapter 1's "Structuring with the CE loop" and redo the fragments you scored 0 or 1 on.
- **≤13:** the two MECE tests have not yet become reflex. Re-read Chapter 1 end-to-end before Exercise 01, and pay specific attention to the *walk the tree bottom-up pretending every leaf returned a strong answer* move — it is the practical CE test.

### Step 4 — Capture the self-scorecard (5 min)

On a single page, write:

- Your score out of 24.
- The two fragments you got most wrong, with the Chapter 1 sentence (ME vs CE) that would have corrected you.
- One pattern across your wrong answers (e.g., "I over-call CE-fail on clean trees," "I miss ME-fail when one branch is phrased as a sub-category of another," "I miss enabling-layer CE-fails on org-chart-shaped trees"). One sentence.
- One concrete behaviour you will install the next time a co-pilot hands you a tree. Example: "Before I accept any AI-drafted tree, I will write the aggregated-leaves conclusion in one sentence and ask whether a hostile reviewer would say 'you did not address X' — Chapter 1's practical CE test."

## Expected output

A single-page scorecard:

```
MECE Spot-the-Error Drill — v0.1 YYYY-MM-DD
Score: XX / 24

Worst-missed fragments (two):
  #N — expected verdict: <clean / ME-fail / CE-fail / both>. Chapter 1 text that would have corrected me: <sentence>.
  #N — expected verdict: <clean / ME-fail / CE-fail / both>. Chapter 1 text that would have corrected me: <sentence>.

Pattern: <one sentence>.
Installed behaviour: <one sentence>.
```

## Checkpoint

You have passed the lab when all five of these are true:

- You ran the twelve fragments against a timer without re-reading Chapter 1 mid-drill.
- You scored yourself against the key and recorded a numeric score out of 24.
- You named two worst-missed fragments with the specific chapter text that would have corrected the miss.
- You named one pattern in your wrong answers and one behaviour you will install the next time a co-pilot hands you a tree.
- The scorecard fits on a single page and is legible to your engagement principal.

If you want to stretch: redo the drill in a month with a fresh page (do not look at your prior answers until you have scored the new run) and compare scores. The gap between the two — especially on fragments where your verdict shifted — is where your reflex has further to go.
