# Chapter 2 — Exhibits That Pass the Tufte / Knaflic Bar

> *AI is a competent first-draft chart drafter and a bad final reviewer. Get a candidate chart out in two minutes; spend the next twenty making it honest.*

## Motivation

The exhibits a client remembers from a steering committee are the ones whose headline — the chart title or the annotation — is a *claim they can repeat back to their own board the next day*. The exhibits a client distrusts, or ignores, are the ones where the chart is doing visual work the data does not support: a truncated y-axis that turns a 4% delta into a visual chasm, a chart-junk 3D pie that hides the proportion the client needs to see, a scatter where the regression line has been drawn by eye.

Modern AI assistants — ChatGPT with Advanced Data Analysis, Claude with code execution, Gemini with Code Interpreter, Copilot in Excel, Gemini in Sheets — will draft any chart you ask for in seconds. That capability is a genuine productivity gain *and* a genuine risk. The default chart the model produces is not calibrated against Tufte or Knaflic; it is calibrated against "charts people on the internet tend to make." That calibration lands between mediocre and actively misleading more often than consultants admit.

This chapter treats the AI as the first-draft chart drafter you *commission*, exactly as Chapter 5 of [`mod-105`](../mod-105-ai-augmented-quantitative-analysis-and-modelling/05-build-vs-commission-delegation.md) frames the commissioning stance for quantitative work. The consultant specifies the question the exhibit answers, the model produces a candidate chart, the consultant verifies honesty and swaps chart type where the model's default is wrong for the data question. You do NOT ask the model whether the exhibit is honest; its answer is useless.

The visual-communication canon — Tufte's *The Visual Display of Quantitative Information*, Knaflic's *Storytelling with Data*, Cleveland's *Elements of Graphing Data*, Few's *Information Dashboard Design*, Wilke's *Fundamentals of Data Visualization* — is the assumed baseline, listed in [`PREREQUISITES.md`](../../PREREQUISITES.md). This chapter adds only the AI-augmented layer: the specific prompts to commission a candidate chart, the specific review tests to kill the dishonest defaults, and the specific rewrite moves that make a model-drafted exhibit shippable.

## Core concepts

### The three canonical tests an exhibit must pass

Three tests. In order. Every exhibit, every time.

**Test 1 — chart type matches the data question.**

Ask what question the exhibit answers for the audience, in one sentence. Match the chart type to that question.

| Data question | Honest chart type | Dishonest default the model often picks |
|---|---|---|
| How does this quantity change over time? | Line chart; small multiples for per-segment time series | Stacked area that hides the segments; column chart with 40 time buckets that becomes unreadable |
| How do these N categories compare at a single point? | Horizontal bar, sorted by value | 3D pie, donut, treemap for ≤ 5 categories (none of those let the eye compare) |
| How are two variables related? | Scatter; add an annotated line only if you have a fitted model you can defend | Scatter with a decorative trendline the model drew without a model |
| Where is each item relative to the distribution? | Dot plot; strip plot; box plot | Bar chart of individual observations with no sense of the distribution |
| How does an aggregate break down into parts of a whole at one point? | Stacked bar (if ≤ 4 parts); small multiples of bars (if > 4); table | Pie chart with 8 wedges |
| How does the same story differ across cells of a 2-D cut (segment × time; region × product)? | Small multiples (Tufte's panel grid) | A single overloaded chart with eight series on one canvas |
| What is the gap between where we are and where we claim to be going? | Waterfall or slope chart | Bar chart with no connecting line that hides the trajectory |
| What is the sequence of decisions or events? | Timeline or decision tree, not a chart | A chart forced on inherently non-numeric structure |

The rule is not "pick the fanciest chart that fits". It is Cleveland's rule: pick the chart whose encoding (position > length > angle > area > colour) lets the eye extract the answer *without being told*. Position along a common scale (bars, dots on an axis) beats angle (pie) beats area (treemap) for every quantitative comparison that matters.

**Test 2 — the scales are honest.**

Specifically:

- **Zero baseline on bar and column charts.** Always. A bar chart with a truncated y-axis — "we grew 20% quarter-over-quarter!" where the bars start at 95% and end at 114% — is the single most common dishonest chart in corporate reporting. Models produce this default when the data range is narrow and matplotlib or seaborn auto-tight-axes.
- **Zero or honest baseline on line charts.** Line charts have more latitude than bars because the eye reads them as *change*, not *level*. But a line chart whose y-axis is zoomed in to amplify a trivial change is still dishonest; the honest move is to show the baseline *and annotate the change* if the change is small.
- **Log scales used only when the question is multiplicative.** Rates of change over many orders of magnitude (compute cost per TFLOP, 2012–2025) belong on a log scale. A log scale on a quantity the client reads as additive (revenue, headcount) is a stealth deceit; the eye reads a halving as a small step.
- **Consistent scales across small multiples.** If the panels of a small-multiples grid have different y-axis scales, the "visual comparison" the grid promises is fake. Models default to per-panel auto-scaling; override it.
- **Honest aspect ratio.** Banking to 45° (Cleveland): line-chart aspect ratios that make the average slope of the plotted lines land around 45° are easiest to read. Model defaults are usually too wide (slopes flattened) or too tall (slopes exaggerated).
- **No chart that uses two y-axes to suggest a correlation the data does not show.** The correlation-by-dual-axis chart is almost never the honest answer; split into two panels or state the correlation as a number.

**Test 3 — no chart junk; no pre-attentive deceit.**

Tufte's data-ink ratio is the operative concept. Every non-data mark on the chart (gridlines, borders, drop shadows, legends, annotations) should justify its existence.

- **Remove 3D, bevels, drop shadows, gradients, dark backgrounds on dense charts.** All of them degrade the data-ink ratio. The model's defaults from Matplotlib / Seaborn / Plotly default stylesheets are usually close to honest; the model's defaults when asked for "a nice-looking chart" are usually not.
- **Minimal colour palette.** Colour encodes a variable or marks the one series the viewer should attend to. If every series is a different colour, colour is not encoding anything — it is decoration. Use grey for context series and one bright colour for the series the governing thought is about. Knaflic's whole chapter on pre-attentive attributes lives here.
- **Direct-label where you can.** A legend is a mapping the eye has to execute between two regions of the page. Direct labels on the lines themselves save that eye-work. The model will produce legends by default; rewrite to direct labels.
- **One annotation per chart.** The *one claim* the chart makes. Written as a sentence, placed on the chart itself, near the mark it is about. Not a title. Not a legend. An annotation.
- **Fonts, grids, ticks.** Thin, light gridlines (or no gridlines) beat heavy black gridlines. Minimal tick marks beat clutter. Use the firm's template font once you have the chart right; do not fight the template.

The three tests compose. A chart can fail each independently and often fails two or three in combination; the model's default is to fail 2 and 3 in the same chart, more often than it fails 1.

### The AI first-draft chart commissioning prompt

A single prompt shape, adapted from the four-part structure in [`mod-105/01`](../mod-105-ai-augmented-quantitative-analysis-and-modelling/01-commissioning-ai-drafted-quantitative-analysis.md), specialised for exhibits.

> **Role.** You are drafting an exhibit candidate for a consulting steering-committee deck. The exhibit has to pass the Tufte / Knaflic honesty bar on second review.
> **Context.** The governing thought of the deck: \[one sentence\]. The sub-claim this exhibit supports: \[one sentence\]. The audience: \[who\]. The dataset: \[describe the data, name the columns, name the units, name the vintage, link the workpaper\].
> **Task.** Produce *three* candidate charts (code and brief rationale) that could answer the data question "\[the data question in one sentence\]". For each candidate, name: the chart type, the x- and y-axes with units, the baseline, the colour-encoding rule (default to grey plus one highlight colour), the one annotation that carries the sub-claim. Do not add 3D, drop shadows, decorative gridlines, or dual axes.
> **Negative constraints.** Do not pick a pie chart for more than three segments. Do not truncate the y-axis of a bar chart. Do not fit a trendline unless I ask for one with a specified model. Do not add series to a chart to make it "richer"; stay with the minimum series the data question requires.
> **Output.** Three candidate chart specs with code (Matplotlib / Seaborn preferred for Python; a direct spec for Excel / Sheets if the workpaper is spreadsheet-based). One paragraph each stating the trade-off.

The prompt yields three candidates. The consultant picks one, judges, rewrites.

### The specific AI failure modes on exhibits

Six failure modes repeat across every current-generation model (Claude 4.x, GPT-4.x, Gemini 2.x) and every chart surface (Python plotting libraries, Excel / Sheets commands, in-chat image generation):

1. **Default-palette misuse.** The model colours every series a different colour from the default palette, treating colour as decoration. Override with grey-plus-highlight. Knaflic's pre-attentive discipline is the fix.
2. **Auto-tight y-axis on bar charts.** The model's plotting library tightens axes to data bounds by default. Override: force `ylim=(0, …)` on every bar chart. This is the single most common dishonesty the model will produce.
3. **Legend reflex.** The model inserts a legend even when direct-labelling the two lines would halve the eye-work. Edit prompts to direct-label.
4. **Over-annotated axes.** Tick labels at every integer value; gridlines at every tick. The model confuses "more labels" with "more readable". Fewer, larger tick labels on a sparse grid read better.
5. **Dual-axis correlation chart.** When asked to "show the relationship between X and Y over time", the model's reflex is a line chart with X on the left axis and Y on the right. Reject: split into two panels and state the correlation as a number, or produce a scatter if the data supports it.
6. **Chart-type confusion on part-to-whole over time.** Asked for "how our segments changed over time", the model reaches for stacked area — a chart that hides individual segment changes behind the stack. The honest alternative is small multiples of lines or a 100%-stacked bar at two time points; the model will not propose it unless prompted.

Build a one-page checklist of the six failure modes, tape it next to your monitor, and run it against every chart the model drafts. The six catch about 90% of the reviewable issues in your drafts.

### Chart-type decision: six questions in order

When the model offers a chart, run six questions in order before accepting. (The decision mirrors Wilke's framework in *Fundamentals of Data Visualization* and Cleveland's *Elements of Graphing Data*.)

1. *What is the data question this exhibit is answering, in one sentence?* If you cannot state it, you are not ready to pick a chart.
2. *Is the question about position along a scale (level, rank, comparison) or about change?* Scale → bars, dots. Change → lines, slopes.
3. *How many series? How many categories? How many time points?* Two series × twenty time points → line. Twenty categories × one measurement → horizontal bar. Three series × three segments × four time points → small multiples.
4. *Is there a reference or baseline the audience needs?* If yes, mark it (horizontal annotation line, reference bar). If the chart hides the baseline, re-pick.
5. *What is the one thing the audience must see?* That is what the colour, the annotation, and the sorting serve. Everything else is grey.
6. *Could a sorted table convey the same answer faster?* Sometimes the answer is yes. A table of seven rows with one bolded number can beat the chart for an exec audience; Few makes this case repeatedly.

If your six-question walk says "none of the model's three candidates is right", go back to the commissioning prompt with the correct chart type named explicitly, and ask for three *variants* of that type.

### When the data question is uncertainty

Quantitative exhibits often show a central estimate plus a band (sensitivity, scenario, confidence interval). [`mod-105/04`](../mod-105-ai-augmented-quantitative-analysis-and-modelling/04-honest-uncertainty-bands-in-quantitative-exhibits.md) is the depth read on this. Two Chapter-2-specific moves:

- **Make the band, not the point, the visual headline.** If the exhibit shows a 20–60% ROI range, the chart has to *feel* like a range. A chart that puts a bold point marker at the central value and a light grey band behind it reverses the honest emphasis. Thick band, light central marker, direct annotation naming the two bounds.
- **Name the band type in the annotation.** "Range across three scenarios", "80% confidence interval", "min/max observed in sample" are *different* bands with different interpretations. The annotation has to state which.

### When the exhibit is qualitative

Not every exhibit is numeric. Scorecards, decision trees, roadmap ganttes, 2×2 matrices, process diagrams, option-set tables. Three principles that cross over:

- **Every cell is content, not decoration.** A 2×2 with four generic quadrant labels and no cell-specific text is theatre. Each cell is where the content lives.
- **The axis definitions are load-bearing.** A 2×2 whose axes are "impact" and "effort" needs the units and thresholds named: what makes an item high-impact? High-effort? Without definitions the matrix is a Rorschach test.
- **AI drafts qualitative exhibits well at the surface and badly at the substance.** The model will populate every cell with plausible-sounding text; you have to verify each cell is engagement-specific and defensible. Treat the qualitative exhibit draft exactly like the Chapter 1 slide draft: candidate → judge → rewrite.

### The model as reader, not writer, of the final exhibit

A legitimate use of AI on exhibits *after* rewrite: paste the chart image or exported SVG back into a model and ask:

> "Read this chart as an exec audience would. What is the one thing it is telling you? What claim, if any, is it making that the data does not support? What would you improve for honesty, not for prettiness?"

This is the model as a *reader* — the Chapter 1 governing-thought reader pattern specialised for exhibits. It is not the final honesty check (the human reviewer in Chapter 5 is), but it catches surface issues cheaply. Treat the output as a list of candidate issues to consider, not a verdict.

## Example: three candidate charts, one exhibit that ships

The deck from Chapter 1 (consolidation of three support-AI vendors) has slide 2 — the cost-delta exhibit. The engagement's analyst has delivered the Chapter-2 workpaper from [`mod-105/02`](../mod-105-ai-augmented-quantitative-analysis-and-modelling/02-the-number-verification-discipline.md); the three-year total costs are: Vendor mix (current) $980k; Consolidated Claude Enterprise $760k; Consolidated Zendesk AI $840k. The sub-claim the exhibit supports: *"consolidating to a single enterprise tier saves $220k over three years against the current mix."*

**Commission (two minutes).**

Prompt to Claude: the exhibit-commissioning prompt above, with the data embedded and the sub-claim stated.

**Three candidates (model output).**

- **Candidate A:** vertical bar chart, three bars (current mix, consolidated Claude, consolidated Zendesk), y-axis $0 to $1,000k, colour grey-grey-highlight on the Claude bar, direct label on each bar with the three-year total, annotation above the Claude bar: *"$220k lower than current mix"*. Minimal grid.
- **Candidate B:** horizontal bar chart, same three options, sorted by cost ascending. Same colour discipline, same annotation. Direct labels inside each bar.
- **Candidate C:** waterfall chart from "current mix" to "consolidated Claude", with intermediate bars for "net licence delta", "removed Zendesk QA module", "added enterprise security premium", summing to the $220k reduction. Grey bars, highlight the final total bar.

**Judge (three minutes).**

- **A** passes tests 1–3. It is a bar chart, zero-baseline, no junk. It makes the comparison the governing thought needs. The direct labels make the numbers readable without squinting at the axis.
- **B** passes tests 1–3 and is slightly easier to read than A because horizontal bars sorted by value let the eye rank. Minor preference over A for an exec audience.
- **C** is interesting but answers a *different* question — *why* the Claude option is cheaper, not *that* it is. It belongs in the appendix for the Procurement-specific follow-up discussion, not on slide 2 of the steering deck. Save; do not use on slide 2.

Pick **B**.

**Rewrite (five minutes).**

- Replace legend with direct labels (the model drafted a legend by default; override).
- Tighten the annotation: *"Consolidating to Claude Enterprise saves $220k over three years against the current mix (net of enterprise security premium; three-year licence basis, no migration costs)."* The parenthetical is a Chapter-2 honesty move — it names what the exhibit does *not* include so the audience does not misread the number.
- Workpaper footnote: "Source: engagement workpaper 2026-01-12, sheet `vendor-total-cost`, cells B5 / B6 / B7; verified against procurement line items by \[Analyst Name\], reviewed by \[EM Name\]." That footnote is the Chapter-5 provenance tag and the Chapter-2 verification tie-back.
- Confirm the y-axis is zero-baselined and the font is the firm's template font.

**Review (one minute, EM).**

Your engagement manager reads the chart. Her comment: "Annotation is doing the right work. One tweak — change 'saves' to 'yields $220k lower three-year cost' because 'saves' pre-supposes the current mix is wasteful, which the deck does not argue." You take the edit.

Total consultant time on the exhibit: about eleven minutes. The chart ships honest.

If the consultant had accepted the model's first-pass candidate without the three-candidate / judge / rewrite loop, the risk was: a chart with the default legend-based colour scheme, no explicit annotation, and the implicit framing that one vendor is universally better — exactly the kind of chart a hostile reviewer at the client's procurement team would pick apart in the meeting.

## Summary

- Exhibits that ship have to pass three tests: **chart-type matches the data question**, **scales are honest**, **no chart junk**.
- Commission the first-draft chart from the model with a four-part prompt (role / context / task / negative constraints) and ask for three candidates — never one.
- Six AI failure modes recur: default-palette misuse, auto-tight bar-chart axes, legend reflex, over-annotated axes, dual-axis correlation charts, and stacked-area reflex on part-to-whole-over-time. Keep the checklist near your monitor.
- Match chart type to the data question with the six-question walk: question → scale vs change → series/category count → baseline → the one thing to see → could a table win?
- Uncertainty exhibits put the band in the visual foreground and the point marker in the background; name the band type in the annotation.
- Qualitative exhibits (scorecards, 2×2s, decision trees, roadmap ganttes) draft well at the surface and badly at the substance — treat them exactly like Chapter 1 slide drafts.
- Use the model as a *reader* of the final chart to catch surface issues; the final honesty check is the human reviewer from Chapter 5, not the model.
- Jagged-frontier posture: the model's first-pass chart is a competent draft, not a shippable exhibit. Spend the twenty minutes after the two-minute draft on honesty, not prettiness.
