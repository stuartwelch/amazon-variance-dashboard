# Amazon variance analysis in Power BI

A four-page Power BI dashboard and matching Excel model: actual results against guidance and prior year, by segment and cost line.

**[Project page](https://stuartwelch.github.io/projects/amazon-variance.html)** | **[Portfolio](https://stuartwelch.github.io/)** | **[Methodology](METHODOLOGY.md)** | **[Data sources](DATA_SOURCES.md)** | **[Verification](VERIFICATION.md)**

![Executive summary](screenshots/AMZN_Variance_summary.png)

## Summary

Over the last four reported quarters, operating income grew 37.0% to $104.4B on 15.4% sales growth. AWS earned 58% of it on 20% of sales. Technology and infrastructure was the only cost line that grew faster than sales, running $8.5B over the prior-year ratio.

| $ millions, Q4 2025 to Q3 2026 | Actual | Prior year | Variance | Variance % |
|---|---:|---:|---:|---:|
| Net sales | 797,455 | 691,330 | 106,125 | 15.4% |
| Operating expenses | 693,089 | 615,129 | (77,960) | (12.7%) |
| Operating income | 104,366 | 76,201 | 28,165 | 37.0% |
| Operating margin | 13.1% | 11.0% | 2.1 points | |

## Key findings

- **Against guidance:** Operating income finished above the top of the range in 3 of 4 quarters, and inside it in the other.
- **What drove it:** AWS sales growth added $14.0B, the largest single driver. A better North America margin added $7.0B.
- **Without special charges:** Growth was 32.7% after adding back the charges Amazon disclosed: $2.4B in Q4 2025 and $4.3B in Q3 2025.

## Download

| File | Contents |
|---|---|
| [Amazon_Variance_Dashboard.pbix](https://github.com/stuartwelch/amazon-variance-dashboard/raw/main/dashboard/Amazon_Variance_Dashboard.pbix) | Power BI dashboard (opens in the free Power BI Desktop) |
| [Amazon_Variance_Analysis_Model.xlsx](https://github.com/stuartwelch/amazon-variance-dashboard/raw/main/dashboard/Amazon_Variance_Analysis_Model.xlsx) | Excel model with live formulas |

## Dashboard pages

**Actual vs. guidance**

![Actual vs. guidance](screenshots/AMZN_Variance_guidance.png)

**What moved operating income**

![What moved operating income](screenshots/AMZN_Variance_drivers.png)

**Cost efficiency against flexed cost**

![Cost efficiency against flexed cost](screenshots/AMZN_Variance_costs.png)

## Limitations

- Guidance is a public range, not an internal budget, and companies often set it cautiously.
- The growth and margin split and the flexed cost are calculations from reported figures. Amazon does not report them.
- Prime Day fell mostly in Q2 in 2026 and entirely in Q3 in 2025, which shifts growth between those two quarters.
- Special charges cover only the items Amazon named in its releases.

## How to use the files

1. Open the `.pbix` file in Power BI Desktop, a free Windows app from Microsoft. The data is stored inside the file.
2. Use the quarter filter at the top right to see one quarter at a time.
3. In the Excel model, pick a period in the yellow cell on **Inputs**. Every sheet updates.

## About

Built by Stuart Welch. [LinkedIn](https://www.linkedin.com/in/stuartwwelch/) | [Portfolio](https://stuartwelch.github.io/)

Not affiliated with Amazon and not investment advice.
