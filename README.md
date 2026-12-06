# Global Country Comparison: Economy, Health, Energy & Trade (Power BI)

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811.svg)
![DAX](https://img.shields.io/badge/DAX-25%2B%20Measures-blue.svg)
![Power Query](https://img.shields.io/badge/Power%20Query-Data%20Cleaning-green.svg)

**Video Walkthrough:** [Watch Demo on Google Drive](https://drive.google.com/file/d/1mYR__azl7dSa7gGItMw7GjfXV7P8SWjp/view?usp=sharing)

**Interactive Case Study:** [View on Portfolio Website](https://mahmoud-abdelhafez1.github.io/mahmoud-portfolio/projects/power-bi-country-comparison.html)

---

## 1. Project Overview
A 6-page interactive **Power BI** report analyzing **229 countries** across economic output (`$55.64T` Total GDP), population (`6.45bn`), health & quality of life (`67.65` avg life expectancy), energy & oil reserves (`76.01M bbl/day` production), and trade & infrastructure (`$8.82T` exports/imports).

## 2. Business Problem
Analysts comparing countries across macroeconomic, demographic, and energy dimensions often struggle with messy raw CSVs containing region aggregates, missing values, and ungrouped continuous metrics. A cleaned Power BI semantic model with interactive tier slicers and country drill-down enables fast cross-country benchmarking.

## 3. Project Objectives
1. Clean and filter the raw `Country Data Comparison.csv` dataset in **Power Query** (removing aggregate/empty rows from `264` down to `229` valid countries).
2. Engineer segmentation tiers: `IncomeTier` (`High`, `Middle`, `Low Income`), `Population Category` (`Large`, `Medium`, `Small`), and `Life Expectancy Tier` (`High 75+`, `Medium 65–74`, `Low <65`).
3. Build **25+ DAX measures** (GDP rank, `% of World GDP`, `Weighted Avg Life Exp`, `Net Trade Balance`, `Trade Status`, dynamic titles) across 5 main pages + custom tooltip.

## 4. Dataset Description
- **Source File:** `data/Country Data Comparison.csv` (`229` cleaned countries × `48` columns after Power Query transformations)
- **Power BI File:** `Global_Country_Comparison.pbix` (embedded `DataModel`)

## 5. Tools & Technologies
- **Power BI Desktop** (PBIR format, Page Navigator, Bookmarks/View toggles, Azure Map, Custom Tooltip)
- **Power Query (M)** (Header promotion, trimming, deduplication, null filtering, conditional columns)
- **DAX** (Ranking, weighted averages, trade balance, dynamic titles)

## 6. Data Cleaning & Preparation
In Power Query:
- Promoted headers, trimmed country names, removed duplicates, filtered out aggregate/blank rows (`European Union`, `String`, null `GDP`), reducing `264` raw rows to **`229` distinct countries**.
- Added conditional columns for `IncomeTier`, `Population Category`, and `Life Expectancy Tier`.

## 7. Analysis Process
1. **Overview:** Global KPIs (`$55.64T` GDP, `6.45bn` Population, `$8.82T` Exports, `67.65` Avg Life Expectancy), Top Countries by Population & GDP, Exports by Income Tier, plus a `Table View / Chart View` toggle.
2. **Health & Quality of Life:** `Avg Unemployment Rate (15.13%)`, `Avg Life Expectancy (67.65)`, `Avg Fertility Rate (2.94)`, `Avg GDP Per Capita ($10.48K)`, Infant Mortality & Birth vs. Death Rate Top 10.
3. **Energy & Natural Resources:** Oil Production (`76.01M bbl/day`) vs. Consumption (`77.04M`), Oil Reserves (`1.35T`), Electricity Consumption (`14.69T kWh`) & Production (`15.96T kWh`).
4. **Trade & Infrastructure:** Azure Map of Internet Users (`702.25M`), Exports vs. Imports by Country, `Avg Public Debt % (55.90%)`, and Military Spending (`$881.25bn`).
5. **Country Details:** Single-country profile view with `Country GDP Rank`, `GDP % of World`, `Trade Status` (Surplus/Deficit), and 4 side-by-side comparison charts.

## 8. Key Findings
- **Economic Concentration:** The **United States (`$11.75T`, `21.12%` of world GDP)** and **China (`$7.3T`)** dominate global output; High-Income countries generate `$5.65T (64.09%)` of global exports.
- **Energy Balance:** Global electricity production (`15.96T kWh`) exceeds consumption (`14.69T kWh`), while global oil consumption (`77.04M bbl/day`) slightly exceeds production (`76.01M bbl/day`).
- **Health Disparities:** Low-income countries exhibit the highest infant mortality and birth rates alongside the lowest life expectancy.

## 9. Business Recommendations
- Use the `Country Details` and `IncomeTier` slicers to benchmark emerging markets against peer income groups rather than global averages.
- Track countries with persistent trade deficits and high public debt (`>55.90%` global average) for fiscal vulnerability.

## 10. Dashboard Preview

### Economic & Health Overview
![Overview](images/01_economic_health_overview.png)

### Health & Quality of Life
![Health & Quality of Life](images/02_health_quality_of_life.png)

### Energy & Natural Resources
![Energy](images/03_energy_natural_resources.png)

### Trade, Debt & Infrastructure
![Trade & Infrastructure](images/04_trade_debt_infrastructure.png)

### Country Details
![Country Details](images/05_country_details.png)

## 11. Project Structure
```text
power-bi-global-country-analysis/
├── data/
│   └── Country Data Comparison.csv
├── docs/
│   └── PowerBI_Project_Documentation.pdf
├── images/
│   ├── 01_economic_health_overview.png
│   ├── 02_health_quality_of_life.png
│   ├── 03_energy_natural_resources.png
│   ├── 04_trade_debt_infrastructure.png
│   └── 05_country_details.png
├── Global_Country_Comparison.pbix
├── .gitignore
└── README.md
```

## 12. How to Run the Project
1. Download `Global_Country_Comparison.pbix`.
2. Open it in **Power BI Desktop**.

## 13. Data Sources & Acknowledgments
- Country Data Comparison global socioeconomic dataset (DEPI Data Analytics training).
