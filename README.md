# NovaRetail – Retail Sales and Profitability Analysis

**Tools:** Microsoft Excel | **Period:** January 2024 – December 2025

## Project overview

This end-to-end Excel project analyses the sales performance of NovaRetail, a fictional Polish omnichannel retailer. The objective is to help management understand revenue, profitability, sales target achievement, product performance, customer purchasing behaviour and monthly trends.

The project uses a **synthetic dataset** created for analytical practice. It does not contain real customer or company information.

## Dashboard preview

![NovaRetail sales dashboard](images/dashboard.png)

## Business questions

- Which stores generate the most revenue and gross profit?
- Which stores achieve their sales targets?
- Which products and categories are most profitable?
- How do customer segments and purchasing patterns contribute to revenue?
- How do revenue and gross profit change over time?
- Do independently calculated revenues agree with recorded sales?

## Dataset

[Download the raw dataset](data/NovaRetail_Raw_Dataset.xlsx)

| Table | Records |
| --- | ---: |
| Raw sales order lines | 9,436 |
| Cleaned sales order lines | 9,379 |
| Products | 100 |
| Customers | 1,450 |
| Stores and online channel | 6 |
| Monthly store targets | 144 |
| Monthly finance control records | 144 |

One order can contain multiple order lines. Completed orders are counted by unique order ID, not by the number of sales rows.

## Methodology

1. **Data cleaning:** Removed 57 duplicate order lines, handled missing values, converted text-formatted prices to numeric values and cleaned inconsistent text. Retained a data quality log.
2. **Data transformation:** Combined sales information with product, customer and store attributes using lookup functions. Created date fields and calculated gross sales, discounts, net revenue, cost, gross profit and margin.
3. **Data validation:** Recalculated net revenue independently and compared it with recorded net sales at order-line level.
4. **Business analysis:** Calculated KPIs and analysed stores, products, categories, customers, targets and monthly sales trends using formulas and PivotTables.
5. **Dashboard:** Built KPI cards, PivotCharts and slicers for store, category and year, with a separate monthly trends analysis.

### Excel skills demonstrated

- Excel tables and structured references
- XLOOKUP, VLOOKUP, INDEX/MATCH
- SUMIFS, IF, IFS, IFERROR and ROUND
- FILTER, UNIQUE, SORT, TAKE and RANK.EQ
- Date functions and conditional formatting
- PivotTables, PivotCharts, GETPIVOTDATA and slicers

## Business KPIs

These figures describe the full dataset, without slicer filters.

| Metric | Value |
| --- | ---: |
| Gross sales | PLN 2,721,604.39 |
| Net revenue | PLN 2,551,058.75 |
| Gross profit | PLN 860,044.45 |
| Gross profit margin | 33.71% |
| Completed orders | 6,006 |
| Purchasing customers | 1,410 |
| Units sold | 12,423 |
| Average order value | PLN 424.75 |
| Total revenue target | PLN 2,607,900.00 |
| Target achievement | 97.82% |

Revenue and cost calculations include completed sales only. Gross profit is net revenue less merchandise cost; it does not include operating expenses. Gross profit margin is total gross profit divided by total net revenue.

## Key findings and recommendations

- **Online sales:** NovaRetail Online generated PLN 735,648 in net revenue and PLN 253,950 in gross profit, making it the largest revenue and gross profit contributor. However, it achieved only 95.07% of its revenue target. Management should investigate the target shortfall and test profitable ways to increase conversion or order value.
- **Store targets:** Wrocław West (102.00%) and Poznań North (101.66%) exceeded their sales targets. Their performance deserves further investigation to identify practices that might transfer to other stores.
- **Product categories:** Electronics delivered PLN 1.03 million in net revenue and a 37.96% gross profit margin, the highest among the five categories. Home Appliances was the second-largest category by both revenue and gross profit.
- **Product profitability:** Vela Tablet Plus led both revenue and gross profit. Boreal Vacuum Cleaner Plus generated comparatively high revenue but a lower margin (20.73%), illustrating the importance of evaluating profit as well as sales.
- **Revenue trends:** Annual net revenue increased by approximately 19.11% from 2024 to 2025. December 2025 was the strongest month by revenue at PLN 196,746.72. More years of data would be necessary to establish reliable seasonality.
- **Data reconciliation:** 9,291 cleaned order lines matched recorded net sales to the cent; 88 had differences. In total, recorded net sales exceeded independently calculated revenue by PLN 60.94. Differences should be investigated rather than assumed to be errors in the recorded amount.

## Monthly sales trends

![Monthly sales and revenue growth]([images/sales_trends.png](https://github.com/lamoski/NovaRetail-Excel-Sales-Analytics/blob/main/Images/Sales_Trends.png))

## Assumptions and limitations

- The data is synthetic, so findings demonstrate analytical methods rather than actual company performance.
- Missing discounts were treated as zero; this is an assumption and would require confirmation in a real business.
- Missing customer contact and city information was retained or labelled as unknown; missing supplier IDs were retained.
- Cancelled and returned order lines are excluded from completed sales revenue and cost.
- Order-line rounding can cause small differences when comparing independently calculated amounts with recorded or aggregated values.
- Gross profit is not net profit; operating expenses are not provided.
- Some sales-table customer, product and store IDs still use lowercase letters. Excel lookups and aggregations used in this workbook are case-insensitive, but IDs should be standardised before migrating the data to other tools.

## Repository structure

```text
NovaRetail-Excel-Sales-Analytics/
├── README.md
├── data/
│   └── NovaRetail_Raw_Dataset.xlsx
├── analysis/
│   └── NovaRetail_Analysis.xlsx
└── images/
    ├── dashboard.png
    └── sales_trends.png
```

## How to explore the project

Download the [analysis workbook](analysis/NovaRetail_Analysis.xlsx) and open it in a recent desktop version of Microsoft Excel (Microsoft 365 recommended for dynamic array functions).

- Open the **Dashboard** worksheet to explore sales by store, category and year.
- Open **Monthly Trends** for revenue, gross profit and month-over-month revenue growth.
- Review individual performance worksheets for detailed product, customer and store analysis.
- See **Data Quality Log** and **Sales Copy** for cleaning decisions and calculated fields.



## Author

Olamide Adebayo  
Mathematical Methods in Data Analysis student, Łódź University of Technology
