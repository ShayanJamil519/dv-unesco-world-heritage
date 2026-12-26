# Q4 validation report — danger proportions by region and category (T09)

Deliverable: `data/chart-data/q4_danger_by_region_category.csv` (columns `region, Cultural, Natural, Mixed`; 5 rows; numeric percentages, 2 dp, no `%` signs). Produced by the last cell of `notebooks/03-data-analysis.ipynb`.

## Calculation
`in_danger_pct = in_danger_count / known_status * 100`, per region x category cell. Known status equals total properties in every cell (no unknown status), so the denominator is the number of properties in that region and category, not the region total. The notebook's long-format table already used this denominator; no correction was needed.

## Checks (all passed)
- Source `data/raw/whc001.xlsx`: 1,273 unique properties; 58 in danger, 1,215 not, none missing.
- All 15 cells re-counted from the raw file: totals and danger counts match the long-format table exactly; percentages match to 1e-9.
- No duplicated region-category combination; all 5 regions and 3 categories present; all values within 0-100; no missing values.
- Wide values equal the long-format percentages rounded to 2 dp; the brief's preliminary reference values were all confirmed.

## Zero and missing values
Every 0.00 is a confirmed 0 of n (Africa Mixed 0/5, Arab States Natural 0/8, Arab States Mixed 0/3, Asia and the Pacific Mixed 0/13, Europe and North America Mixed 0/13, Latin America and the Caribbean Mixed 0/8). No cell has a zero denominator; nothing was imputed.

## Small samples (n < 10)
Africa Mixed (5), Arab States Natural (8), Arab States Mixed (3), Latin America and the Caribbean Mixed (8).

## Datawrapper settings
Grouped Bars; labels `region`; series `Cultural`, `Natural`, `Mixed`; percent axis 0-30 (maximum 27.47).

## Corrections
None to the data. Counts and denominators are no longer in this CSV; they remain in the notebook's `q4_rc` table.
