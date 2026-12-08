# Customer Acquisition Cost (CAC) Analysis

An analysis of **25,000 e-commerce customers** covering who the customers are, where they come from and what they cost to acquire. The project looks at customer volume and average acquisition cost (CAC) by segment, age group, country, region, state and gender, and ends with practical recommendations and a client-ready report.

## Overview

| Item | Detail |
|---|---|
| Dataset | E-Commerce Customer Master (25,000 customer records) |
| Coverage | 7 countries, 5 regions, 10 US states, 4 customer segments, 4 age groups, 3 gender groups |
| Overall average CAC | 42.16 (currency not stated in the source data) |
| Data quality | 0 duplicate customers (name, city, age) and 0 duplicate customer IDs |
| Goal | Understand customer mix and acquisition cost, and decide where to focus acquisition effort |
| Deliverables | 5-page PDF report and 5 presentation-ready charts |

## Key Findings

| # | Finding | Evidence |
|---|---|---|
| 1 | **The customer base is concentrated** | Consumer is 54.6% of customers, the USA 59.7%, and the South region 32.0% |
| 2 | **Acquisition cost is almost identical everywhere** | All 23 segment, country, region, age and gender averages are within -2.1% to +1.9% of the overall 42.16 |
| 3 | **US spend follows customer volume** | Pennsylvania has the highest spend (68,136) because it has the most customers (1,632); its CAC (41.75) is below average |
| 4 | **Millennials and Gen X dominate** | 28.2% and 27.9% of customers (56.1% together); Gen Z is smallest at 17.7% but not costlier (CAC 42.31) |
| 5 | **CAC alone cannot guide investment** | With such flat CAC, segment and market choices should depend on customer value (revenue, repeat purchases), which the dataset does not contain |

## Visual Highlights

### Customers by segment
![Customers by segment](charts/chart1_customers_by_segment.png)

### Customers by age group
![Customers by age group](charts/chart2_customers_by_age_group.png)

### Customers by country and region
![Customers by country and region](charts/chart3_customers_by_country_and_region.png)

### Top 10 US states by acquisition spend
![Top 10 states by spend](charts/chart4_top_10_states_by_spend.png)

### CAC difference from the overall average
![CAC difference from average](charts/chart5_cac_difference_from_average.png)

## Detailed Results

<details>
<summary><b>Segment</b></summary>

| Segment | Customers | Share | Average CAC |
|---|---|---|---|
| Consumer | 13,638 | 54.6% | 42.26 |
| Premium | 6,301 | 25.2% | 41.94 |
| VIP | 2,542 | 10.2% | 41.93 |
| Business | 2,519 | 10.1% | 42.38 |

</details>

<details>
<summary><b>Age group</b></summary>

| Age group | Customers | Share | Average CAC |
|---|---|---|---|
| Gen Z (18-27) | 4,423 | 17.7% | 42.31 |
| Millennials (28-43) | 7,040 | 28.2% | 41.90 |
| Gen X (44-59) | 6,985 | 27.9% | 42.32 |
| Seniors (60+) | 6,552 | 26.2% | 42.17 |

</details>

<details>
<summary><b>Country</b></summary>

| Country | Customers | Share | Average CAC |
|---|---|---|---|
| USA | 14,925 | 59.7% | 42.09 |
| UK | 3,701 | 14.8% | 42.27 |
| Germany | 2,046 | 8.2% | 42.22 |
| Canada | 1,279 | 5.1% | 42.61 |
| Australia | 1,233 | 4.9% | 42.97 |
| India | 1,041 | 4.2% | 41.83 |
| UAE | 775 | 3.1% | 41.28 |

</details>

<details>
<summary><b>Region</b></summary>

| Region | Customers | Share | Average CAC |
|---|---|---|---|
| South | 7,996 | 32.0% | 42.23 |
| Central | 5,358 | 21.4% | 42.17 |
| West | 4,750 | 19.0% | 42.14 |
| East | 3,874 | 15.5% | 41.82 |
| North | 3,022 | 12.1% | 42.40 |

</details>

<details>
<summary><b>Top 10 US states by acquisition spend</b></summary>

| Rank | State | Total spend | Customers | Average CAC |
|---|---|---|---|---|
| 1 | Pennsylvania | 68,136.36 | 1,632 | 41.75 |
| 2 | Georgia | 64,516.02 | 1,530 | 42.17 |
| 3 | California | 64,222.10 | 1,530 | 41.98 |
| 4 | New York | 63,408.82 | 1,517 | 41.80 |
| 5 | Michigan | 62,572.81 | 1,483 | 42.19 |
| 6 | Texas | 62,352.96 | 1,463 | 42.62 |
| 7 | North Carolina | 61,851.56 | 1,434 | 43.13 |
| 8 | Ohio | 61,521.59 | 1,496 | 41.12 |
| 9 | Illinois | 61,306.86 | 1,439 | 42.60 |
| 10 | Florida | 58,242.69 | 1,401 | 41.57 |

The customers of these 10 states add up to 14,925, which equals the USA total, so they cover all US customers in the data.

</details>

<details>
<summary><b>Gender</b></summary>

| Gender | Customers | Share | Average CAC |
|---|---|---|---|
| Female | 12,048 | 48.2% | 42.00 |
| Male | 11,976 | 47.9% | 42.38 |
| Non-Binary | 976 | 3.9% | 41.41 |

Within the Non-Binary group, VIP (95 customers, CAC 44.67) and Business (90 customers, CAC 38.82) differ from average by +6% and -8%, but the samples are too small to draw conclusions.

</details>

## Recommendations

| # | Action | Reason | Priority |
|---|---|---|---|
| 1 | Add revenue, repeat-purchase and acquisition-channel data to the customer master | CAC is flat across groups, so only customer value can show which segments and markets are most profitable | High |
| 2 | Protect the core: monitor CAC and customer quality monthly for Consumer and the USA | Consumer is 54.6% and the USA 59.7% of customers | High |
| 3 | Run a small pilot to grow Gen Z | Smallest group (17.7%) with CAC close to average (42.31) | Medium |
| 4 | Pilot growth in low-CAC markets (UAE 41.28, India 41.83) | Lowest CAC, but small volumes (775 and 1,041 customers), so test before scaling | Medium |
| 5 | Review channel mix in higher-CAC areas (Australia 42.97, Canada 42.61, North Carolina 43.13) | Small premium over average; check whether channel mix explains it | Low |
| 6 | Set one clear definition for "high-cost" VIP and Business customers and track it | The source report gives two conflicting counts (see data notes) | Medium |
| 7 | Record the acquisition date for each customer | Trends and seasonality cannot be measured without a time field | Medium |

## Data Quality Notes

- **Elevated-cost customers.** The source report is inconsistent: its summary shows 556 elevated-cost customers (Business only), while its text states 1,092 (562 Business and 530 VIP). The mean-plus-one-SD threshold is 64.39 and the IQR rule finds no outliers. These figures were left out of the report until they are reconciled.
- **Currency and units.** CAC is shown as given in the source; the currency is not stated. Total spend (about 1.05M) is an estimate (customers x average CAC).
- **Duplicates.** No exact duplicates by name, city and age, and no duplicate customer IDs (25,000 of 25,000 rows clean).
- **Excluded chart.** The duplicate-audit chart in the source showed only zeros, so it was not reproduced.

## Methodology

1. **Data source:** aggregated results from the E-Commerce Customer Master executive report (25,000 records).
2. **Validation:** group totals were checked against 25,000 customers for segment, country, region, age group and gender. All totals match.
3. **Analysis:** customer volume, share and average CAC by segment, age group, country, region, state and gender; estimated spend by state; comparison of each group's CAC with the overall average.
4. **Visualisation:** five presentation-ready charts with insight-style titles.
5. **Reporting:** a 5-page PDF report with executive summary, recommendations and data notes.

## Reports

| Report | Pages | Link |
|---|---|---|
[Customer_Acquisition_CAC_Analysis_Report.pdf](https://github.com/user-attachments/files/36060313/Customer_Acquisition_CAC_Analysis_Report.pdf)
## Repository Structure

```
customer-acquisition-cac-analysis/
├── README.md
├── reports/
│   └── Customer_Acquisition_CAC_Analysis_Report.pdf
└── charts/
    ├── chart1_customers_by_segment.png
    ├── chart2_customers_by_age_group.png
    ├── chart3_customers_by_country_and_region.png
    ├── chart4_top_10_states_by_spend.png
    └── chart5_cac_difference_from_average.png
```

## Limitations

- **No customer value data.** Without revenue, repeat purchases or channel information, return on acquisition spend cannot be measured.
- **No time dimension.** Trends and seasonality cannot be assessed.
- **Small differences.** Group differences are under 2.5% and were not tested for statistical significance.
- **Estimated spend.** Total spend is calculated from customers and average CAC, not taken from a spend field.

## Next Steps

- Reconcile the elevated-cost customer figures with the data owner.
- Add revenue, channel and date fields, then rebuild the analysis around customer value and payback period.
- Run the Gen Z and low-CAC market pilots and compare results.

## Tools Used

Python,  Sql , matplotlib, ReportLab  , numpy , pandas , seaborn 

## Author

**[Muhammad Hamza]**
Aspiring Data Analyst
[Email](muhammadhamza47301@gmail.com)
