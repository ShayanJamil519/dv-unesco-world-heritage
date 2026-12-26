# Exercise 7 — Tests with several tools and libraries

**Project:** Global Distribution of UNESCO World Heritage Sites  
**Data:** UNESCO World Heritage List (whc001), [source and licence](../documentation/sources-and-licences.md).  
**Research questions:** [Q1–Q4](../documentation/research-questions.md)  
**Test dates:** 25–26 December 2026

## Tools and online tool assessment

- **Datawrapper:** web application, free plan; version not recorded.
- **Python Matplotlib:** local visualization library, used in [04-data-visualization.ipynb](../notebooks/04-data-visualization.ipynb); library version not recorded.

Datawrapper's [official pricing and privacy information](https://www.datawrapper.de/pricing) states that uploaded data are confidential and that visualizations are private until published. Its free plan supports PNG exports with Datawrapper attribution. The [publishing documentation](https://www.datawrapper.de/academy/publishing-and-unpublishing) explains that exporting an image does not require publishing a visualization.

The aggregated UNESCO chart data originate from publicly available CC BY-SA 4.0 data and contain no sensitive personal information. PNG exports are sufficient for this academic project. Datawrapper is therefore suitable; Matplotlib runs locally and provides reproducible chart code. The online-tool assessment was supplied by the project author; the exact date of the official-documentation review relative to the first upload is not recorded.

## Preliminary sketches

Five paper sketches were completed on **25 December 2026**, before software testing:

- [Q1 — Ranked regional distribution](../visualizations/sketches/01-q1-regional-distribution.jpg)
- [Q2 — Annual inscription patterns](../visualizations/sketches/02-q2-inscription-trends.jpg)
- [Q3 — Heritage category composition](../visualizations/sketches/03-q3-category-composition.jpg)
- [Q4 — Regional danger-listed proportions](../visualizations/sketches/04-q4-regional-danger.jpg)
- [Q4 — Region–category danger-listed proportions](../visualizations/sketches/05-q4-category-danger.jpg)

## Experiment log

| Date | Tool or library (version, if known) | What I tried (chart and data) | Result (file or link) | Kept or dropped, and why |
|---|---|---|---|---|
| 25 December 2026 | Datawrapper | T01 — Q1: donut chart of global regional shares; [CSV](../data/chart-data/q1_regional_distribution.csv). | [T01](../visualizations/tests/datawrapper/T01-q1-donut.png) | Dropped: communicates composition, but similar-sized segments are harder to compare precisely than aligned bars. |
| 25 December 2026 | Datawrapper | T02 — Q1: ranked horizontal bar chart of regional property counts; [CSV](../data/chart-data/q1_regional_distribution.csv). | [T02](../visualizations/tests/datawrapper/T02-q1-bar.png) | Kept: common baseline, ordering and direct count labels make regional comparisons clear. |
| 26 December 2026 | Datawrapper | T03 — Q2: multi-line chart of annual inscriptions by region, 1978–2026; [CSV](../data/chart-data/q2_annual_inscriptions_by_region.csv). | [T03](../visualizations/tests/datawrapper/T03-q2-line.png) | Dropped: overlapping lines make individual regional patterns and peaks harder to follow. |
| 26 December 2026 | Matplotlib | T04 — Q2: five small-multiple line charts with shared scales; [CSV](../data/chart-data/q2_annual_inscriptions_by_region.csv). | [T04](../visualizations/tests/matplotlib/T04-q2-small-multiples.png) | Kept: separate panels improve trend readability while shared scales retain comparability. |
| 26 December 2026 | Matplotlib | T05 — Q3: grouped horizontal bars of within-region category percentages; [CSV](../data/chart-data/q3_category_composition.csv). | [T05](../visualizations/tests/matplotlib/T05-q3-grouped-bar.png) | Dropped: supports individual category comparison, but is less compact for communicating composition. |
| 25 December 2026 | Datawrapper | T06 — Q3: 100% stacked horizontal bar chart of heritage category composition; [CSV](../data/chart-data/q3_category_composition.csv). | [T06](../visualizations/tests/datawrapper/T06-q3-stacked-bar.png) | Kept: equal-length bars show each region as a whole and make composition easy to compare. |
| 26 December 2026 | Datawrapper | T07 — Q4: ranked horizontal bars of regional danger-listed percentages; [CSV](../data/chart-data/q4_danger_by_region.csv). | [T07](../visualizations/tests/datawrapper/T07-q4-regional-danger.png) | Dropped: clear ranking, but the experimental labels omit underlying counts and denominators. |
| 26 December 2026 | Matplotlib | T08 — Q4: ranked regional lollipop (dot) chart with percentages and count/denominator labels; [CSV](../data/chart-data/q4_danger_by_region.csv). | [T08](../visualizations/tests/matplotlib/T08-q4-dotplot.png) | Kept: direct labels communicate both proportions and their underlying group sizes. |
| 26 December 2026 | Datawrapper | T09 — Q4: grouped bars of danger-listed percentages by region and heritage category; [CSV](../data/chart-data/q4_danger_by_region_category.csv). | [T09](../visualizations/tests/datawrapper/T09-q4-grouped-bar.png) | Dropped: less compact and does not display denominators for individual groups. |
| 26 December 2026 | Matplotlib | T10 — Q4: annotated region–category heatmap; [CSV](../data/chart-data/q4_danger_by_region_category.csv) and [cleaned workbook](../data/cleaned/heritage_cleaned.xlsx) for counts and denominators. | [T10](../visualizations/tests/matplotlib/T10-q4-heatmap.png) | Kept: shows all 15 combinations compactly, with percentages and underlying counts, including genuine zeros. |

The Matplotlib experimental code is retained in the [visualization notebook](../notebooks/04-data-visualization.ipynb). All ten experimental results, including the rejected designs, are retained separately from the refined exports.

## Final visualizations

All five refined charts were produced on **26 December 2026**.

| Research question | Selected test | Tool | Final export |
|---|---|---|---|
| Q1 | T02 | Datawrapper | [Regional distribution](../visualizations/final/q1-regional-distribution.png) |
| Q2 | T04 | Matplotlib | [Annual inscriptions](../visualizations/final/q2_annual_inscriptions.png) |
| Q3 | T06 | Datawrapper | [Category composition](../visualizations/final/q3_category_composition.png) |
| Q4 | T08 | Matplotlib | [Regional danger-listed proportions](../visualizations/final/q4_danger_by_region.png) |
| Q4 | T10 | Matplotlib | [Region–category danger-listed proportions](../visualizations/final/q4_danger_by_region_category.png) |

**Summary:** Five paper sketches, ten digital experiments (six Datawrapper and four Matplotlib), five kept and five dropped. The final selection contains two Datawrapper charts and three Matplotlib charts, meeting the two-tool requirement.

**Use of AI:** AI assisted with visualization alternatives and critique of sketches, experimental charts and refined charts. The author confirmed the Keep/Drop decisions. AI feedback does not replace independent verification or final approval by the author. Relevant interactions are documented through the [AI conversation register](../ai-conversations/README.md) and the project report's Generative AI Usage appendix.
