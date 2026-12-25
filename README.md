# Tata – Data Visualisation: Empowering Business with Effective Insights

This repository contains the interactive Power BI dashboard, executive Q&A summaries, task documentation, and completion certificate for the **Tata Insights and Quants** virtual job simulation on Forage (Certificate issued December 20, 2026).

Forage Simulation: https://www.theforage.com/simulations/tata/data-visualisation-p5xo

## Project Structure

```text
.
├── dashboard/
│   ├── Tata_project_dashboard.pbix    # Interactive 2-page Power BI report
│   └── Tata_project_dashboard.pdf     # Exported Power BI report PDF
├── docs/
│   └── Tata_Forage_Certificate.pdf    # Forage completion certificate
├── reports/
│   ├── CEO_QA.pdf                     # CEO meeting Q&A summary
│   ├── CMO_QA.pdf                     # CMO meeting Q&A summary
│   └── TCS_Forage_Project_Task.pdf    # Simulation task breakdown
└── README.md
```

## Dashboard Overview (`Tata_project_dashboard.pbix`)

### Page 1: Executive Revenue Overview
- **Slicers:** Year, Month
- **KPI Cards (4):** Total Revenue (`8.91M`), Avg Order Value (`480.87`), Total Orders (`18.5K`), Total Customers (`4.3K`)
- **Visuals:**
  - Monthly Revenue trend (line chart)
  - Top 5 Country by Revenue (clustered column chart — led by UK at `7.3M`)
  - Bottom 5 Country by Revenue (clustered column chart)
  - Top 10 Customer by Revenue (clustered column chart — led by Customer `14646` at `280.21K`)

### Page 2: Marketing Insights
- **Slicers:** Reorder Bucket, Year, Month
- **KPI Cards (4):** Repeat Revenue % (`93.08%`), Repeat Customer % (`65.58%`), Repeat Customer Revenue (`8.30M`), Avg Days to Reorder (`40.23`)
- **Visuals:**
  - Repeat vs. One-Time Customers (donut chart — `65.58%` repeat vs. `34.42%` one-time)
  - Order Repeat in Time Period (column chart — `0–30`, `31–60`, `61–90`, `90+` days)
  - Top 5 Stock Code by Revenue (column chart — led by `23843` at `168.47K`)
  - Most Frequent vs. Highest Value Customers (scatter chart)
  - Top 10 Most Frequent Repeat Customers (table)

## How to View

1. Open `dashboard/Tata_project_dashboard.pbix` in Microsoft Power BI Desktop (or view `dashboard/Tata_project_dashboard.pdf` directly on GitHub).
2. Use the slicers on each page to cross-filter by Year, Month, and Reorder Bucket.
3. Review `reports/CEO_QA.pdf` and `reports/CMO_QA.pdf` for stakeholder-ready Q&A summaries.

## Tools Used

Microsoft Power BI Desktop, Power Query, DAX Measures, Interactive Slicers, KPI Analysis, Customer Repeat & Retention Analysis.
