# Tata - Data Visualisation: Empowering Business with Effective Insights

This repository contains the Power BI dashboard, task-by-task documentation, and completion certificate for the **Tata Insights and Quants** virtual job simulation on Forage (Certificate issued December 20, 2026).

## Project Structure

```
.
├── dashboard/
│   └── Tata_Project.pbix                             # Interactive Power BI report
├── reports/
│   ├── TCS_Forage_Project_Task_Breakdown.pdf         # 4-page summary (1 task per page)
│   └── Tata_Data_Visualisation_PowerBI_Report.pdf    # Exported Power BI report PDF
├── docs/
│   └── Tata_Forage_Certificate.pdf                   # Forage completion certificate
└── README.md
```

## Simulation Tasks

1. **Framing the Business Scenario** — Defined CEO and CMO questions around overall revenue, geographic performance, top customers, product contribution, repeat purchasing, and monthly retention.
2. **Choosing the Right Visuals** — Matched each question to clear visual types (KPI cards, clustered column/bar charts, bubble map, 100% stacked bar chart, donut chart, area chart, summary table, and tooltip page).
3. **Creating Effective Visuals** — Built the interactive **Online Retail Store** Power BI report with dynamic Country, Year, and Month slicers, custom measures (`Repeated customers`, `One time customers`, `Customer retention rate`), and a hover Tooltip page.
4. **Communicating Insights and Analysis** — Translated dashboard findings into clear recommendations using an Insight -> Evidence -> Action structure.

## Dashboard Overview (`Tata_Project.pbix`)

- **Report Page (Online Retail Store):**
  - **Slicers (3):** Country, Year, Month
  - **KPI Cards (6):** Total Revenue, Quantity, CustomerID count, Country, StockCode, InvoiceNo
  - **Visuals:** Countries by Revenue Generation (column charts), Revenue and Quantity by Country (bubble map), Top 10 Customers by Revenue (bar chart), Top 5 High Revenue Products with Quantity (100% stacked bar chart), Year/Month Revenue table, Customer Repetition (donut chart), and Monthly Customer Retention Rate (area chart)
- **Tooltip Page:** Displays product `Description`, `StockCode`, `Sum(Revenue)`, and `Sum(Quantity)` on hover

## How to View the Dashboard

1. Open `dashboard/Tata_Project.pbix` in Microsoft Power BI Desktop.
2. Use the **Country**, **Year**, and **Month** slicers to cross-filter the report.
3. Hover over product visuals to view the detailed **Tooltip** table.
4. Review `reports/TCS_Forage_Project_Task_Breakdown.pdf` for the 4-page task summary.

## Tools & Methodologies

Microsoft Power BI Desktop, Power Query, DAX measures, interactive slicers, report page tooltips, KPI analysis, customer repetition & retention analysis.

## Verification

- **Forage Simulation:** https://www.theforage.com/simulations/tata/data-visualisation-p5xo/completed
