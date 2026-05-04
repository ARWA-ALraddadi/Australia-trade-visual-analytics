# Data Preparation — Australia International Trade Dataset

## Source
**Australian Bureau of Statistics (ABS)**
- Dataset: Australia International Trade
- Period: 1988–2021 (33 years)
- Unit: Millions AUD
- Scope: 10 main categories, 67 subcategories

---

## Raw Data Challenges

| Challenge | Description | Solution |
|---|---|---|
| Scale variation | Values range from hundreds to millions across categories | Percentage normalization |
| Mixed granularity | Main categories vs subcategories have different aggregation levels | Separate ratio and change sheets |
| Baseline comparison | Need consistent starting point for growth analysis | Set 1988 = 100% baseline |
| Dual dimensions | Both import AND export need tracking simultaneously | Separate columns per trade type |

---

## Derived Sheets Created

### Sheet 1: Statistical Ratio (Ratios|statistical|pattern)

**Purpose:** Show each category's percentage share of total trade per year

**Formula:**
```
Percentage(i-import) = sub-total(i-import) / total(import)  × 100
Percentage(i-export) = sub-total(i-export) / total(export)  × 100
```

**Validation:** Sum of all category percentages must equal 100% for each year

**Use in Tableau:** Line charts overlaid on bar charts to show ratio trends

---

### Sheet 2: Analytical Change (Changes|analytical|pattern)

**Purpose:** Track year-over-year growth rate per category

**Formula:**
```
Ratio_Change(t) = d(t) / d(t-1)

where:
  t = year (1988, 1989, ..., 2021)
  d(t) = trade value at year t
  d(t-1) = trade value at previous year
  1988 baseline = 100%
```

**Interpretation:**
- Value > 100% = growth from previous year
- Value < 100% = decline from previous year
- Value = 100% = no change

---

## Tableau Data Model

```
ABS_Trade_Data
├── Year (1988–2021)
├── Trade_Type (Import / Export)
├── Category_Code (0–9)
├── Category_Name
├── Subcategory_Code
├── Subcategory_Name
├── Value_AUD_Millions
├── Ratio_Pct          [derived]
└── Change_Rate_Pct    [derived]
```

---

## Data Quality Notes

- No missing values in main category totals
- Subcategory data occasionally sparse for early years (1988–1992)
- 2020 values reflect COVID-19 disruption — treated as valid data, not outliers
- Currency: All values in nominal AUD millions (not inflation-adjusted)
