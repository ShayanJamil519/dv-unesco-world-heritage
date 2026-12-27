# Exercise 11 — Accessibility Check

**Project:** Global Distribution of UNESCO World Heritage Sites
**Author:** Shayan Jamil
**Dataset:** UNESCO World Heritage List (whc001)

## Objective

Assess the accessibility of the five final project visualizations through contrast measurements, colour-vision deficiency checks, alternative text and documented decisions about necessary changes.

## Chart 1 — Q1: Regional distribution

### 1. The chart

**Title:** Europe and North America accounts for the largest share of UNESCO World Heritage Sites.

**Tool:** Datawrapper

**Chart type:** Ranked horizontal bar chart

![Q1 — Regional distribution](../visualizations/final/q1-regional-distribution.png)

**Tool:** [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/)

**Test date:** 27 December 2026

| Element                    | Foreground | Background | Contrast ratio | WCAG reference | Result |
| -------------------------- | ---------- | ---------- | -------------- | -------------- | ------ |
| Chart title                | #000000    | #FFFFFF    | 21:1           | 4.5:1          | Pass   |
| Subtitle and region labels | #181818    | #FFFFFF    | 17.75:1        | 4.5:1          | Pass   |
| Horizontal bars            | #075477    | #FFFFFF    | 8.25:1         | 3:1            | Pass   |
| Numerical labels           | #FFFFFF    | #075477    | 8.25:1         | 4.5:1          | Pass   |
| Calculation note           | #656565    | #FFFFFF    | 5.82:1         | 4.5:1          | Pass   |
| Source and attribution     | #888888    | #FFFFFF    | 3.54:1         | 4.5:1          | Fail   |

Five of the six tested colour pairs meet their applicable WCAG reference thresholds. All main graphical elements, regional labels, numerical values and calculation notes meet the relevant contrast references.

The source and attribution text falls below the 4.5:1 reference threshold for normal text.

### 3. Colour-blind safety

**Tool:** [Coblis — Color Blindness Simulator](https://www.color-blindness.com/coblis-color-blindness-simulator/)

**Test date:** 27 December 2026

| Simulation    | Observation                                                            | Result |
| ------------- | ---------------------------------------------------------------------- | ------ |
| Protanopia    | All bars, regional labels and numerical values remain distinguishable. | Pass   |
| Deuteranopia  | Regional ranking and numerical values remain readable.                 | Pass   |
| Tritanopia    | All bars and labels remain distinguishable.                            | Pass   |
| Achromatopsia | Regional comparisons remain understandable without colour.             | Pass   |

Colour is not the only means of communicating information. The chart uses direct regional labels, numerical values, bar lengths and descending order to communicate regional differences.

No red–green colour combination is used. The chart remains interpretable under all four tested colour-vision simulations.

### 4. Alternative text

**Alternative text:**

Ranked horizontal bar chart showing the distribution of 1,273 UNESCO World Heritage properties across five regions. Europe and North America has the most properties, with 588 (46.19%), followed by Asia and the Pacific (313), Latin America and the Caribbean (155), Africa (115), and Arab States (102).

**Longer description:**

Europe and North America accounts for 46.19% of all listed properties, followed by Asia and the Pacific (24.59%), Latin America and the Caribbean (12.18%), Africa (9.03%), and Arab States (8.01%). Europe and North America and Asia and the Pacific together account for 70.78% of all listed properties.

### 5. Changes made after checking

The original chart design was retained because the main graphical elements, title, labels and numerical values meet the applicable WCAG contrast reference thresholds.
The chart also remains interpretable under all four tested colour-vision simulations without relying on colour alone.

The source and attribution footer has a contrast ratio of 3.54:1, below the 4.5:1 reference for normal text. This limitation was retained because the Datawrapper configuration used does not provide an option to customize the footer text colour.

The source attribution is also provided separately in the project documentation and presentation's sources and licences section.

The footer contrast limitation remains documented rather than being reported as a successful contrast check.

Alternative text was added to the chart in the project presentation to support screen-reader accessibility.

## Chart 2 — Q2: Annual inscription patterns

### 1. The chart

**Research question:** How have the inscription patterns of currently listed UNESCO World Heritage Sites changed across regions from 1978 to 2026?

**Title:** Europe and North America's 2000 peak (34 inscriptions) is the highest annual count of any region, 1978–2026.

**Tool:** Python Matplotlib

**Chart type:** Small-multiple line charts

![Q2 — Annual inscription patterns](../visualizations/final/q2_annual_inscriptions.png)

### 2. Contrast

**Tool:** [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/)

**Test date:** 27 December 2026

| Element                         | Foreground | Background | Contrast ratio | WCAG reference                   | Result          |
| ------------------------------- | ---------- | ---------- | -------------- | -------------------------------- | --------------- |
| Titles, labels and axes         | #000000    | #FFFFFF    | 21:1           | 4.5:1 for text; 3:1 for graphics | Pass            |
| Blue lines and markers on white | #1F77B4    | #FFFFFF    | 4.82:1         | 3:1                              | Pass            |
| Blue lines against gridlines    | #1F77B4    | #E7E7E7    | 3.89:1         | 3:1                              | Pass            |
| Gridlines against white         | #E7E7E7    | #FFFFFF    | 1.23:1         | 3:1 if essential                 | Below reference |
| Blue lines against axis borders | #1F77B4    | #000000    | 4.35:1         | 3:1                              | Pass            |

All essential text and data-encoding graphical elements meet their applicable WCAG contrast reference thresholds.

The 3:1 reference was applied to the blue lines and circular markers because they are graphical elements rather than text.

The light grey gridlines have a contrast ratio of 1.23:1, which is below the reference for essential graphical elements. However, they serve as supporting visual guides. The main regional trends remain understandable without relying on them.

Exact annual values are available in the chart-ready dataset.

### 3. Colour-blind safety

**Tool:** [Coblis — Color Blindness Simulator](https://www.color-blindness.com/coblis-color-blindness-simulator/)

**Test date:** 27 December 2026

| Simulation    | Observation                                              | Result |
| ------------- | -------------------------------------------------------- | ------ |
| Protanopia    | Regional lines, trends and peaks remain distinguishable. | Pass   |
| Deuteranopia  | All five regional patterns remain visible.               | Pass   |
| Tritanopia    | Lines and regional peaks remain distinguishable.         | Pass   |
| Achromatopsia | Regional trends remain understandable without colour.    | Pass   |

**Colour is not the only means of communication.**
Each UNESCO region occupies a separate, directly labelled panel. Shared horizontal and vertical scales allow consistent comparisons between regions.

A consistent blue line with circular markers represents annual property counts. No red–green colour combination is used.

**Simulator display limitation:** Minor blurriness was observed in the Coblis previews, particularly around small axis labels and circular markers. The original chart was personally inspected and did not exhibit the same issue.

The blurriness was therefore documented as a limitation observed in the simulator display rather than a defect confirmed in the original visualization.

**Result:** The main regional trends remain distinguishable under all four tested colour-vision simulations.

### 4. Alternative text and longer description

**Alternative text:**

Five small-multiple line charts showing annual inscription counts of currently listed UNESCO World Heritage properties across five regions from 1978 to 2026. Europe and North America records the highest annual regional count, with
34 properties inscribed in 2000.

**Longer description:**

The five regional charts use shared horizontal and vertical scales to compare annual inscription counts between 1978 and 2026.

- Africa: peak of 7 properties in 1980.
- Arab States: peak of 9 properties in 1979 and 1982.
- Asia and the Pacific: peak of 12 properties in 2010 and 2023.
- Europe and North America: peak of 34 properties in 2000, representing the highest annual count across all regions.
- Latin America and the Caribbean: peak of 12 properties in 1999 and 2000.

All five regions record zero properties for 2020 and 2022 in the downloaded dataset snapshot.

The chart represents the inscription histories of currently listed properties rather than a complete historical record of all properties ever inscribed.

**Supporting data:**

- [Annual inscription counts by region](../data/chart-data/q2_annual_inscriptions_by_region.csv)
- [Regional peak years](../data/chart-data/q2_peak_years.csv)

### 5. Changes made after checking or reasons for retaining the chart

The original visualization was retained because all essential text and data-encoding graphical elements meet their applicable WCAG contrast reference thresholds.

The blue lines and circular markers were retained because they provide sufficient measured contrast against the white background, supporting gridlines and black axis borders.

The light grey gridlines have a contrast ratio of 1.23:1. They were retained as supporting visual guides to avoid competing visually with the annual inscription lines.

The low gridline contrast remains a documented limitation. Exact annual values are available in the chart-ready CSV.

The small-multiple layout, direct panel labels, consistent line colour and shared axis scales were retained because regional trends remain distinguishable under all four tested colour-vision simulations.

Minor blurriness observed in the Coblis previews was not present in the original chart. Therefore, no changes to fonts, line widths or marker sizes were required on this basis.

Alternative text was added to the chart image in the project presentation, and a longer description was included in the accessibility report to support access to the chart's key findings and underlying data.

**Final decision:** Retain the original visualization with the documented limitations.

## Chart 3 — Q3: Heritage category composition

### 1. The chart

**Research question:** How does the proportion of Cultural, Natural and Mixed World Heritage properties vary across the five UNESCO regions?

**Title:** UNESCO World Heritage Sites by Category and Region

**Tool:** Datawrapper

**Chart type:** 100% stacked horizontal bar chart

**Revised visualization:**

![Q3 — Heritage category composition](../visualizations/final/q3_category_composition.png)

### 2. Contrast

**Tool:** [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/)

**Test date:** 27 December 2026

#### Before accessibility improvements

| Element                              | Foreground | Background | Ratio   | WCAG reference   | Result          |
| ------------------------------------ | ---------- | ---------- | ------- | ---------------- | --------------- |
| Chart title                          | #000000    | #FFFFFF    | 21:1    | 4.5:1            | Pass            |
| Subtitle, legend and regional labels | #181818    | #FFFFFF    | 17.75:1 | 4.5:1            | Pass            |
| Explanatory note                     | #656565    | #FFFFFF    | 5.82:1  | 4.5:1            | Pass            |
| Source and attribution               | #888888    | #FFFFFF    | 3.54:1  | 4.5:1            | Fail            |
| Percentage axis labels               | #A2A2A2    | #FFFFFF    | 2.55:1  | 4.5:1            | Fail            |
| Cultural value labels                | #FFFFFF    | #A85B00    | 5.04:1  | 4.5:1            | Pass            |
| Natural value labels                 | #FFFFFF    | #087F72    | 4.89:1  | 4.5:1            | Pass            |
| Mixed segments against white         | #B42323    | #FFFFFF    | 6.55:1  | 3:1              | Pass            |
| Cultural against Natural             | #A85B00    | #087F72    | 1.03:1  | 3:1              | Fail            |
| Natural against Mixed                | #087F72    | #B42323    | 1.33:1  | 3:1              | Fail            |
| Gridlines against Cultural           | #CB9C66    | #A85B00    | 2.03:1  | 3:1 if essential | Below reference |
| Gridlines against Natural            | #6BB2AA    | #087F72    | 1.99:1  | 3:1 if essential | Below reference |
| Numerical labels crossing gridlines  | #FFFFFF    | #6BB2AA    | 2.44:1  | 4.5:1            | Fail            |

The identical colour pairs previously tested for Q1 were reused where applicable.

The original assessment identified insufficient contrast between adjacent category segments, low-contrast percentage axis labels and numerical labels crossing gridlines.

#### After accessibility improvements

The original palette was replaced with dark blue for Cultural, gold for Natural and charcoal for Mixed properties.

| Element                                     | Foreground | Background | Ratio   | WCAG reference | Result |
| ------------------------------------------- | ---------- | ---------- | ------- | -------------- | ------ |
| Cultural numerical labels                   | #FFFFFF    | #17365D    | 12.19:1 | 4.5:1          | Pass   |
| Proposed black Natural labels               | #000000    | #B58B25    | 6.68:1  | 4.5:1          | Pass   |
| Natural segment against white               | #B58B25    | #FFFFFF    | 3.14:1  | 3:1            | Pass   |
| Mixed segment against white                 | #252525    | #FFFFFF    | 15.32:1 | 3:1            | Pass   |
| Cultural against Natural                    | #17365D    | #B58B25    | 3.88:1  | 3:1            | Pass   |
| Natural against Mixed                       | #B58B25    | #252525    | 4.87:1  | 3:1            | Pass   |
| Grey explanatory text                       | #656565    | #FFFFFF    | 5.82:1  | 4.5:1          | Pass   |
| White Natural numerical labels, if retained | #FFFFFF    | #B58B25    | 3.14:1  | 4.5:1          | Fail   |
| Source and attribution                      | #888888    | #FFFFFF    | 3.54:1  | 4.5:1          | Fail   |

The contrast between Cultural and Natural segments improved from 1.03:1 to 3.88:1.

The contrast between Natural and Mixed segments improved from 1.33:1 to 4.87:1.

Both adjacent category boundaries now meet the 3:1 graphical contrast reference.

The vertical gridlines and percentage axis labels were removed, eliminating the original issues involving these elements. Direct percentage labels and the explanatory note continue to communicate the underlying values.

### 3. Colour-blind safety

**Tool:** [Coblis — Color Blindness Simulator](https://www.color-blindness.com/coblis-color-blindness-simulator/)

**Test date:** 27 December 2026

#### Before accessibility improvements

| Simulation    | Observation                                                          | Result              |
| ------------- | -------------------------------------------------------------------- | ------------------- |
| Protanopia    | Cultural and Mixed categories appear in similar olive-brown colours. | Limited distinction |
| Deuteranopia  | Cultural and Mixed categories appear in similar brown-gold colours.  | Limited distinction |
| Tritanopia    | Cultural and Mixed categories appear in similar reddish colours.     | Limited distinction |
| Achromatopsia | All three segments appear in similar grey tones.                     | Poor distinction    |

The original teal-green and red combination presented a potential colour-vision accessibility issue.

Category identification depended partly on colour, although numerical labels and consistent segment positions provided additional information.

#### After accessibility improvements

| Simulation    | Observation                                                                                    | Result               |
| ------------- | ---------------------------------------------------------------------------------------------- | -------------------- |
| Protanopia    | The lighter Natural segments remain distinguishable from the dark Cultural and Mixed segments. | Improved distinction |
| Deuteranopia  | Adjacent category boundaries remain clearly visible.                                           | Improved distinction |
| Tritanopia    | Cultural, Natural and Mixed segments remain distinguishable by hue and lightness.              | Improved distinction |
| Achromatopsia | The lighter middle segments remain distinguishable from the darker outer segments.             | Improved distinction |

The revised palette removes the original red-green combination and introduces greater differences in lightness between adjacent categories.

The grayscale simulation shows a substantial improvement in the visibility of segment boundaries.

Cultural and Mixed segments are both relatively dark, so the consistent left-to-right category order, legend, direct numerical labels and explanatory note remain important for interpreting the chart without colour.

The revised chart demonstrates improved category distinction under all four tested colour-vision simulations. This does not independently establish that every numerical label meets the text contrast reference.

### 4. Alternative text and longer description

**Alternative text:**

A 100% stacked horizontal bar chart comparing Cultural, Natural and Mixed World Heritage properties across five UNESCO regions. Cultural properties dominate every region, ranging from 56.52% in Africa to 89.22% in Arab States. Africa has the highest proportion of Natural properties at 39.13%, while Mixed properties represent the smallest category in every region.

**Longer description:**

The chart compares the percentage composition of Cultural, Natural and Mixed World Heritage properties within each of the five UNESCO regions.

Each horizontal bar represents the total percentage of properties within its respective region. Regional totals differ, so the percentages represent within-region shares rather than shares of the global dataset.

| UNESCO region                   | Total properties | Cultural | Natural | Mixed |
| ------------------------------- | ---------------: | -------: | ------: | ----: |
| Arab States                     |              102 |   89.22% |   7.84% | 2.94% |
| Europe and North America        |              588 |   85.03% |  12.76% | 2.21% |
| Asia and the Pacific            |              313 |   72.84% |  23.00% | 4.15% |
| Latin America and the Caribbean |              155 |   69.03% |  25.81% | 5.16% |
| Africa                          |              115 |   56.52% |  39.13% | 4.35% |

Cultural properties are the largest category in every region. Arab States has the highest Cultural proportion at 89.22%, while Africa has the lowest at 56.52%.

Africa records the highest Natural proportion at 39.13%, compared with 7.84% in Arab States.

Mixed properties have relatively small shares in every region, ranging from 2.21% in Europe and North America to 5.16% in Latin America and the Caribbean.

Percentages are rounded to two decimal places. Regional totals may differ slightly from 100% due to rounding.

**Supporting data:**

[Heritage category composition by region](../data/chart-data/q3_category_composition.csv)

### 5. Changes made after checking or reasons for retaining the chart

The initial accessibility assessment identified insufficient contrast between adjacent category segments and limitations in colour-vision simulations.

The following visual improvements were implemented:

- Cultural colour changed from #A85B00 to #17365D.
- Natural colour changed from #087F72 to #B58B25.
- Mixed colour changed from #B42323 to #252525.
- Vertical gridlines were removed to prevent interference
  with numerical labels.
- Low-contrast percentage axis labels were removed.
- The red-green category combination was eliminated.

The revised palette improved Cultural–Natural contrast from 1.03:1 to 3.88:1 and Natural–Mixed contrast from 1.33:1 to 4.87:1.

The four colour-vision simulations were repeated and showed improved distinction between adjacent segments, including in grayscale.

The 100% stacked bar structure, regional ordering, underlying data, numerical labels and explanatory note were preserved.

Mixed category percentages remain available in the explanatory note because the segments are too narrow to consistently accommodate numerical labels.

The source and attribution footer remains below the normal-text contrast reference. This limitation was retained because the Datawrapper configuration used does not allow footer colour customization.

The complete category percentages are also provided in the longer description and supporting dataset.

**Decision:** Retain the improved palette and simplified chart layout.

## Chart 4 — Q4: Danger-listed Properties by Region

### 1. Chart Identification

- **Title:** Danger-listed proportions across UNESCO regions
- **Chart type:** Horizontal lollipop chart
- **Visualization tool:** Matplotlib
- **File:** `visualizations/final/q4_danger_by_region.png`
- **Accessibility testing date:** 27 December 2026

![Horizontal lollipop chart comparing the percentage of danger-listed World Heritage properties across five UNESCO regions. The Arab States have the highest proportion at 24.51%, while Europe and North America have the lowest at 1.19%.](../visualizations/final/q4_danger_by_region.png)

### 2. Colour Contrast Evaluation

**Tool:** [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/)

The WCAG contrast thresholds were used as accessibility reference
criteria:

- Normal text (AA): 4.5:1
- Large text (AA): 3:1
- Essential graphical objects (AA): 3:1
- Normal text (AAA): 7:1
- Large text (AAA): 4.5:1

| Foreground | Background | Contrast ratio | Normal text AA | Normal text AAA | Large text AA | Large text AAA | Graphical objects AA |
| ---------- | ---------- | -------------: | -------------- | --------------- | ------------- | -------------- | -------------------- |
| #000000    | #FFFFFF    |           21:1 | Pass           | Pass            | Pass          | Pass           | Pass                 |
| #1F77B4    | #FFFFFF    |         4.82:1 | Pass           | Fail            | Pass          | Pass           | Pass                 |
| #1F77B4    | #E7E7E7    |         3.89:1 | Fail           | Fail            | Pass          | Fail           | Pass                 |
| #E7E7E7    | #FFFFFF    |         1.23:1 | Fail           | Fail            | Fail          | Fail           | Fail                 |
| #000000    | #1F77B4    |         4.35:1 | Fail           | Fail            | Pass          | Fail           | Pass                 |
| #000000    | #E7E7E7    |        16.98:1 | Pass           | Pass            | Pass          | Pass           | Pass                 |

#### Evaluation

- Black text against the white background provides excellent contrast.
- Blue lollipop lines and markers against white satisfy the AA
  graphical contrast threshold.
- Blue graphical elements against light grey gridlines satisfy
  the AA graphical contrast threshold but fail normal text thresholds.
- Light grey gridlines against white fail all tested contrast
  thresholds. However, they are supplementary reference elements
  rather than essential carriers of information.
- Black against blue fails the AA normal text threshold.
  This limitation is not applicable to the data labels because
  they are positioned outside the blue markers.
- Black text against light grey gridlines passes all tested
  contrast thresholds.

The essential text and graphical elements satisfy their applicable
WCAG AA contrast thresholds for the tested colour combinations.
Not all combinations satisfy AAA requirements.

### 3. Colour Blindness Evaluation

**Tool:** [Coblis Colour Blindness Simulator](https://www.color-blindness.com/coblis-color-blindness-simulator/)

| Simulation    | Observation                                                                                                                                                  | Result                     |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------- |
| Protanopia    | Lines and markers remain distinguishable. Regional comparisons remain understandable, although smaller text appears slightly blurry.                         | Pass with minor limitation |
| Deuteranopia  | The graphical elements remain visible and the regional ranking is preserved. Smaller labels show slight blurriness.                                          | Pass with minor limitation |
| Tritanopia    | The blue graphical elements appear teal, but their meaning and relative positions remain unchanged. Slight blurriness is visible.                            | Pass with minor limitation |
| Achromatopsia | The chart remains interpretable in greyscale because positions, line lengths and direct labels communicate the values. Smaller text appears slightly blurry. | Pass with minor limitation |

#### Evaluation

The chart does not rely exclusively on colour to communicate
information. Regional differences are represented through horizontal
position, line length, circular markers and direct numerical labels.

A single colour is used consistently across all five regions,
avoiding dependence on red-green colour distinctions.

Some blurriness is visible in the Coblis previews, particularly
in smaller text and the explanatory footnote. The source of this
blurriness cannot be confirmed from the screenshots alone.

Despite this limitation, the main regional comparisons remain
interpretable across all four simulations.

### 4. Alternative Text and Long Description

#### Alternative Text

Horizontal lollipop chart comparing danger-listed World Heritage
properties across five UNESCO regions. The Arab States have the
highest proportion at 24.51%, while Europe and North America
have the lowest at 1.19%.

#### Long Description

The chart displays the percentage of World Heritage properties
listed as being in danger within each UNESCO region, ordered
from highest to lowest.

- Arab States: 24.51% (25 out of 102 properties)
- Africa: 11.30% (13 out of 115 properties)
- Latin America and the Caribbean: 4.52% (7 out of 155 properties)
- Asia and the Pacific: 1.92% (6 out of 313 properties)
- Europe and North America: 1.19% (7 out of 588 properties)

The horizontal axis ranges from 0% to 30%. Each region is
represented by a horizontal line ending in a circular marker,
with its percentage and property counts displayed directly.

Percentages are calculated using properties with known danger
status as the denominator. The danger-list status reflects
the dataset snapshot rather than historical danger-list status.

### 5. Accessibility Improvements and Final Decision

The original chart already incorporates several accessibility
features:

- High-contrast black text against a white background.
- A single consistent colour for all graphical elements.
- Direct percentage and property-count labels.
- Clearly labelled regional categories.
- A consistent horizontal percentage scale.
- Visual encoding based on position and length rather than
  colour alone.

The low-contrast gridlines are retained because they are
supplementary and do not contain unique information.

The chart does not require mandatory colour changes based on
the applicable contrast tests and colour blindness simulations.

Minor readability limitations observed in the simulated previews
are acknowledged. Alternative text and a long description are
provided to support access to the underlying information.

**Final decision:** Retain the original visualization.

## Chart 5 — Q4: Danger-listed Properties by Region and Heritage Category

### 1. Chart Identification

- **Title:** Danger-listed proportions by region and heritage category
- **Chart type:** Annotated heatmap
- **Visualization tool:** Matplotlib
- **Colour palette:** YlOrRd (Yellow–Orange–Red)
- **File:** `visualizations/final/q4_danger_by_region_category.png`
- **Accessibility testing date:** 27 December 2026

![Annotated heatmap comparing danger-listed World Heritage properties across five UNESCO regions and three heritage categories. Cultural properties in the Arab States have the highest proportion at 27.47%, followed by Natural properties in Africa at 22.22%.](../visualizations/final/q4_danger_by_region_category.png)

### 2. Colour Contrast Evaluation

**Tool:** [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/)

The WCAG contrast thresholds were used as accessibility reference
criteria:

- Normal text (AA): 4.5:1
- Large text (AA): 3:1
- Essential graphical objects (AA): 3:1
- Normal text (AAA): 7:1
- Large text (AAA): 4.5:1

The colour combinations were tested manually using WebAIM.
The numerical ratios below were independently calculated from
the hexadecimal colour values and rounded to two decimal places.

#### Text Contrast

| Foreground | Background | Contrast ratio | Normal text AA | Normal text AAA | Large text AA | Large text AAA |
| ---------- | ---------- | -------------: | -------------- | --------------- | ------------- | -------------- |
| #000000    | #FFFFFF    |        21.00:1 | Pass           | Pass            | Pass          | Pass           |
| #000000    | #FFFFCC    |        20.43:1 | Pass           | Pass            | Pass          | Pass           |
| #000000    | #FEE896    |        17.20:1 | Pass           | Pass            | Pass          | Pass           |
| #000000    | #FEE692    |        16.95:1 | Pass           | Pass            | Pass          | Pass           |
| #000000    | #FFF7B8    |        19.25:1 | Pass           | Pass            | Pass          | Pass           |
| #000000    | #FFF2AC    |        18.55:1 | Pass           | Pass            | Pass          | Pass           |
| #000000    | #FFF9BE    |        19.55:1 | Pass           | Pass            | Pass          | Pass           |
| #000000    | #FFF8BC    |        19.41:1 | Pass           | Pass            | Pass          | Pass           |
| #FFFFFF    | #E41D1C    |         4.68:1 | Pass           | Fail            | Pass          | Pass           |
| #FFFFFF    | #A80026    |         7.80:1 | Pass           | Pass            | Pass          | Pass           |

#### Graphical Contrast

| Foreground | Background | Contrast ratio | Graphical AA (3:1) |
| ---------- | ---------- | -------------: | ------------------ |
| #FFFFFF    | #FFFFCC    |         1.03:1 | Fail               |
| #FFFFFF    | #FEE896    |         1.22:1 | Fail               |
| #FFFFFF    | #FEE692    |         1.24:1 | Fail               |
| #FFFFFF    | #FFF7B8    |         1.09:1 | Fail               |
| #FFFFFF    | #FFF2AC    |         1.13:1 | Fail               |
| #FFFFFF    | #FFF9BE    |         1.07:1 | Fail               |
| #FFFFFF    | #FFF8BC    |         1.08:1 | Fail               |
| #FFFFFF    | #E41D1C    |         4.68:1 | Pass               |
| #FFFFFF    | #A80026    |         7.80:1 | Pass               |
| #FFFFCC    | #FD8E3C    |         2.24:1 | Fail               |
| #FD8E3C    | #800026    |         4.68:1 | Pass               |
| #FFFFCC    | #800026    |        10.50:1 | Pass               |

#### Evaluation

- All ten text colour combinations satisfy the WCAG AA
  normal text contrast threshold.
- White text against the brighter red cell fails the AAA
  normal text threshold but satisfies AA.
- White separators against light yellow cells fail the
  3:1 graphical contrast threshold.
- White separators against darker red cells satisfy the
  graphical contrast threshold.
- The representative low-to-middle colour scale comparison
  fails the 3:1 threshold.
- Small differences between neighbouring values may be
  difficult to distinguish through colour alone.

The white separators are supplementary visual guides.
Every cell contains its exact percentage, numerator and
denominator, with aligned regional and category labels.

The continuous colour scale provides an additional visual
summary rather than being the only method of communicating
numerical values.

The colour scale checks are representative comparisons and
do not establish contrast compliance across the entire gradient.

### 3. Colour Blindness Evaluation

**Tool:** [Coblis Colour Blindness Simulator](https://www.color-blindness.com/coblis-color-blindness-simulator/)

| Simulation    | Observation                                                                                                                                                                    | Result                      |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------- |
| Protanopia    | The red and yellow palette changes to olive and yellow shades. High values remain distinguishable, but lighter cells appear similar. Some text appears blurry.                 | Pass with minor limitations |
| Deuteranopia  | Higher values remain visible in darker shades. Some boundaries between light cells are difficult to distinguish. Slight text blurriness is visible.                            | Pass with minor limitations |
| Tritanopia    | The palette changes to red and pink shades. Higher values remain visually prominent, while lighter cells have limited differentiation.                                         | Pass with minor limitations |
| Achromatopsia | Higher values appear darker in greyscale. Small differences between low values are difficult to distinguish through shading alone. Numerical annotations remain interpretable. | Pass with minor limitations |

#### Evaluation

The chart uses a sequential colour palette rather than
a categorical red-green distinction.

Although colour differences change across the simulations,
the relative prominence of high and low values is preserved.

The visualization does not rely exclusively on colour because
every cell includes its exact percentage and property counts.

Some blurriness is visible in the simulated title, numerical
annotations, axis labels and explanatory footnote.
The source of this blurriness cannot be confirmed from the
screenshots alone.

The main findings remain understandable across all four
simulations, although subtle differences between light-coloured
cells are less apparent.

### 4. Alternative Text and Long Description

#### Alternative Text

Annotated heatmap comparing danger-listed World Heritage
properties across five UNESCO regions and three heritage
categories. The highest proportions are Cultural properties
in the Arab States at 27.47% and Natural properties in Africa
at 22.22%. No Mixed properties are danger-listed in the dataset.

#### Long Description

The heatmap contains five rows representing UNESCO regions
and three columns representing Cultural, Natural and Mixed
heritage categories.

A sequential colour scale ranges from 0% to 30%, with
lighter colours representing lower proportions and darker
colours representing higher proportions.

Each cell displays the percentage of danger-listed properties
and the corresponding numerator and denominator.

| Region                          | Cultural       | Natural        | Mixed        |
| ------------------------------- | -------------- | -------------- | ------------ |
| Africa                          | 4.62% (3/65)   | 22.22% (10/45) | 0.00% (0/5)  |
| Arab States                     | 27.47% (25/91) | 0.00% (0/8)    | 0.00% (0/3)  |
| Asia and the Pacific            | 1.75% (4/228)  | 2.78% (2/72)   | 0.00% (0/13) |
| Europe and North America        | 1.20% (6/500)  | 1.33% (1/75)   | 0.00% (0/13) |
| Latin America and the Caribbean | 4.67% (5/107)  | 5.00% (2/40)   | 0.00% (0/8)  |

The highest proportion is observed among Cultural properties
in the Arab States, followed by Natural properties in Africa.

No Mixed properties are listed as being in danger across
the five UNESCO regions in this dataset snapshot.

Percentages for small groups should be interpreted cautiously,
particularly the Mixed category, which contains between
3 and 13 properties per region.

A value of 0% indicates that no property in the corresponding
group is danger-listed in the dataset. It does not imply
the absence of conservation threats.

### 5. Accessibility Improvements and Final Decision

The original heatmap incorporates the following accessibility
features:

- A sequential colour palette with varying lightness.
- Black text on light backgrounds.
- White text on dark backgrounds.
- Direct numerical annotations in every cell.
- Clearly labelled rows and columns.
- A labelled percentage colour scale.
- Numerators and denominators supporting interpretation.
- Explanatory notes addressing small group sizes and zero values.

The low contrast of white separators against light cells
is acknowledged as a visual limitation.

The chart remains interpretable through the aligned row
and column labels and direct numerical annotations.

Darker cell borders could improve boundary visibility,
but the original design is retained because exact information
is available independently of colour through the numerical
annotations and accompanying long description.

**Final decision:** Retain the original visualization.

**Accessibility evaluation:** All tested text combinations
pass WCAG AA. Some graphical colour combinations fail the
3:1 reference threshold. Colour blindness simulations pass
with minor visual and readability limitations.
