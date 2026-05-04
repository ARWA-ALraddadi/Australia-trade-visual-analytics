# 📊 Australia International Trade — Visual Analytics

## Project Overview

A comprehensive **visual analytics study** of Australia's international trade data spanning **33 years (1988–2021)**, using **Tableau** to uncover trends, change points, and actionable insights across 10 main trade categories and 67 subcategories.

**Data Source:** Australian Bureau of Statistics (ABS) — Australia International Trade Dataset
**Measurement Unit:** Millions AUD
**Tools Used:** Tableau, Statistical Analysis, Time Series Visualization

---

## Key Findings

| # | Insight |
|---|---|
| 1 | **2003** was the peak year for imports; **2014** was the peak year for exports |
| 2 | **Machinery & Transport Equipment** is the dominant import/export category |
| 3 | **Animal & Vegetable Oils** is the least traded category |
| 4 | **Mineral Fuels & Lubricants** recorded the highest growth rate — **150%** over the period |
| 5 | Since **2016**, exports have consistently outpaced imports with a widening gap |
| 6 | A clear **COVID-19 impact** is visible in 2020 — both imports and exports declined |

---

## Trade Categories Analyzed

| Code | Category |
|---|---|
| 0 | Food and Live Animals |
| 1 | Beverages and Tobacco |
| 2 | Crude Materials, Inedible, Except Fuels |
| 3 | Mineral Fuels, Lubricants and Related Materials |
| 4 | Animal and Vegetable Oils, Fats and Waxes |
| 5 | Chemicals and Related Products |
| 6 | Manufactured Goods Classified by Material |
| 7 | Machinery and Transport Equipment |
| 8 | Miscellaneous Manufactured Articles |
| 9 | Commodities and Transactions Not Classified Elsewhere |

---

## Analytical Framework

### Pattern 1 — Statistical Ratio Sheet
Calculates the **percentage share** of each category in total import/export per year:

```
Percentage(i-import) = sub-total(i-import) / total(import)
Percentage(i-export) = sub-total(i-export) / total(export)
```
Where total of all percentages = 100% for each year.

### Pattern 2 — Analytical Change Sheet
Tracks **year-over-year growth rate** for each category, using 1988 as the baseline (100%):

```
Ratio_Change(t) = d(t) / d(t-1)
```
Where `d(t)` is the trade value at time `t`.

---

## Visualizations Built

### 1. Time Series — Total Import & Export (Figure 1)
- Dual-line chart showing 33-year import/export trends
- Peak import: 2003 | Peak export: 2014
- COVID-19 dip clearly visible in 2020

### 2. Analytical Pattern — Total Change (Figure 2)
- Frequency polygon showing year-over-year change rates
- Highlights major inflection points across the full dataset

### 3. Statistical Pattern — All 10 Categories (Figure 3)
- Combined bar + line + polygon visualization
- Shows ratio share of each category per year
- Top export categories: Crude Materials (2), Commodities (9)
- Top import categories: Chemicals (5), Machinery (7), Misc. Manufactured (8)

### 4. Analytical Pattern — All 10 Categories (Figure 4)
- Time series comparison across all categories
- Confirms 2003 import peak and 2014 export peak affect all categories
- Category 9 (Commodities) least affected by macro changes

### 5. Category Deep Dive — Category 0: Food & Live Animals
- 30-year subcategory breakdown across 10 subcategories
- Top exports: Live Animals, Meat, Cereals
- Top imports: Dairy, Fish, Vegetables, Sugar, Coffee

### 6. Category Deep Dive — Category 4: Animal & Vegetable Oils
- Exports led imports from 1988–2004
- Imports overtook exports from 2005–2021
- Strong oscillation pattern linked to global commodity price volatility

### 7. Interactive Dashboard (Figure 7)
- Combined Time Series + Analytical Pattern + Category 0 subcategory breakdown
- Enables side-by-side comparison of import vs export performance
- Supports drill-down into specific subcategories

### 8. Visual Storyboard — 5 Story Points (Figures 8–12)
- Story 1: Total import & export trends
- Story 2: Total change rate over time
- Story 3: Statistical pattern across all categories
- Story 4: Analytical pattern across all categories
- Story 5: Category 0 subcategory deep dive

---

## Methodology

**Data Preparation:**
- Normalized units across categories (hundreds to millions AUD)
- Created two derived sheets: Statistical Ratio and Analytical Change
- Handled scale differences using percentage normalization

**Visualization Techniques:**
- Time Series with dual-line encoding (color = import/export)
- Frequency polygons for distribution analysis
- Multi-row dashboards for cross-category comparison
- Interactive filters for category/subcategory drill-down
- Storyboard narrative for executive-level communication

**Design Principles:**
- Color consistency: Blue = Export, Orange = Import
- Axis scaling tailored per category to handle magnitude differences
- Trend lines and annotations for key change points
- Labeling strategy: highlight peak values and anomalies

---

## Business Insights

### For Trade Policy
- Mineral Fuels growth (150%) signals Australia's rising energy export dependency
- Machinery dominance in imports suggests ongoing reliance on manufactured goods

### For Investment
- Export gap widening since 2016 — favorable trade balance improving
- Category 4 (Animal & Vegetable Oils) shift from export to import post-2005 warrants attention

### For Risk Management
- COVID-19 impact (2020) affected all categories — diversification needed
- Category 0 volatility linked to currency rates and commodity prices

---

## Files

| File | Description |
|---|---|
| `README.md` | Full project documentation and methodology |
| `data_preparation.md` | Data cleaning and transformation approach |
| `insights_summary.md` | Business insights and conclusions |

---

## Tools & Skills Demonstrated

- **Tableau** — Time Series, Interactive Charts, Dashboards, Storyboards
- **Statistical Analysis** — Ratio calculations, Change rate analysis
- **Data Visualization Best Practices** — Axis scaling, color encoding, labeling
- **Storytelling with Data** — 5-point visual storyboard for stakeholder communication
- **Large Dataset Analysis** — 33 years × 10 categories × 67 subcategories

---

## Author

**Arwa Alraddadi** — Data Analyst | MSc Data Analytics, University of Technology Sydney

[LinkedIn](https://www.linkedin.com/in/arwa-alraddadi-2736ab295) • [GitHub](https://github.com/ARWA-ALraddadi)
