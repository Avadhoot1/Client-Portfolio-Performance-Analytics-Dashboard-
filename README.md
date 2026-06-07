## 📊 Client Portfolio Performance Analytics Dashboard

### Overview
A Business Intelligence solution designed to simulate real-world client portfolio reporting — 
the kind used by financial institutions to monitor investment performance, track risk exposure, 
and support data-driven allocation decisions.

Built using Power BI, SQL, DAX, and Excel with a Star Schema dimensional data model.

---

### 🎯 Business Problem
Financial analysts and client reporting teams need a centralized, interactive view of portfolio 
performance across multiple clients, asset classes, and time periods — without relying on 
manual Excel reports.

This dashboard solves that by providing:
- Real-time KPI monitoring
- Benchmark comparison
- Peer-group ranking
- Asset allocation breakdown

---

### 🛠️ Tech Stack
| Tool | Purpose |
|---|---|
| Power BI | Dashboard & visualization |
| DAX | Calculated measures & KPIs |
| Power Query | Data transformation & cleaning |
| SQL | Data extraction & aggregation |
| Excel | Raw data preparation |
| Star Schema | Dimensional data modeling |

---

### 📐 Data Model
Fact_Returns → ClientID, Date, AssetClass, ReturnValue, BenchmarkReturn
Dim_Client   → ClientID, ClientName, Segment
Dim_Asset    → AssetClassID, Category
Dim_Date     → Date, Month, Quarter, Year

---

### 📈 Key DAX Measures
- Period Return vs Benchmark
- Rolling 3-Month Average Return
- Peer Group Ranking by Segment
- Period-over-Period Growth %

---

### 📋 Dashboard Pages
1. Portfolio Overview — KPI cards, total returns, benchmark gap
2. Client Drill-Down — slicer by client, segment, date range
3. Asset Allocation — donut chart, returns by asset class

---

### 💡 Key Insights Delivered
- Identified top and bottom performing client segments by return
- Measured allocation drift from target benchmark
- Ranked clients within peer groups for comparative analysis
- Highlighted asset classes with highest risk-adjusted returns

---

### 📁 Project Structure
portfolio-performance-analytics-dashboard/
├── data/          → sample_portfolio_data.xlsx
├── model/         → star_schema_diagram.png
├── dashboard/     → Portfolio_Dashboard.pbix
├── sql/           → queries.sql
└── README.md# Client-Portfolio-Performance-Analytics-Dashboard-
An end-to-end Business Intelligence dashboard built in Power BI to monitor client portfolio performance, benchmark returns, asset allocation, and peer rankings using Star Schema data modeling and DAX.
