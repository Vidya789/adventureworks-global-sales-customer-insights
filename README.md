# AdventureWorks Global Sales and Customer Insights

## Business context

AdventureWorks Cycles sells bicycles, accessories and sportswear. The business needs a clear view of sales performance, customers, products, territories and returns to support its planning.

## Business problem

The team needs an interactive report that brings these views together and helps leaders explore sales trends and areas that may need attention.

## Project objective

Analyze the AdventureWorks data with Python and PostgreSQL and present sales, customer and returns insights in an interactive Power BI report.

## Business questions

- How do orders and units sold change over time?
- Which product categories, products and territories contribute most to sales?
- How do customer groups differ in their purchasing patterns?
- Where are returns concentrated by product, category or territory?

## Data scope

The provided sales files cover 2020, 2021 and January to June 2022. The 2022 data is only a half-year, so it must be labelled as partial-year data. The assignment mentions 2019, but no 2019 sales file was provided.

## KPI definitions

- **Total orders:** distinct count of `OrderNumber`
- **Units sold:** sum of `OrderQuantity`
- **Total return units:** sum of `ReturnQuantity`
- **Unit return rate:** returned units divided by units sold for the same selected period. This is a period ratio, not a return rate for a specific sales cohort.
- **Estimated revenue:** order quantity multiplied by product list price
- **Estimated gross profit:** order quantity multiplied by the difference between product list price and product cost

Revenue and gross profit are estimates because the sales files do not include actual transaction prices or discounts. The data does not state a currency, so a currency symbol will not be used until it is confirmed.

## Tools

- Python for data checks, preparation and analysis
- PostgreSQL and pgAdmin for data storage and SQL queries
- Power BI for the interactive report
- Git and GitHub for version control and project presentation

## Power BI report

The report contains four pages.

| Page | Purpose |
|---|---|
| Sales Overview | Review estimated revenue, estimated gross profit, margin, orders and units sold. Explore monthly trends and breakdowns by category and country. |
| Revenue Explorer | Explore estimated revenue through a decomposition tree by occupation, product category and country. |
| Customer Insights | Explore customer characteristics associated with higher or lower estimated revenue using Key Influencers and Top Segments. |
| Returns Insights | Review returned units by year, category and country, with a country-by-category heatmap. |

Key Influencers identifies associations in the data. Its results do not establish cause. Returns are analyzed separately from sales because the returns data has no order number or customer key.

### Key measures

- **Estimated revenue** uses order quantity and product list price.
- **Estimated gross profit** uses order quantity and the difference between list price and product cost.
- **Estimated gross margin** is estimated gross profit divided by estimated revenue.
- **Total orders** counts distinct order numbers.
- **Returned units** sums return quantity.

### Example DAX measure

```dax
Total Orders = DISTINCTCOUNTNOBLANK(fact_sales[order_number])
```

## Report screenshots

![Sales Overview](Images/sales-overview.png)

<details>
<summary>View the other report pages</summary>

### Revenue Explorer

![Revenue Explorer](Images/revenue-explorer.png)

### Customer Insights

![Customer Insights: Key Influencers](Images/customer-insights-key-influencers.png)

![Customer Insights: Top Segments](Images/customer-insights-top-segments.png)

### Returns Insights

![Returns Insights](Images/returns-insights.png)

</details>

## Key findings

- Bikes generated the most estimated revenue, while Accessories had the most units sold.
- Professional customers had the highest estimated revenue among the occupations analyzed.
- Accessories accounted for the most returned units. Return counts alone do not measure the likelihood of a return.
- January to June 2022 had higher estimated revenue than the same months in 2021. The analysis does not establish why.

## Suggested follow-up

- Review returns alongside units sold by category and territory to identify areas worth investigating.
- Check why Components has catalog products but no recorded sales before drawing conclusions about demand.

## Validation

<details>
<summary>View detailed validation and analysis</summary>

### Python and PostgreSQL reconciliation

Loaded and checked the project tables in PostgreSQL 16.

| Measure | Python | PostgreSQL | Match |
|---|---:|---:|:---:|
| Sales rows | 56,046 | 56,046 | Yes |
| Distinct orders | 25,164 | 25,164 | Yes |
| Units sold | 84,174 | 84,174 | Yes |
| Estimated list-price revenue | 24,914,583.66* | 24,914,583.66 | Yes |
| Estimated gross profit | 10,457,763.26* | 10,457,763.26 | Yes |
| Unmatched product, customer, territory, and calendar rows | 0 | 0 | Yes |

\*Python totals are rounded to two decimal places per sales line to match the PostgreSQL amounts.

The sales period runs from 2020-01-01 to 2022-06-30. 2022 is a partial year. Revenue and gross profit are estimates based on list price and product cost.

### Comparable-period analysis: January–June

| Measure | Jan–Jun 2021 | Jan–Jun 2022 | Change |
|---|---:|---:|---:|
| Order lines | 5,634 | 29,481 | +423.3% |
| Distinct orders | 3,087 | 11,839 | +283.5% |
| Units sold | 8,008 | 45,314 | +465.9% |
| Estimated revenue | 3,554,942.37 | 9,185,447.29 | +158.4% |
| Estimated gross profit | 1,506,921.53 | 3,889,054.30 | +158.1% |

Python and PostgreSQL produced matching results. These figures describe a large increase in the dataset; the analysis does not establish its cause. Revenue and gross profit are estimates based on list price and product cost. The source does not specify a currency.

### Monthly sales pattern

Python and PostgreSQL produced matching results for all 12 monthly comparisons. From January through June, every month in 2022 had more order lines, distinct orders, units sold, estimated revenue, and estimated gross profit than the corresponding month in 2021.

Monthly order lines ranged from 847 to 988 in 2021, compared with 4,384 to 5,430 in 2022. This describes the dataset; the analysis does not establish why the figures increased.

## Product Category Analysis

### Business question

Which product categories contribute most to sales, and are there catalog categories with no recorded sales?

### Results

| Category | Products in catalog | Products with sales | Order lines | Distinct orders | Units sold | Estimated revenue | Estimated gross profit |
|---|---:|---:|---:|---:|---:|---:|---:|
| Accessories | 29 | 22 | 33,607 | 16,983 | 57,809 | 906,656.58 | 569,806.81 |
| Bikes | 97 | 88 | 13,929 | 13,929 | 13,929 | 23,642,500.06 | 9,726,169.08 |
| Clothing | 35 | 20 | 8,510 | 6,976 | 12,436 | 365,427.02 | 161,787.37 |
| Components | 132 | 0 | 0 | 0 | 0 | 0.00 | 0.00 |

### Findings

- Bikes account for most of the estimated revenue and estimated gross profit in the sales data.
- Accessories have the highest number of units sold.
- Components has 132 products in the catalog but no recorded sales rows in this dataset. This should be checked against the source data and assignment requirements before drawing conclusions.

### Notes

- Sales rows represent order lines. Distinct orders are counted using `OrderNumber`.
- A single order may contain products from multiple categories, so category-level distinct order counts can overlap.
- Revenue and gross profit are estimates calculated from the available list price and cost fields. The dataset does not state a currency or provide actual transaction prices or discounts.
- The category totals were calculated in Python and checked against PostgreSQL. They match.

## Sales by Territory

### Business question

Which countries and regions have the highest sales in this dataset?

### Results

| Continent | Country | Region | Order lines | Distinct orders | Units sold | Estimated revenue | Estimated gross profit |
|---|---|---|---:|---:|---:|---:|---:|
| Pacific | Australia | Australia | 12,409 | 6,060 | 17,951 | 7,416,455.01 | 3,077,034.14 |
| North America | United States | Southwest | 11,463 | 4,992 | 17,191 | 4,822,794.68 | 2,040,353.43 |
| North America | United States | Northwest | 8,267 | 3,675 | 12,513 | 3,095,074.30 | 1,314,757.90 |
| Europe | United Kingdom | United Kingdom | 6,423 | 2,771 | 9,694 | 2,902,561.58 | 1,214,780.57 |
| Europe | Germany | Germany | 5,289 | 2,294 | 7,950 | 2,524,679.60 | 1,054,191.01 |
| Europe | France | France | 5,239 | 2,315 | 7,862 | 2,362,642.77 | 989,351.08 |
| North America | Canada | Canada | 6,875 | 3,024 | 10,894 | 1,769,245.47 | 757,849.77 |
| North America | United States | Southeast | 34 | 14 | 49 | 11,585.63 | 5,133.29 |
| North America | United States | Northeast | 27 | 10 | 40 | 6,401.56 | 2,874.61 |
| North America | United States | Central | 20 | 9 | 30 | 3,143.06 | 1,437.46 |

### Initial observation

Australia has the highest estimated revenue among the listed territory groups. The United States Southwest and Northwest also contribute substantial estimated revenue. The Southeast, Northeast and Central regions have very few recorded sales rows in this dataset. These results describe the available data; they do not explain why territory sales differ.

### Notes

- Order rows are counted as order lines. Orders are counted using distinct `order_number`.
- Revenue and gross profit are estimates based on the available list price and cost fields. The dataset does not state a currency or provide actual transaction prices or discounts.

Territory totals were calculated in both Python and PostgreSQL and matched; all sales rows matched a product and a territory.

## Returns Data Coverage

### Business question

What period does the returns data cover, and how many return records and units does it contain?

| Return year | Return records | Returned units | Distinct products returned |
|---|---:|---:|---:|
| 2020 | 85 | 86 | 34 |
| 2021 | 764 | 770 | 96 |
| 2022 | 960 | 972 | 97 |

The returns data covers 18 January 2020 to 30 June 2022. The 2022 figures cover January to June only. The 2020 figures begin on 18 January.

Returns has no order number or customer key. It is analyzed as a separate fact table, so these results do not show customer return rates or link returns to individual sales orders.
The returns category results were calculated in both Python and PostgreSQL and matched.

## Sales by Customer Occupation

### Business question

Which customer occupations contribute most to sales?

| Occupation | Customers with sales | Order lines | Distinct orders | Units sold | Estimated revenue | Estimated gross profit |
|---|---:|---:|---:|---:|---:|---:|
| Professional | 5,219 | 17,756 | 7,925 | 26,622 | 8,466,166.88 | 3,571,381.58 |
| Skilled Manual | 4,264 | 13,140 | 5,954 | 19,781 | 5,371,044.30 | 2,248,391.27 |
| Management | 2,909 | 9,791 | 4,379 | 14,688 | 4,624,925.31 | 1,953,696.73 |
| Clerical | 2,749 | 8,850 | 3,972 | 13,090 | 3,988,370.19 | 1,655,794.52 |
| Manual | 2,275 | 6,509 | 2,934 | 9,993 | 2,464,076.98 | 1,028,499.16 |

Professional customers have the highest estimated revenue and gross profit in this analysis. The results are aggregated by occupation and do not include customer names or email addresses.

Revenue and gross profit are estimates based on list price and cost. The dataset does not specify a currency or provide actual transaction prices or discounts. The occupation results were calculated in Python and PostgreSQL and matched.
![Estimated revenue by customer occupation](screenshots/sales_by_occupation.png)

## Sales by Product Subcategory

### Business question

Which product subcategories contribute most to sales?

| Category | Subcategory | Products in catalog | Products with sales | Estimated revenue | Estimated gross profit |
|---|---|---:|---:|---:|---:|
| Bikes | Road Bikes | 43 | 38 | 11,287,183.77 | 4,368,350.76 |
| Bikes | Mountain Bikes | 32 | 28 | 8,583,751.63 | 3,930,658.03 |
| Bikes | Touring Bikes | 22 | 22 | 3,771,564.66 | 1,427,160.29 |
| Accessories | Tires and Tubes | 11 | 11 | 380,826.68 | 238,426.55 |

Road Bikes have the highest estimated revenue among the subcategories. All 14 Components subcategories have zero recorded sales in this dataset. This should be checked against the source data before drawing business conclusions.

The selected subcategory results calculated in Python match the PostgreSQL results shown. Revenue and gross profit are estimates based on list price and cost; the dataset does not specify a currency or provide actual transaction prices or discounts.
![Top 10 product subcategories by estimated revenue](screenshots/top10_subcategories_by_revenue.png)

## Returns by Territory

### Business question

Which territories have the most returned units?

| Continent | Country | Region | Return records | Returned units | Products returned |
|---|---|---|---:|---:|---:|
| Pacific | Australia | Australia | 400 | 404 | 96 |
| North America | United States | Southwest | 354 | 362 | 82 |
| North America | United States | Northwest | 269 | 270 | 77 |
| North America | Canada | Canada | 234 | 238 | 60 |
| Europe | United Kingdom | United Kingdom | 204 | 204 | 69 |
| Europe | France | France | 186 | 186 | 67 |
| Europe | Germany | Germany | 161 | 163 | 66 |
| North America | United States | Southeast | 1 | 1 | 1 |
| North America | United States | Northeast | 0 | 0 | 0 |
| North America | United States | Central | 0 | 0 | 0 |

Australia has the most recorded returned units in this dataset. Python and PostgreSQL territory totals matched, and all return rows matched a territory.

Product counts are per territory; a product may be returned in more than one territory, so those counts should not be added together. Returns are not linked to individual sales orders or customers.

</details>
## Python Analysis

[Open the AdventureWorks Python notebook](notebooks/adventureworks_analysis.ipynb)

The notebook covers data validation, sales analysis, customer analysis
and returns analysis.

Raw data is excluded. To run locally, place the authorized datasets
in the expected data folders and set the working directory to
`notebooks/`.
