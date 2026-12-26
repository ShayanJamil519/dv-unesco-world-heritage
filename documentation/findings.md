# Analysis Findings

**Source:** `notebooks/03-data-analysis.ipynb` run on `data/cleaned/heritage_cleaned.xlsx` (1,273 properties, 5 regions, inscription years 1978–2026).
**Figures:** taken from the exported CSVs in `data/chart-data/` and cross-checked against the raw workbook.

## Q1 — Regional distribution

### Findings

- Europe and North America has the most properties (588) and Arab States the fewest (102).
- Europe and North America alone holds 46.19% of all properties. Together with Asia and the Pacific (24.59%) it holds 70.78%.
- The remaining three regions each hold between 8% and 12.2%: Latin America and the Caribbean 12.18%, Africa 9.03%, Arab States 8.01%.
- Europe and North America has about 5.8 times as many properties as Arab States and about 1.9 times as many as Asia and the Pacific.

### Supporting evidence

- Notebook section "Q1 — Regional distribution"; `data/chart-data/q1_regional_distribution.csv`.
- Counts sum to 1,273 and shares to 100% (asserted in the notebook; reproduced from the raw workbook).

### Limitations

- Counts are listed properties, not all heritage. Region size, population and number of countries are not accounted for.
- Each transboundary property is counted once, in its assigned region.

## Q2 — Inscription patterns over time

### Findings

- Peak inscription years (all ties kept): Europe and North America 2000 (34); Asia and the Pacific 2010 and 2023 (12 each); Latin America and the Caribbean 1999 and 2000 (12 each); Arab States 1979 and 1982 (9 each); Africa 1980 (7).
- Across all regions combined, the busiest years are 2000 (61), 1999 (48), and 1997, 2023 and 1979 (45 each).
- Rankings by total count do not change when 2026 is excluded.

### Supporting evidence

- Notebook sections "Q2 — Inscription patterns over time" (annual and cumulative tables, peak years, coverage sensitivity).
- `data/chart-data/q2_annual_inscriptions_by_region.csv`, `q2_peak_years.csv`, `q2_coverage_sensitivity.csv`.
- 2026 contributes 25 properties: Europe and North America 8, Asia and the Pacific 8, Arab States 5, Africa 3, Latin America and the Caribbean 1. Peak years are the same with and without 2026.

### Limitations

- Published metadata ends in 2025 but the file contains 2026 records; their coverage must be checked against the official source.
- Only currently listed properties are included. Delisted properties may be absent, so cumulative counts do not reconstruct the historical list.
- Annual counts show inscription activity in the snapshot, not the reasons for it.

## Q3 — Heritage category composition

### Findings

- Cultural is the largest category in every region.
- Share of Cultural properties: Arab States 89.22%, Europe and North America 85.03%, Asia and the Pacific 72.84%, Latin America and the Caribbean 69.03%, Africa 56.52%.
- Africa has the largest Natural share (39.13%, 45 of 115), followed by Latin America and the Caribbean (25.81%) and Asia and the Pacific (23.00%). Arab States has the smallest (7.84%).
- Mixed is the smallest category everywhere, between 2.21% (Europe and North America) and 5.16% (Latin America and the Caribbean).
- Overall: 991 Cultural, 240 Natural and 42 Mixed properties.

### Supporting evidence

- Notebook section "Q3 — Heritage category composition"; `data/chart-data/q3_category_composition.csv`.
- Category counts reconcile to the regional totals from Q1, and percentages sum to 100% within each region.

### Limitations

- Percentages hide absolute numbers. Arab States' 3 Mixed properties is 2.94%, while Asia and the Pacific's 13 is 4.15%.
- Small groups, especially Mixed, make percentage differences sensitive to one or two properties.

## Q4 — Properties listed as being in danger

### Findings

- 58 of 1,273 properties (4.56%) are listed as in danger; no danger status is unknown.
- By region: Arab States 24.51% (25 of 102), Africa 11.30% (13 of 115), Latin America and the Caribbean 4.52% (7 of 155), Asia and the Pacific 1.92% (6 of 313), Europe and North America 1.19% (7 of 588).
- Arab States and Africa together hold 38 of the 58 danger-listed properties, from 217 properties in total.
- By category: Natural 6.25% (15 of 240), Cultural 4.34% (43 of 991), Mixed 0% (0 of 42).
- By region and category, the highest proportions are Arab States Cultural 27.47% (25 of 91) and Africa Natural 22.22% (10 of 45). Africa Cultural is 4.62% (3 of 65). All Arab States danger listings are Cultural.
- Within-category comparison (denominator = properties of that region and category): Cultural is highest in Arab States (27.47%) and far lower elsewhere (Africa 4.62%, Latin America and the Caribbean 4.67%, Asia and the Pacific 1.75%, Europe and North America 1.20%). Natural is highest in Africa (22.22%, 10 of 45), then Latin America and the Caribbean (5.00%, 2 of 40), Asia and the Pacific (2.78%, 2 of 72), Europe and North America (1.33%, 1 of 75) and Arab States (0%, 0 of 8).
- Natural exceeds Cultural in Africa, Asia and the Pacific, Europe and North America, and Latin America and the Caribbean; the reverse holds in Arab States. In Asia and the Pacific, Europe and North America, and Latin America and the Caribbean, the differences between Natural and Cultural danger-listed proportions are relatively small, ranging from approximately 0.13 to 1.03 percentage points. These differences should be interpreted cautiously because the category denominators differ.
- None of the 42 Mixed properties across the five UNESCO regions are listed as being in danger (denominators 3-13 per region), so no regional pattern can be read for Mixed.

### Supporting evidence

- Notebook section "Q4 — Properties listed as in danger".
- `data/chart-data/q4_danger_by_region.csv`, `q4_danger_by_category.csv`.
- `data/chart-data/q4_danger_by_region_category.csv` (Datawrapper grouped bars: `region, Cultural, Natural, Mixed`, percentages to 2 dp); validation in `documentation/q4-validation-report.md`.
- Percentages use known-status properties as denominators; counts do not exceed denominators and lie within 0–100%.

### Limitations

- Danger status is a snapshot of the official list; it does not measure historical danger, all conservation threats or future risk.
- Several groups are small (for example Arab States Natural 0 of 8, Africa Mixed 0 of 5), so their percentages are fragile.
- Region-category cells with fewer than 10 properties: Africa Mixed (5), Arab States Natural (8), Arab States Mixed (3), Latin America and the Caribbean Mixed (8). One property changes these percentages by 12.5-33.3 points; they should not be ranked or interpreted.
- Danger listing is an administrative status, and this analysis does not examine its causes.
