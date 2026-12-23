# Exercise 4 — Cleaning Report

**Project:** Global Distribution of UNESCO World Heritage Sites
**Course:** Data Visualization 2026/27 — Module 5, Exercise 4
**Dataset:** UNESCO World Heritage List (`whc001.xlsx`), 1,273 properties, 55 columns

All numbers below come from [02-data-cleaning.ipynb](../notebooks/02-data-cleaning.ipynb) and can be traced to the raw file [whc001.xlsx](../data/raw/whc001.xlsx), which was never modified. The notebook compares `raw_df` with a deep copy taken before cleaning and confirms they are identical at the end.

| Item | Location |
|---|---|
| Raw data (untouched) | `data/raw/whc001.xlsx` |
| Cleaned data | `data/cleaned/heritage_cleaned.xlsx` |
| Cleaning log | `documentation/cleaning-log.csv` |
| Cleaning plan | `documentation/cleaning-plan.md` |
| Data dictionary | `documentation/data-dictionary.md` |
| Notebook | `notebooks/02-data-cleaning.ipynb` |

---

## 1. Cleaning plan

The plan was written before any transformation (full version: [cleaning-plan.md](../documentation/cleaning-plan.md)). The unit of observation is one World Heritage property, identified by `ID`. Priorities: 1 = affects a research question directly, 2 = affects consistency or identification, 3 = optional variables, Last = duplicates.

| # | Check | Problem or risk identified | Planned task | Priority |
|---|---|---|---|---|
| 1 | Structure | 55 columns, most unrelated to the research questions | Verify one row per property; keep only relevant variables | 1 |
| 2 | Types and formats | Year, danger status and transboundary should be integer/Boolean; coordinates are strings | Verify types; do not convert unknown Booleans to false | 1 |
| 3 | Conventions | Years reach 2026 but source metadata reports coverage to 2025 | Verify year range and coordinate format; document the discrepancy | 1 |
| 4 | NULL values | Missing coordinates, ISO codes, multimedia fields | Check blanks, whitespace and missing-value markers; no imputation | 1 core / 3 optional |
| 5 | Multiple values | Transboundary properties list several States Parties | Keep one record per property; never split by country | 1 |
| 6 | Spelling | Region and category labels could vary | Check whitespace, case and unexpected labels | 2 |
| 7 | Disambiguation | Similar names could be different properties | Identify properties by ID, never by name | 2 |
| 8 | Duplicates | Possible repeated rows or IDs | Check last, after all other checks | Last |

---

## 2. Cleaning log

The checks ran in the order above. The full log, with row and column counts before and after each step, is in [cleaning-log.csv](../documentation/cleaning-log.csv). It has 8 validation entries and 3 transformation entries.

### 2.1 Validation checks (no data changed)

| Step | Check | Result | Details |
|---|---|---|---|
| 1 | Structure | No issues | 1,273 rows, 55 columns, 1,273 unique IDs, all required columns present |
| 2 | Types and formats | No issues | ID and year are integers; danger status and transboundary are Boolean |
| 3 | Conventions | Finding | Years run 1978–2026; 0 invalid years and 0 invalid coordinates; **metadata discrepancy** (see section 4) |
| 4 | NULL values | Finding | 0 missing essential values; 2 missing coordinates; 1 missing ISO code; 0 missing-value markers |
| 5 | Multiple values | Reviewed | 5 regions and 3 categories valid; 51 transboundary properties kept as single records |
| 6 | Spelling | No issues | 0 whitespace problems; 0 label variations in region or category |
| 7 | Disambiguation | No issues | 0 repeated normalized names; all IDs unique |
| 8 | Duplicates | No issues | 0 duplicate rows; 0 duplicate IDs |

### 2.2 Transformations applied

| Step | Action | Reason | Rows before → after | Columns before → after | Cells affected |
|---|---|---|---|---|---:|
| 1 | Selected 9 relevant variables, excluded 46 | Keep only variables needed for Q1–Q4 | 1,273 → 1,273 | 55 → 9 | 58,558 |
| 1 | Renamed columns to snake_case (8 renamed) | Consistent, machine-friendly names | 1,273 → 1,273 | 9 → 9 | 0 |
| 4 | Converted 2 blank coordinate values to missing (`pd.NA`) | One consistent missing-value representation | 1,273 → 1,273 | 9 → 9 | 2 |

Column renaming: `ID` → `property_id`, `Name (English)` → `property_name`, `Region` → `region`, `Year of inscription` → `inscription_year`, `Category` → `category`, `In danger` → `in_danger`, `States Parties` → `states_parties`, `Transboundary` → `transboundary`. `geo_point_2d` kept its name.

No rows were removed, no duplicates were found, no values were corrected, and **no missing value was filled with an estimate** (no mean, last value or interpolation).

### 2.3 Decisions worth noting

- **ISO code reading error.** The preliminary exploration reported three missing ISO codes. Two of them were Namibia (IDs 1255 and 1430), whose valid code is `NA`; pandas' default settings read it as missing. The notebook reads the file with `keep_default_na=False`, which keeps these codes. Only ID 148 (Old City of Jerusalem and its Walls) has no ISO code.
- **Original years preserved.** The 25 records dated 2026 were kept, because no evidence supports a correction.

---

## 3. Before and after

| Measure | Before (raw) | After (cleaned) |
|---|---:|---:|
| Total records | 1,273 | 1,273 |
| Total columns | 55 | 9 |
| Unique property IDs | 1,273 | 1,273 |
| Duplicate rows | 0 | 0 |
| Unique regions | 5 | 5 |
| Unique categories | 3 | 3 |
| Earliest inscription year | 1978 | 1978 |
| Latest inscription year | 2026 | 2026 |
| Missing coordinates | 2 | 2 |
| Missing essential values | 0 | 0 |

Data types after cleaning: `property_id` int64, `inscription_year` int64, `in_danger` bool, `transboundary` bool, all other columns text.

Distribution of the cleaned data:

| Region | Properties |
|---|---:|
| Europe and North America | 588 |
| Asia and the Pacific | 313 |
| Latin America and the Caribbean | 155 |
| Africa | 115 |
| Arab States | 102 |

| Category | Properties |
|---|---:|
| Cultural | 991 |
| Natural | 240 |
| Mixed | 42 |

### Validation after cleaning

- Dimensions: 1,273 rows and 9 columns, as planned.
- All property values in the 8 non-coordinate columns are identical to the raw values (`assert_frame_equal`).
- The same 2 properties are missing coordinates before and after; all other coordinates are identical.
- The raw DataFrame is identical to the copy made before cleaning.
- The exported file was read back from `data/cleaned/heritage_cleaned.xlsx` and re-checked: shape, column names, unique integer IDs, no duplicates, Boolean columns and preserved values.

### Relevant examples

- **Namibia ISO code `NA`:** read as missing with default settings, kept correctly with `keep_default_na=False`.
- **Missing coordinates:** ID 1567 (Funerary and memory sites of the First World War, Western Front) and ID 868 (Routes of Santiago de Compostela in France). Both are multi-site properties.
- **2026 records:** for example ID 1758, The Bony Fish Fossils of the Western Limfjord, inscribed in 2026.

---

## 4. Limits and missing data

| Issue | Effect on the research questions | Handling |
|---|---|---|
| The source metadata reports coverage to 2025, but 25 records have inscription year 2026 | Affects Q2 (inscription trends): the last year may be incomplete or mislabelled | Retained. **Not yet verified against the official UNESCO source.** Any 2026 trend should be labelled as possibly partial. |
| 2 properties have no coordinates | Affects only map visualizations; regional and category comparisons are unaffected | Retained, shown as missing, never imputed. |
| 1 property (ID 148) has no ISO code | None; the column is not part of the cleaned dataset | Documented. |
| Transboundary properties (51) list several States Parties | Counting by country would double count them | Kept as one record per property using UNESCO's region. |
| The dataset is a snapshot of the current list | Inscription trends describe properties currently listed, not every property ever inscribed | Stated in the analysis. |
| Danger status is the status at download time | Q4 cannot describe changes in conservation status over time | Stated in the analysis. |
| 46 columns were excluded (multilingual text, images, video, criteria, GeoJSON, area) | None for Q1–Q4; the raw file keeps this information | Documented in the cleaning log. |

Estimated values: **0**. No missing value was filled in, so nothing in the dataset or in later charts is an estimate.

---

## Use of AI

AI assistance was used to suggest cleaning code, to review the notebook and to find errors. The transformations are repeatable from the notebook, and the results above were checked against the executed notebook output. See the conversation register in the repository for the record.
