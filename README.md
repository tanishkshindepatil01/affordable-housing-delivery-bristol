# Affordable Housing Delivery Around Bristol

An independent portfolio project by Tanishk Shinde. It follows affordable housing delivery through Homes England programmes in Bristol, Bath and North East Somerset, North Somerset, and South Gloucestershire across 2024/25 and 2025/26. It does not cover all local housebuilding and was not commissioned by Homes England.

## Main finding

Affordable completions rose **19.7%** (695 to 832), while social-rent completions fell **26.9%** (316 to 231). North Somerset accounted for 92 of the 137 net additional affordable completions. In 2025/26, tenure was still to be confirmed for 1,145 of 1,262 affordable starts (90.7%).

## Project files

| File | What it shows |
| --- | --- |
| [Case study PDF](affordable-housing-delivery-case-study.pdf) | Three pages on the findings, Excel analysis, and reporting checks. |
| [Excel workbook](Housing_Tracker.xlsx) | The dashboard, pivot table, eight council-year delivery records, and separate housing-register snapshots. |
| [Delivery Overview](delivery-overview.jpg) | The 2025/26 KPIs, year-on-year comparison, and council chart. |
| [Data Quality & Exceptions](data-quality-and-exceptions.jpg) | The council breakdown, tenure flags, duplicate check, and source notes. |

![Power BI Delivery Overview for 2025/26](delivery-overview.jpg)

## Method and scope

- Matched delivery and housing-register records by council code and March year-end. Used Excel lookups, `SUMIFS`, and a pivot table to check and compare delivery totals.
- Calculated social-rent share as total social-rent completions divided by total affordable completions, not an average of council shares.
- Used a Power BI rule to highlight councils where at least 80% of affordable starts had tenure to be confirmed. The flag denotes uncertainty, not a performance rating. The duplicate council-year check returned zero.
- Treated housing-register counts as 31 March snapshots, not as delivery totals or a direct measure of unmet need. MHCLG imputed North Somerset's 2026 figure of 2,479.

## Public sources

- [Homes England housing statistics, June 2026](https://www.gov.uk/government/statistics/housing-statistics-1-april-2025-to-31-march-2026), Tables 2a and 2b.
- [MHCLG Live Table 600](https://www.gov.uk/government/statistical-data-sets/live-tables-on-rents-lettings-and-tenancies), households on local authority housing registers.
