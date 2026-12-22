# Methodology

All amounts are in $ millions unless marked. The period is Q4 2025 to Q3 2026, compared with the same quarters one year earlier.

| Measure | Formula |
|---|---|
| Prior-year variance | Actual less prior year. Costs are reversed, so a positive variance is always favorable. |
| Guidance variance | Actual less the midpoint of the published range |
| Growth effect | (Actual sales - prior-year sales) x prior-year margin, by segment and quarter |
| Margin effect | (Actual margin - prior-year margin) x actual sales, by segment and quarter |
| Flexed cost | Prior-year cost as a share of sales x actual sales |
| Efficiency variance | Flexed cost less actual cost |

The growth and margin effects are calculated for each segment and quarter, then added. Together they equal the full change in operating income.

## Power BI model

A Quarters table filters the Income, Segments and Guidance tables. Measures are written in DAX. The headline at the top of each page is a measure, so it updates with the filter.

## Special charges

Adjusted operating income appears in the Excel model. It adds back the items Amazon named in its releases: $1.1B in tax and lawsuit settlements, $730M in severance and $610M in impairments in Q4 2025, and a $2.5B FTC settlement and $1.8B in severance in Q3 2025.
