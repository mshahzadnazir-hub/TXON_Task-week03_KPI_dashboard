# TXON_03 - Interactive Executive KPI Dashboard

Week 03 task of the TXON Business Analytics Internship.
Made by: **[Your Name]**

## What this project is
An Excel dashboard for managers. It shows the main sales KPIs and lets the viewer filter by date range, region and customer segment. It uses the same sales data as Week 01 and Week 02.

## Files
| File | What it is |
|---|---|
| `TXON_Week03_KPI_Dashboard.xlsx` | The dashboard workbook |
| `TXON_03_dashboard_data.csv` | The same data as a CSV, for use in Power BI or Looker Studio |
| `screenshots/` | Screenshots of the dashboard with and without filters |

## What is on the dashboard
- **KPI cards:** Total Revenue, Gross Profit, Order Volume, Growth %, plus Average Order Value and Margin
- **Filters (yellow cells):** start date, end date, region, customer segment, and whether to include refunded orders
- **Charts:** revenue trend by month, revenue by product category, revenue by region, revenue by customer segment

## How to use it
Open the `Dashboard` sheet and change the yellow cells. Every number and chart updates. Region, segment and refunds use drop-down lists.

## Sheets
| Sheet | What it has |
|---|---|
| Dashboard | KPI cards, filters and charts |
| Data | 174 valid orders with formulas for revenue, profit and customer segment |
| Calc | The formulas that feed the dashboard |
| Lists | Values for the drop-down lists |
| Notes | Definitions and assumptions |

## Definitions
- Revenue = quantity x unit price x (1 - discount)
- Gross profit = revenue - quantity x unit cost
- Growth % = revenue of the last month in the selected range compared with the month before
- Customer segment (my own rule, based on valid orders per customer): Loyal = 5 or more, Regular = 3 to 4, Occasional = 1 to 2

## Notes
- The original data has no customer segment, so I created the one above.
- Refunded orders are included by default so the totals match Week 01 and 02 (net value USD 21,409). Set "Include refunded?" to No to leave them out.
- The data has no orders in November or December 2025.
- One order has no region and one has no customer ID. Both show as "Unknown".
