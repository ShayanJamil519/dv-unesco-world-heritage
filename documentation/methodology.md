# Analysis Methodology Plan

**Project:** Global Distribution of UNESCO World Heritage Sites  
**Course:** Data Visualization 2026/27  
**Phase:** Analyze  
**Course reference:** Module 6 — Analyze  
**Status:** Approved and implemented in `notebooks/03-data-analysis.ipynb`.

## 1. Dataset and analytical scope

The analysis will use the cleaned UNESCO World Heritage List (whc001).

- Source: [UNESCO DataHub](https://data.unesco.org/explore/dataset/whc001/information/).
- Dataset: `data/cleaned/heritage_cleaned.xlsx`.
- Original dataset: 1,273 unique property records and 55 columns.
- Geographical scope: five UNESCO regions.
- Heritage categories: Cultural, Natural and Mixed.
- Observed inscription years: 1978–2026.
- Analysis tools: Python, pandas and Jupyter Notebook.

The unit of observation is one World Heritage property. Confirm the final cleaned file's dimensions and column names before analysis. The cleaned input will remain unchanged.

## 2. General analytical rules

- Count distinct properties using `property_id`.
- Use UNESCO's original regional and category classifications.
- Count each transboundary property once in its assigned region.
- Retain properties with missing coordinates; coordinates are not needed for these questions.
- Validate `region`, `category`, `inscription_year` and `in_danger`.
- Distinguish empty groups from missing or invalid observations.
- Document exclusions and their reasons. Do not invent or impute analytical values.
- Treat the dataset as a snapshot of the World Heritage List.

## 3. Q1 — Regional distribution

### Research question

How are UNESCO World Heritage Sites distributed across the five UNESCO regions?

### Selected methods

- Count unique properties in each region.
- Calculate each region's share of the global dataset.
- Rank regions by property count in descending order, using alphabetical order to resolve ties.

### Justification

Absolute counts show the number of listed properties, while percentage shares show how much each region contributes to the overall distribution.

### Indicators and formulas

| Indicator               | Unit       |
| ----------------------- | ---------- |
| Regional property count | Properties |
| Global share            | Percentage |

$$
S_r = \frac{N_r}{N}\times100
$$

Where $N_r$ is the number of unique properties in region $r$ and $N$ is the total number of eligible unique properties.

### Denominator and inclusion criteria

Include all unique properties with valid UNESCO region classifications. The denominator is the total across all five regions.

### Limitations

Counts describe officially listed properties, not all heritage worldwide. Regional size, population and number of countries are not accounted for.

### Verification procedures

- Verify exactly five regions and unique property IDs.
- Reconcile regional counts with the eligible dataset total.
- Verify that shares sum to 100%, allowing for rounding.
- Independently reproduce a regional count and share from the raw dataset.

## 4. Q2 — Inscription patterns over time

### Research question

How have the inscription patterns of currently listed UNESCO World Heritage Sites changed across regions from 1978 to 2026?

### Selected methods

- Calculate annual inscription counts by year and region.
- Calculate cumulative counts of currently listed properties within each region.
- Compare regional trends and peak inscription years. If several years tie for a region's peak, all tied years are retained.
- Compare results with and without 2026.

### Justification

Annual counts describe inscription activity represented in the snapshot. Cumulative counts show how the inscription histories of currently listed properties have accumulated over time.

### Indicators and formulas

| Indicator                    | Unit                |
| ---------------------------- | ------------------- |
| Annual inscription count     | Properties per year |
| Cumulative inscription count | Properties          |

$$
N_{r,t}=\operatorname{countDistinct}(property\_id)_{r,t}
$$

$$
C_{r,t}=\sum_{y=1978}^{t}N_{r,y}
$$

Where $r$ is the region and $t$ is the inscription year.

### Denominator and inclusion criteria

No denominator is needed for counts. Include valid inscription years and regions. Construct a complete region–year grid; use zero for combinations with no recorded properties in the snapshot, not for missing source values.

### Limitations

The published metadata ends in 2025, but the file includes records for 2026. Verify the latest records and qualify their coverage. Previously delisted properties may be absent, so cumulative counts do not reconstruct the historical size of the World Heritage List.

### Verification procedures

- Verify the observed inscription-year range and check 2026 against the official source.
- Reconcile annual counts and final cumulative counts with Q1.
- Confirm cumulative counts never decrease.
- Independently reproduce selected year–region counts.
- Assess whether excluding 2026 changes the conclusions.

## 5. Q3 — Heritage category composition

### Research question

How does the proportion of cultural, natural and mixed World Heritage Sites differ across UNESCO regions?

### Selected methods

- Count properties for every region–category combination.
- Calculate each category's percentage within its region.
- Compare category composition across regions while retaining absolute counts.

### Justification

Within-region percentages enable comparisons between regions with different total numbers of listed properties.

### Indicators and formulas

| Indicator                      | Unit       |
| ------------------------------ | ---------- |
| Region–category property count | Properties |
| Within-region category share   | Percentage |

$$
P_{r,c}=\frac{N_{r,c}}{N_r}\times100
$$

Where $N_{r,c}$ is the number of properties in category $c$ and region $r$, and $N_r$ is the corresponding regional total.

### Denominator and inclusion criteria

Use all eligible properties within the respective region as the denominator, not the global total. Retain Cultural, Natural and Mixed as separate categories. Validate category completeness before calculation.

### Limitations

Percentage composition does not indicate the absolute number or significance of heritage properties. Small category groups require careful interpretation.

### Verification procedures

- Confirm the three expected categories.
- Reconcile category counts with regional totals from Q1.
- Verify that category percentages sum to 100% within each nonempty region.
- Independently reproduce a category count and percentage.

## 6. Q4 — Properties listed as being in danger

### Research question

How does the proportion of World Heritage Sites listed as being in danger vary across UNESCO regions and heritage categories?

### Selected methods

- Calculate danger-listed counts and percentages by region.
- Repeat by heritage category and by region–category combination.
- Compare proportions alongside underlying group counts.

### Justification

Proportions enable fairer comparisons between groups of different sizes. Reporting numerators and denominators helps avoid misleading conclusions about small groups.

### Indicators and formulas

| Indicator                      | Unit       |
| ------------------------------ | ---------- |
| Total properties in group      | Properties |
| Properties listed as in danger | Properties |
| Proportion listed as in danger | Percentage |

$$
D_g=\frac{I_g}{N_g}\times100
$$

Where $I_g$ is the number of properties marked `in_danger = True` in group $g$, and $N_g$ is the number with valid, known danger status in the same group.

### Denominator and inclusion criteria

Use the total of known danger-status properties within each corresponding region, category or region–category group. If status is complete, this equals the group total. Unknown statuses must be reported separately and must not be treated as False. A zero denominator produces an undefined percentage; a zero numerator with a positive denominator produces 0%.

### Limitations

Danger status describes the official list at the snapshot date. It does not measure historical danger, all conservation threats or the probability of future damage. High percentages in small groups may represent few properties.

### Verification procedures

- Validate Boolean danger status and check for missing values.
- Verify that danger counts do not exceed known-status denominators.
- Confirm percentages are between 0% and 100%.
- Reconcile counts across all three aggregation levels.
- Independently reproduce selected danger proportions.
- Calculate combined proportions from combined counts, not averages of subgroup percentages.

## 7. Reproducibility and independent verification

The analysis will be implemented in `notebooks/03-data-analysis.ipynb`.

| Repository location                  | Purpose                                 |
| ------------------------------------ | --------------------------------------- |
| `data/raw/whc001.xlsx`               | Original dataset                        |
| `data/cleaned/heritage_cleaned.xlsx` | Cleaned analytical input                |
| `notebooks/02-data-cleaning.ipynb`   | Cleaning and transformations            |
| `notebooks/03-data-analysis.ipynb`   | Analysis and verification               |
| `data/chart-data/`                   | Question-specific chart-ready CSV files |
| `documentation/findings.md`          | Verified findings                       |

Retain aggregation tables, filtering and exclusion records, independent calculations and validation results. Reproduce selected indicators directly from the raw Excel dataset using filters or pivot tables. Trace at least one final chart value back through the chart data and notebook to its source records. Preserve full calculation precision and round only for presentation.

## 8. Visualization tools and selection (Visualize phase)

- Tools: Datawrapper (online, unpublished charts, PNG export) and Matplotlib (`notebooks/04-data-visualization.ipynb`, run on the chart-ready CSVs in `data/chart-data/`).
- Ten experimental charts (T01–T10) were tested and are retained in `visualizations/tests/`; the full record, with dates and reasons for keeping or dropping each, is in [Exercise 7](../exercises/07-tool-testing-log.md).
- One chart was selected per question for refinement (Q4 has two): T02, T04, T06, T08 and T10. Selection considered accuracy of comparison, direct labelling of counts and denominators, and readability.
- Final charts are in `visualizations/final/`: `q1-regional-distribution.png`, `q2_annual_inscriptions.png`, `q3_category_composition.png`, `q4_danger_by_region.png`, `q4_danger_by_region_category.png`.

## 9. Methodology approval

- [x] Confirm the cleaned dataset and analytical variables.
- [x] Approve the selected methods, formulas and denominators for Q1–Q4.
- [x] Approve treatment of 2026 coverage, empty groups and missing values.
- [x] Review the inclusion criteria and limitations.
- [x] Confirm independent verification procedures.
- [x] Finalize the methodology before implementation.
