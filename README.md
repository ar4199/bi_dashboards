# OPEC Crude Oil Production Dashboard (Tableau)

<img width="3218" height="1444" alt="Dashboard 1" src="https://github.com/user-attachments/assets/a3b1cc3d-8e32-4993-9082-00de9930e58d" />

## Live Dashboard
🔗 [View on Tableau Public](https://public.tableau.com/app/profile/abdul.rahim1015/viz/OPECProductionData1973-2017/Dashboard1)

## Overview
Interactive Tableau dashboard analyzing monthly crude oil production (1973–2017) across the 14 OPEC member countries.

## What's in the dashboard
- **Total Crude Oil Production Over the Years** — OPEC-wide production trend, year by year.
- **Total Production by Country, 1973–2017** — cumulative production by country across the full period.
- **Country Production** — per-country production trends over time, filterable by country.

## Data
- Source: OPEC monthly crude oil production dataset (Kaggle), 1973–2018, 548 monthly records across 13 OPEC member countries plus a pre-computed "Total OPEC" aggregate column.
- 2018 was excluded from the analysis — it was a partial year in the source data and would have understated that year relative to others.
- "Total OPEC" is the sum of the 13 member countries and was excluded from country-level breakdowns to avoid double-counting production; it's only meaningful as a standalone OPEC-wide trend line.

## Data preparation
- Source data was wide-format (one column per country). Pivoted to long format (`Month`, `Country`, `Production`) so country could be used as a real dimension rather than relying on Tableau's Measure Names as a workaround.
- One fully-null row in the source CSV was filtered out before analysis.
- Country names were cleaned with a calculated field (`SPLIT([Country], ", ", 2)`) to strip the "Crude Oil Production, " prefix left over from the pivot.

## Notable patterns
- Production drops sharply through the early 1980s, broadly consistent with the global oil glut and the Iran–Iraq war (1980–88), before recovering through the late 1980s and 1990s.
- Saudi Arabia is the dominant producer across the full period, consistently ahead of the next-largest producers (Iran, Iraq) by a wide margin.

## Tools
Tableau Public · calculated fields · dashboard filters
