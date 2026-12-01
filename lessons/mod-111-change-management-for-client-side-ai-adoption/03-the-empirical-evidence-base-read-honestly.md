# Chapter 3 — The Empirical Evidence Base, Read Honestly

> *The literature does not say "AI makes knowledge workers 30% more productive." It says something more specific and more useful. The consultant's job is to carry the specific version into the client's room.*

## Motivation

A change-management engagement for AI adoption is built on productivity claims. The client is being asked to re-shape roles, invest in upskilling, and re-wire the measurement cadence against an expectation of what AI-augmented work will do. If that expectation is anchored in trade-press headlines or vendor marketing, the program will miss. If it is anchored in the published empirical literature read honestly, the program has a chance.

This chapter is the compact bibliography of the AI-at-work empirical literature as of early 2026 and the honesty discipline that reads it correctly. The pattern is the same as `mod-109` Chapter 7: name the paper, name what it actually measured, name the limits, and route to the specific claim the paper supports. Chapters 4–9 all cite back to this chapter.

## Core concepts

### The four load-bearing papers

Four papers do most of the structural work for AI-at-work productivity claims as of early 2026.

**(1) Dell'Acqua, McFowland, Mollick, Lifshitz-Assaf, Kellogg, Rajendran, Krayer, Candelon, Lakhani, "Navigating the Jagged Technological Frontier" (HBS Working Paper 24-013, 2023).** The field experiment the consulting world refers to as "the BCG Mollick study." 758 BCG consultants were given a battery of tasks; a treatment group used GPT-4, a control group did not. Two headline findings:

- On tasks *inside* the AI's then-current capability frontier, treatment consultants completed 12.2% more tasks, 25.1% faster, with quality 40% higher.
- On tasks *outside* the capability frontier (specifically a task designed to look answerable but be unreliably answerable by GPT-4), treatment consultants were 19 percentage points *less* likely to produce correct answers than the control group.

The paper's framing — the "jagged technological frontier" — is the single most important vocabulary piece for the consultant's change-management work. The claim the paper actually supports is **task-specific**: AI help on tasks the model handles well is large and positive; AI help on tasks the model handles badly is large and negative. The claim the paper *does not* support is a uniform workforce productivity claim.

**(2) Brynjolfsson, Li, Raymond, "Generative AI at Work" (NBER Working Paper 31161, 2023; revised multiple times through 2024).** Observational study of ~5,000 customer-support agents at a Fortune 500 software firm after deployment of a GPT-based assistant. Headline findings:

- Average productivity (issues resolved per hour) increased ~14%.
- Gains concentrated in less-experienced and lower-skill workers, who gained ~34%; the most-experienced workers saw little change.
- Customer sentiment improved; agent attrition declined.

The claim the paper supports is **worker-tier-differentiated**: productivity gains from current generative-AI assistants in support-type work are largest for newer and lower-tenure workers, smaller or zero for the most-experienced workers. The claim the paper *does not* support is that the pattern generalises to all knowledge work, or that the same tier-differentiated pattern holds for consulting-type work (where the Dell'Acqua *et al.* findings are more relevant).

**(3) Noy, Zhang, "Experimental evidence on the productivity effects of generative artificial intelligence" (*Science*, 2023).** Experimental study with ~450 college-educated professionals assigned mid-level writing tasks. Headline findings:

- Treatment group (with ChatGPT access) completed tasks ~37% faster and produced output rated higher-quality than the control group.
- Inequality between high- and low-ability writers decreased: low-ability writers improved more.
- Workers reported increased job satisfaction and self-efficacy.

The claim the paper supports is **writing-task-specific**: on short, mid-level writing tasks, generative-AI assistance produces faster output and reduces output inequality across worker-ability levels in the sample. The claim the paper *does not* support is a general cycle-time reduction across all writing-work (long-form, specialised-domain, high-accuracy-regulated writing may behave differently).

**(4) Peng, Kalliamvakou, Cihon, Demirer, "The Impact of AI on Developer Productivity: Evidence from GitHub Copilot" (arXiv, 2023), and the subsequent GitHub / Microsoft work including Ziegler *et al.*, "Measuring GitHub Copilot's Impact on Productivity" (*Communications of the ACM*, 2024).** Experimental and observational evidence on software-developer productivity with GitHub Copilot. Headline findings include a ~55% speedup on a task-specific benchmark (Peng *et al.*) and sustained acceptance rates in production usage (Ziegler *et al.*).

The claim these papers support is **developer-task-specific**: on well-scoped coding tasks of the type the benchmark measures, developers with Copilot complete the task significantly faster than developers without. Generalising this to "AI makes software development 55% faster" is a category error; the benchmark task and the diversity of real-world software work are not the same thing.

### What the empirical literature does and does not support, as of early 2026

Compressed into statements the consultant can take into the client's room:

- **Supported.** On tasks inside the current capability frontier, well-trained users of current frontier models complete work faster and at equal or higher quality. The size of the gain is task-specific and ranges widely across the four papers above.
- **Supported.** On many task types, the less-experienced or lower-ability worker's gains are larger than the most-experienced worker's. This supports Chapter 6's upskilling design (the upskilling plan is more valuable at the junior end than the senior end).
- **Supported.** On tasks outside the current capability frontier, AI help may actively hurt the output quality — the Dell'Acqua *et al.* 19-percentage-point result is the sharpest demonstration.
- **Not supported.** A uniform percentage productivity claim for "knowledge work" as a whole. The literature is composed of task-specific experiments and worker-tier-specific observations; the generalisation to all knowledge work goes beyond what any single paper measured.
- **Not supported.** A specific headcount-reduction claim at any horizon. The studies measure productivity per worker at a task; they do not predict how firms will re-allocate the saved labour, whether firms will respond by expanding scope or reducing headcount, or how long the measured gains persist.
- **Not supported by these four papers (but informed by other work).** Long-horizon claims about adoption trajectory, generational workforce substitution, or macroeconomic impact. The McKinsey *Economic Potential of Generative AI* report and the Goldman Sachs economic-impact reports are macro projections based on modelled assumptions, not direct measurement.

### The Mollick-adjacent HBS working-paper stream

Ethan Mollick (one of the Dell'Acqua *et al.* co-authors) has continued publishing on the AI-at-work surface. The relevant stream for the consultant includes subsequent HBS working papers on specific AI-at-work questions, Mollick's *Co-Intelligence* (2024), and his *One Useful Thing* Substack — all of which extend, qualify, or rebut the jagged-frontier framing. The consultant who leans heavily on Dell'Acqua *et al.* should also know the subsequent work; the shape of the frontier has been moving as model capability advances, and some of the "outside the frontier" tasks in the 2023 experiment are now plausibly inside the 2026 frontier. Chapter 7's reading of the frontier-lab deployment frameworks composes with this: as capability advances, the set of tasks inside and outside the frontier moves.

### The state-of-AI surveys read as a pair with the field experiments

The consulting-firm surveys (McKinsey *State of AI*, BCG *AI at Work* series, Deloitte *State of Generative AI in the Enterprise* quarterly, Bain AI research, Accenture technology-vision series) answer a different question than the field experiments. The experiments ask *what is AI assistance actually doing to productivity at a task*. The surveys ask *what are firms doing about AI adoption, how fast, with what posture, and what barriers are they hitting*. Both are useful; neither substitutes for the other.

- **Experiments tell you what's real at the worker level.** Use them to anchor the role-redesign canvas (Chapter 5) and the measurement cadence (Chapter 6).
- **Surveys tell you what's happening at the market level.** Use them to calibrate the Chapter 2 urgency step and to identify common barriers (Step 5) peer firms are hitting.
- **The failure mode is substituting one for the other.** A role-redesign canvas calibrated on survey numbers will over-claim; a market-urgency framing calibrated on field-experiment numbers will under-claim (the experiments speak at the worker level, not the market level).

### Reading the surveys with methodological discipline

The consultant who cites a state-of-AI survey should be able to answer four questions about it in the room:

- **Publication date and sample.** How old is the data? What is the sample composition (firm size, industry, geography, role)? A 2023 survey of 1,300 executives across 15 industries is a different signal than a 2025 survey of 3,500 executives weighted heavily to financial services.
- **Self-report vs. measured.** Do the numbers reflect what executives say is happening, or what is measurably happening? Self-reported adoption is a leading indicator; it over-counts.
- **Vendor interpretation vs. methodological appendix.** The press-release summary and the methodological detail do not always align. The consultant should have read enough of the methodology section to spot the gap.
- **Direction vs. magnitude.** Use the surveys for directional claims ("more mid-market firms are piloting than deploying at scale"), not magnitude claims ("41% of firms are deploying at scale").

### Honesty-discipline templates for citing the evidence in client deliverables

Three templates the consultant can lift into deliverables. Each pairs a claim with an honest qualifier.

**Template 1 — the task-specific productivity claim.**

> *The Dell'Acqua et al. field experiment (BCG consultants, 2023) found that for tasks inside the model's capability frontier, treated consultants completed 12.2% more tasks 25.1% faster. The applicability of this result to the client's finance-analyst role is partial: the task set in the experiment is consulting-adjacent, not finance-close-cycle work. We cite the result as directional evidence that productivity gains are available inside the frontier for this role, and estimate the specific finance-close-cycle gain in Section 4 of this report.*

**Template 2 — the worker-tier claim.**

> *The Brynjolfsson, Li, Raymond study of customer-support agents (NBER WP 31161, 2023) found gains concentrated in less-experienced workers (~34%) with little gain for the most experienced. We take this as evidence that the upskilling plan's return is highest in the first-year and second-year analyst cohort, and build the training commitment accordingly.*

**Template 3 — the anti-overclaim qualifier.**

> *Published productivity studies measure per-worker, per-task effects. They do not predict firm-level headcount outcomes or the persistence of productivity gains over multi-year horizons. We therefore do not recommend committing to a specific headcount delta at this stage; the role-redesign canvas is drawn at the role level and headcount decisions are deferred to the client's HR process (per Chapter 1 of this report).*

### What to say when asked for the headline number

A client executive will ask the headline-number question. The consultant's answer is a two-part statement.

- **The literature-anchored half.** "The published field experiments report productivity gains in the 14%–55% range depending on the task, the worker, and the specific AI tool, with the gains concentrated in specific task types and specific worker tiers."
- **The engagement-specific half.** "For your Commercial Finance function, the applicable range is narrower. Based on our task decomposition (Section X), we estimate gains of Y to Z on specific tasks that make up A% of the current analyst workweek. The implied function-level impact is in Section Y."

The two-part answer locates the literature honestly and names where the engagement's work has specialised it. It is longer than the one-line answer the executive wanted; it is shorter than the position the consultant will be in without it.

## Example: honest citation in the running engagement's posture memo

The posture memo for the Commercial Finance engagement (Chapter 2) cites the empirical base in a single paragraph:

> *The empirical anchor for this posture is three published studies. Dell'Acqua et al. (HBS WP 24-013, 2023) on consulting work establishes that AI-assistance gains inside the model's capability frontier are large (12–25% faster, equal or higher quality) and that gains are negative on tasks outside the frontier (−19 pp on a task designed to look answerable but be unreliable). Brynjolfsson, Li, Raymond (NBER WP 31161, 2023) establishes that productivity gains are tier-differentiated: larger for less-experienced workers, smaller or zero for the most-experienced. Noy and Zhang (Science, 2023) establishes similar tier-differentiated gains on mid-level writing tasks. We do not cite single productivity percentages for the Commercial Finance function; the task composition is specific and is decomposed in Section 4. We do not claim a specific headcount outcome; headcount decisions are the client's and are deferred to the Chapter 6 risk-appetite statement.*

That paragraph gives the sponsor, the CAIO, the CHRO, and Chief Legal the four things they need: what the evidence says, what it does not say, how it applies to their function, and what the consultant is not promising. The rest of the memo rests on it.

## Summary

- Four papers do most of the structural work for AI-at-work productivity claims as of early 2026: Dell'Acqua *et al.* (jagged frontier, consulting), Brynjolfsson *et al.* (customer support), Noy & Zhang (writing tasks), and the Copilot stream (developer productivity).
- Each paper measures *specific tasks* and *specific worker tiers*. Uniform percentage productivity claims for "knowledge work" are not supported by the literature.
- The literature does not support specific headcount predictions; it measures per-worker productivity at the task level. Headcount outcomes are a firm decision, not a productivity-literature output.
- State-of-AI surveys (McKinsey, BCG, Bain, Deloitte, Accenture) are useful at the market level (urgency, barrier identification, peer-group calibration); they do not substitute for field-experiment evidence at the worker level.
- The consultant's honesty discipline from `mod-109` applies: name the paper, name what it measured, name the limits, pair the claim with a qualifier.
- The headline-number question gets a two-part answer: the literature-anchored half and the engagement-specific half.
- Chapters 4–9 all cite back to this chapter's evidence base; the chapter is the shared vocabulary.
