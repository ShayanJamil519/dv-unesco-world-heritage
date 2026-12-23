# Data Cleaning Plan

**Project:** Global Distribution of UNESCO World Heritage Sites  
**Course:** Data Visualization 2026/27 — Module 5, Exercise 4  
**Dataset:** UNESCO World Heritage List (whc001)  
**Status:** Proposed plan — subject to review before execution

## 1. Objective

Prepare a reproducible, fit-for-purpose dataset for the four [research questions](research-questions.md) while preserving the original UNESCO export. The cleaning phase will assess structure, completeness, validity, consistency and uniqueness. Transformations will be applied only when justified by evidence.

- Input: [whc001.xlsx](../data/raw/whc001.xlsx)
- Preliminary evidence: [01-data-exploration.ipynb](../notebooks/01-data-exploration.ipynb)
- Schema: [data dictionary](data-dictionary.md)
- Initial dimensions: 1,273 rows and 55 columns.
- Unit of observation: one UNESCO World Heritage property, identified by `ID`.
- Planned output: `data/cleaned/heritage_cleaned.csv`.

The preliminary exploration identified 1,273 unique property IDs and no exact duplicate rows. Before cleaning, a reproducible random sample of full records will be inspected across all 55 columns.

## 2. Priority classification

| Priority | Meaning |
|---|---|
| 1 — High | Directly affects the accuracy of one or more research questions. |
| 2 — Medium | Affects consistency or reliable identification of properties. |
| 3 — Low | Concerns optional variables with limited analytical impact. |
| Last | Duplicate verification will be performed after the preceding checks. |

## 3. Eight data-quality checks

The checks follow the order presented in Module 5. All checks will be recorded, including those that require no changes.

| Check | Observed condition or potential problem | Validation task | Planned action | Priority and reason |
|---|---|---|---|---|
| 1. Structure | 1,273 records, 55 columns; several fields are unrelated to the questions. | Inspect full records, column names and the unit of observation. Verify that required fields exist. | Preserve one row per property; select relevant variables only after full-record checks. Keep the raw file unchanged. | 1 — High: correct unit of observation is essential for Q1–Q4. |
| 2. Types and formats | Inscription years are integer values; danger status is Boolean; coordinates are stored as strings. | Verify identifier, year, category, region and Boolean formats. Inspect coordinate representation if retained. | Preserve valid types and identifiers; correct only verified format inconsistencies. Do not convert unknown Boolean values to false. | 1 — High for core fields; 3 — Low for optional coordinates. |
| 3. Conventions | Observed years extend to 2026, but the supplied source metadata reports coverage through 2025. | Verify year meaning, official source coverage, coordinate order and decimal notation. Confirm UTF-8 and CSV separator on export. | Retain observed 2026 values (25 records) unless evidence supports a correction; document the metadata discrepancy and its verification status. | 1 — High: year coverage affects Q2. |
| 4. NULL values | Two missing coordinates, two missing GeoJSON areas, one genuinely missing country ISO code (the preliminary count of three wrongly treated Namibia's valid code `NA` as missing), missing multimedia values and a fully empty end-date field. No missing core variables detected in preliminary exploration. | Check NULLs, blank strings, whitespace-only values and potential missing-value markers. Assess relevance to each question. | Preserve valid properties; do not impute optional fields. Exclude irrelevant columns from the analytical copy. Investigate any unexpected missing core values. | 1 — High for core fields; 3 — Low for optional fields. |
| 5. Multiple values | Some properties may include multiple States Parties, components or inscription/extension years. | Inspect legitimate multi-value fields and verify that each property has one region and one category for the chosen analysis. | Preserve multi-country information in a single property record. Do not split records or count a property once per country. Use the original inscription year for Q2. | 1 — High: prevents double-counting. |
| 6. Spelling | No inconsistent region or category labels were identified in preliminary exploration. | Check leading/trailing whitespace, case variations, hidden spaces and unexpected categories. | Standardize only confirmed inconsistencies against official labels. Preserve accents and legitimate property names. | 2 — Medium: inconsistent labels can split analytical groups. |
| 7. Disambiguation | Similar property names may refer to distinct properties; no conflict has been confirmed. | Inspect identical or potentially ambiguous English names and compare IDs, regions and States Parties. | Use official IDs for identification. Do not merge properties solely on name similarity. | 2 — Medium: prevents false matches. |
| 8. Duplicates | Preliminary exploration found zero duplicate rows and 1,273 distinct IDs. | Repeat full-record duplicate and property-ID checks after the preceding checks, including after any approved corrections. Investigate conflicting IDs. | Remove only independently verified duplicate records, if any; log every resolution. If none are found, record that no removal was necessary. | Last: earlier corrections may reveal duplicates. |

## 4. Missing-value handling

| Variable | Preliminary missing count | Planned decision |
|---|---:|---|
| `ID` | 0 | Preserve; must remain complete and unique. |
| `Region` | 0 | Preserve; required for regional comparisons. |
| `Year of inscription` | 0 | Preserve valid years. |
| `Category` | 0 | Preserve valid classifications. |
| `In danger` | 0 | Preserve actual Boolean values; if unknown status is discovered, exclude it from the applicable rate denominator and report it. |
| `geo_point_2d` | 2 | Preserve missing values; retain these properties in non-map analyses. |
| `Geographic area (GeoJSON)` | 2 | Not selected for the main analytical dataset. |
| `States Parties (ISO codes)` | 1 (preliminary: 3) | Not selected; missing codes do not justify property removal. The preliminary count included Namibia (IDs 1255, 1430), whose ISO code `NA` was read as missing by pandas' default NA parsing; the cleaning notebook uses `keep_default_na=False`. Only ID 148 is truly missing. |
| `End date` | 1,273 | Exclude from the analytical copy because it is not required for Q1–Q4. |
| Multimedia and multilingual descriptions | Various | Exclude irrelevant fields from the analytical copy. |

No imputation or row removal is planned based on the currently observed missing optional values.

## 5. Selected variables

| Original column | Proposed cleaned column | Role |
|---|---|---|
| `ID` | `property_id` | Unique identifier; Q1–Q4. |
| `Name (English)` | `property_name` | Supporting identification. |
| `Region` | `region` | UNESCO regional classification; Q1–Q4. |
| `Year of inscription` | `inscription_year` | Original inscription year; Q2. |
| `Category` | `category` | Heritage classification; Q3 and Q4. |
| `In danger` | `in_danger` | Danger-list status at the snapshot; Q4. |
| `States Parties` | `states_parties` | Supporting country context. |
| `Transboundary` | `transboundary` | Supporting cross-border identification. |
| `geo_point_2d` | `geo_point_2d` | Optional map visualization. |

Column selection and renaming are planned transformations for analytical usability, not evidence that excluded columns are inaccurate. The full source dataset will remain unchanged.

## 6. Data limitations

- The published metadata reports temporal coverage ending in 2025, while the downloaded dataset contains inscription years up to 2026 (25 records). These records were retained because no evidence supports a correction; they have not yet been verified against the official UNESCO source.
- Inscription trends represent the properties included in the downloaded UNESCO dataset snapshot, not a complete historical register.
- Danger status represents the status recorded in the downloaded dataset, not historical changes.
- Two properties have no geographical coordinates. They are retained and excluded only from map visualizations; no coordinates were imputed.
- One property (ID 148, Jerusalem) has no States Parties ISO code. The preliminary exploration reported three because Namibia's valid code "NA" was read as missing; this was resolved by reading the file with keep_default_na=False.
- Transboundary properties remain individual property records for regional analysis, so they are not counted once per country.

The original UNESCO Excel dataset is preserved. All actual transformations are documented in documentation/cleaning-log.csv. The cleaned dataset is saved as data/cleaned/heritage_cleaned.xlsx. 

## 7. Validation criteria and evidence

Before exporting the cleaned dataset:

- Confirm that the raw Excel file is unchanged and the notebook can be rerun from it.
- Reconcile row counts and unique IDs before and after each actual transformation.
- Verify that all five UNESCO regions and three heritage categories remain valid.
- Check integer inscription years, danger status and required-variable completeness.
- Confirm that no property has been lost, duplicated or reassigned without documented justification.
- Record missing-value counts, data types, samples, duplicate checks and dimensions before and after cleaning.
- Verify CSV export by reading it back with explicit identifier and Boolean handling and checking results against the cleaned DataFrame.

The expected output has 1,273 properties and nine selected columns, provided the checks reveal no justified changes to that scope. This is a target, not a verified cleaning result. No merge is planned.

### Planned evidence

- `notebooks/02-data-cleaning.ipynb` — ordered checks, transformations and validation outputs.
- `documentation/cleaning-log.csv` — actual checks and changes, reasons, before-and-after files and counts.
- `data/cleaned/heritage_cleaned.csv` — verified analytical dataset.
- `exercises/04-cleaning-report.pdf` — cleaning plan, cleaning log, before-and-after evidence, and remaining limitations.

All cleaning decisions and AI-assisted suggestions will be reviewed against the source and actual notebook results before being reported as completed. Consequential AI use will be documented in the conversation register and Appendix A.
