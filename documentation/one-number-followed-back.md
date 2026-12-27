# One number, followed back

**Number traced:** **34**, the number of properties inscribed in **2000** in **Europe and North America**.

**Where it appears:** the title of the final Q2 chart, `visualizations/final/q2_annual_inscriptions.png`:
_"Europe and North America's 2000 peak (34 inscriptions) is the highest annual count of any region, 1978–2026"_.
It is also the peak value for that region in `data/chart-data/q2_peak_years.csv`.

**Why this number:** it is the largest annual count in the whole project, and it passes through every stage (raw → cleaned → analysis → chart data → chart). It can be re-counted by hand from the raw file.

---

## Summary of the path

```
data/raw/whc001.xlsx                         1,273 rows × 55 columns   (UNESCO DataHub export)
   │  notebooks/02-data-cleaning.ipynb       select 9 columns, rename, standardise blank coordinates
   ▼
data/cleaned/heritage_cleaned.xlsx           1,273 rows × 9 columns    (no rows removed)
   │  notebooks/03-data-analysis.ipynb       group by region + inscription_year, count property_id
   ▼
data/chart-data/q2_annual_inscriptions_by_region.csv    row 2000, column "Europe and North America" = 34
data/chart-data/q2_peak_years.csv                       Europe and North America, 2000, peak_count = 34
   │  notebooks/04-data-visualization.ipynb  read CSV, plot, write title
   ▼
visualizations/final/q2_annual_inscriptions.png         title states "34 inscriptions"
```

---

## Step 1 — Raw data: `data/raw/whc001.xlsx`

- Source: UNESCO DataHub, World Heritage List (`whc001`), whole dataset exported as Excel, downloaded 22 December 2026, licence CC BY-SA 4.0 (see `data/raw/README.md`).
- Shape: **1,273 rows × 55 columns**; one row = one World Heritage property; `ID` is unique.
- Columns used for this number:

| Raw column            | Role                            |
| --------------------- | ------------------------------- |
| `ID`                  | identifies each property        |
| `Region`              | one of five UNESCO regions      |
| `Year of inscription` | year the property was inscribed |

**Manual check on the raw file:** filter `Region = "Europe and North America"` and `Year of inscription = 2000`. The result is **34 rows**, with 34 distinct `ID`s (range 534–1011): 32 Cultural and 2 Natural.

(All five regions together: 61 properties were inscribed in 2000. Europe and North America has 588 properties in total.)

## Step 2 — Cleaning: `notebooks/02-data-cleaning.ipynb` → `data/cleaned/heritage_cleaned.xlsx`

What the notebook does to the columns and rows that matter here:

1. **Read** the raw file with `keep_default_na=False` and assert shape `(1273, 55)`, unique column names and unique `ID`s.
2. **Select** nine relevant columns from the original 55.
3. **Rename** them to snake_case: `ID → property_id`, `Region → region`, `Year of inscription → inscription_year`, `Category → category`, `In danger → in_danger`, etc.
4. **Standardise** blank `geo_point_2d` coordinates to a missing value. This touches coordinates only; it has no effect on region or year.
5. **Check** that `region` has exactly five valid values, `category` exactly three, no missing essential values, no duplicate rows and no duplicate IDs.
6. **Prove** that nothing else changed: `assert_frame_equal` between the raw columns and the cleaned columns confirms every protected value (including `region` and `inscription_year`) is identical.
7. **Export** to `data/cleaned/heritage_cleaned.xlsx` and read it back to verify.

**Result for this number:** no rows were removed or edited. The cleaned file has **1,273 rows × 9 columns**, and filtering `region = "Europe and North America"` and `inscription_year = 2000` still gives **34 rows**.

## Step 3 — Analysis: `notebooks/03-data-analysis.ipynb`

1. **Load** `heritage_cleaned.xlsx` and assert the expected columns, unique `property_id`, five valid regions, three valid categories and no missing years.
2. **Count** properties per region and year (section "Q2 — Inscription patterns over time"):

   ```python
   out = (data.groupby(["region", "inscription_year"])["property_id"].nunique()
              .reindex(grid, fill_value=0).rename("annual_count").reset_index())
   ```

   Counting `property_id` with `nunique()` means a property is counted once, and transboundary properties are not counted once per country. `reindex(..., fill_value=0)` adds zero-count years, so every region has all years 1978–2026.

3. **Find the peak year** per region with `peak_years()`. For Europe and North America the maximum `annual_count` is in **2000**, with **34**. All tied years are kept.
4. **Checks that protect the number:**
   - `q2["annual_count"].sum() == 1273`, so every property falls in exactly one region-year cell.
   - The final cumulative count per region equals the Q1 region total (588 for Europe and North America).
   - The notebook's independent recount from the **raw** workbook (`Counter` over `Region` and `Year of inscription`) matches the table.
   - A dedicated trace cell (notebook cell 20) takes the top region and its peak year, pulls the matching rows from the cleaned data and from the raw data, and asserts `len(trace_clean) == len(trace_raw) == chart_value` (34).
5. **Export** the chart-ready CSVs to `data/chart-data/` and read each one back to confirm it matches. A hash check confirms the raw and cleaned files were not modified.

## Step 4 — Chart data: `data/chart-data/`

- `q2_annual_inscriptions_by_region.csv`: wide format, one row per year and one column per region. The row for `inscription_year = 2000` reads:

  | inscription_year | Africa | Arab States | Asia and the Pacific | Europe and North America | Latin America and the Caribbean |
  | ---------------- | ------ | ----------- | -------------------- | ------------------------ | ------------------------------- |
  | 2000             | 3      | 1           | 11                   | **34**                   | 12                              |

  Column `Europe and North America` sums to 588 across all years and has a maximum of 34.

- `q2_peak_years.csv` lists the same value as `Europe and North America, 2000, peak_count = 34`.

## Step 5 — Chart: `notebooks/04-data-visualization.ipynb` → `visualizations/final/q2_annual_inscriptions.png`

1. Reads `q2_annual_inscriptions_by_region.csv`, sorted by `inscription_year`.
2. Draws five stacked panels (one per region) with a shared y-axis, so peaks can be compared directly.
3. Writes the title with the value taken from step 4: _"Europe and North America's 2000 peak (34 inscriptions) …"_.
4. Saves the figure to `visualizations/final/q2_annual_inscriptions.png`.

The height of the Europe and North America line at 2000 is the 34 from the CSV, and the CSV value is the count of the 34 raw rows from step 1.

---

## The 34 raw rows behind the number

These are the rows of `whc001.xlsx` with `Region = Europe and North America` and `Year of inscription = 2000`:

| #   | ID   | Name (English)                                                                | Category |
| --- | ---- | ----------------------------------------------------------------------------- | -------- |
| 1   | 534  | Garden Kingdom of Dessau-Wörlitz                                              | Cultural |
| 2   | 625  | Mir Castle Complex                                                            | Cultural |
| 3   | 696  | Kronborg Castle                                                               | Cultural |
| 4   | 797  | City of Verona                                                                | Cultural |
| 5   | 853  | Early Christian Necropolis of Pécs (Sopianae)                                 | Cultural |
| 6   | 859  | Holy Trinity Column in Olomouc                                                | Cultural |
| 7   | 875  | Archaeological Ensemble of Tarraco                                            | Cultural |
| 8   | 884  | Three Castles, Defensive Wall and Ramparts of the Market-Town of Bellinzona   | Cultural |
| 9   | 898  | High Coast / Kvarken Archipelago                                              | Natural  |
| 10  | 908  | Isole Eolie (Aeolian Islands)                                                 | Natural  |
| 11  | 930  | Palmeral of Elche                                                             | Cultural |
| 12  | 933  | The Loire Valley between Sully-sur-Loire and Chalonnes                        | Cultural |
| 13  | 958  | Walled City of Baku with the Shirvanshah's Palace and Maiden Tower            | Cultural |
| 14  | 960  | Monastery of Geghard and the Upper Azat Valley                                | Cultural |
| 15  | 963  | The Cathedral of St James in Šibenik                                          | Cultural |
| 16  | 965  | Rietveld Schröderhuis (Rietveld Schröder House)                               | Cultural |
| 17  | 968  | Agricultural Landscape of Southern Öland                                      | Cultural |
| 18  | 970  | Wachau Cultural Landscape                                                     | Cultural |
| 19  | 973  | Bardejov Town Conservation Reserve                                            | Cultural |
| 20  | 974  | Monastic Island of Reichenau                                                  | Cultural |
| 21  | 980  | Historic and Architectural Complex of the Kazan Kremlin                       | Cultural |
| 22  | 982  | Ensemble of the Ferapontov Monastery                                          | Cultural |
| 23  | 983  | Historic Town of St George and Related Fortifications, Bermuda                | Cultural |
| 24  | 984  | Blaenavon Industrial Landscape                                                | Cultural |
| 25  | 987  | Roman Walls of Lugo                                                           | Cultural |
| 26  | 988  | Catalan Romanesque Churches of the Vall de Boí                                | Cultural |
| 27  | 989  | Archaeological Site of Atapuerca                                              | Cultural |
| 28  | 990  | Assisi, the Basilica of San Francesco and Other Franciscan Sites              | Cultural |
| 29  | 994  | Curonian Spit                                                                 | Cultural |
| 30  | 996  | Historic Centre of Brugge                                                     | Cultural |
| 31  | 1005 | Major Town Houses of the Architect Victor Horta (Brussels)                    | Cultural |
| 32  | 1006 | Neolithic Flint Mines at Spiennes (Mons)                                      | Cultural |
| 33  | 1009 | Notre-Dame Cathedral in Tournai                                               | Cultural |
| 34  | 1011 | Cathedral and Churches of Echmiatsin and the Archaeological Site of Zvartnots | Cultural |

## How to reproduce

```python
import pandas as pd

raw = pd.read_excel("data/raw/whc001.xlsx", keep_default_na=False)
n_raw = len(raw[(raw["Region"] == "Europe and North America") & (raw["Year of inscription"] == 2000)])

clean = pd.read_excel("data/cleaned/heritage_cleaned.xlsx", keep_default_na=False)
n_clean = len(clean[(clean["region"] == "Europe and North America") & (clean["inscription_year"] == 2000)])

chart = pd.read_csv("data/chart-data/q2_annual_inscriptions_by_region.csv")
n_chart = int(chart.loc[chart["inscription_year"] == 2000, "Europe and North America"].iloc[0])

print(n_raw, n_clean, n_chart)   # 34 34 34
```
