# Data Dictionary

## 1. Dataset Overview

- **Project:** Global Distribution of UNESCO World Heritage Sites
- **Dataset:** World Heritage List (whc001)
- **Publisher:** UNESCO
- **Source:** https://data.unesco.org/explore/dataset/whc001/information/
- **Raw file:** `data/raw/whc001.xlsx`
- **File format:** Microsoft Excel (.xlsx)
- **Licence:** Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)
- **Total records:** 1,273
- **Total variables:** 55
- **Geographical coverage:** Five UNESCO regions
- **Observed temporal coverage:** 1978–2026
- **Unit of observation:** One UNESCO World Heritage property per record
- **Unique identifier:** `ID`

## 2. Relevant Variables

| Original column name | Variable type | Description | Missing values | Research question |
|---|---|---|---:|---|
| `ID` | Identifier | Unique identifier of a World Heritage property. | 0 | Q1–Q4 |
| `Name (English)` | String | English name of the property. | 0 | Supporting variable |
| `Region` | Categorical | UNESCO geographical region assigned to the property. | 0 | Q1–Q4 |
| `Year of inscription` | Integer | Year in which the property was originally inscribed on the World Heritage List. | 0 | Q2 |
| `Category` | Categorical | Heritage classification: Cultural, Natural or Mixed. | 0 | Q3, Q4 |
| `In danger` | Boolean | Indicates whether the property is currently listed as being in danger. | 0 | Q4 |
| `States Parties` | String | State or States Parties associated with the property. | 0 | Supporting variable |
| `Transboundary` | Boolean | Indicates whether the property extends across national boundaries. | 0 | Supporting variable |
| `geo_point_2d` | String | Geographical coordinates represented as latitude and longitude. | 2 | Optional geographical visualization |

## 3. Variable Domains

### Region

The dataset contains five distinct UNESCO regions:

- Africa
- Arab States
- Asia and the Pacific
- Europe and North America
- Latin America and the Caribbean

### Category

The dataset contains three heritage categories:

- Cultural
- Natural
- Mixed

### In danger

The variable contains two Boolean values:

- `True`: The property is listed as being in danger.
- `False`: The property is not listed as being in danger.

### Year of inscription

- Data type: `int64`
- Minimum observed value: 1978
- Maximum observed value: 2026
- Missing values: 0
- Values that could not be interpreted numerically: 0

## 4. Preliminary Data Quality Assessment

The initial exploration identified the following characteristics:

- All 1,273 property identifiers are unique.
- No missing property identifiers were detected.
- No duplicate rows were detected.
- The essential variables required for the research questions contain no detected missing values.
- Two records have missing geographical coordinates.
- One record (ID 148, Jerusalem, site proposed by Jordan) has a missing States Parties ISO code. The preliminary exploration reported three because pandas' default settings read the valid ISO code `NA` (Namibia; IDs 1255 and 1430) as a missing value. The cleaning notebook reads the file with `keep_default_na=False`, which preserves these codes.
- Several multilingual descriptions, image captions and video-related variables contain missing values.
- The `End date` variable contains no populated values.

The official dataset metadata reports temporal coverage ending in 2025, whereas the downloaded dataset contains inscription years up to 2026. This discrepancy was examined during the data quality assessment: 25 records have an inscription year of 2026. They are retained, because no evidence supports a correction, and their status is documented as a metadata discrepancy.

## 5. Variable Selection

The analysis will primarily use the property identifier, UNESCO region, inscription year, heritage category and danger status.

Property names, States Parties and transboundary status will be retained as supporting variables. Geographic coordinates may be used for additional geographical visualization.

Multilingual descriptions, multimedia information, image captions and other variables unrelated to the research questions are not required for the main analysis.

The original dataset will remain unchanged in the raw data directory.

## 6. Analytical Considerations

- Each World Heritage property will be counted once using its unique identifier.
- Transboundary properties will not be counted separately for each associated country in regional comparisons.
- Regional comparisons will use UNESCO's own regional classifications.
- Inscription trends represent the inscription years of properties included in the downloaded snapshot, rather than a complete historical record of the World Heritage List.
- The danger status represents the status recorded in the downloaded dataset, not a complete historical record of changes in conservation status.

## 7. Reproducibility

The preliminary exploration was performed using Python and Pandas in a Jupyter Notebook.

- [Raw dataset](../data/raw/whc001.xlsx)
- [Data exploration notebook](../notebooks/01-data-exploration.ipynb)
- [Sources and licences](sources-and-licences.md)

No permanent cleaning, imputation, record removal or dataset merging was performed during this preliminary exploration. Detailed quality checks and transformations will be documented during the cleaning phase.