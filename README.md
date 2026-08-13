# 📊 ERP Data Quality & Procurement Analytics

![Python](https://img.shields.io/badge/Python-3.x-blue)
![SQL](https://img.shields.io/badge/SQL-Analytics-orange)
![Excel](https://img.shields.io/badge/Excel-Data%20Analysis-217346)
![Data%20Quality](https://img.shields.io/badge/Data%20Quality-Master%20Data-purple)

## Why I built this project

I wanted to build something that feels closer to the type of work I could do inside a real company rather than another generic dashboard project.

I focused on **ERP vendor master data, data quality, procurement information and Excel reporting**.

I imagined joining an IT or business-informatics team and being asked:

> **Can we trust the vendor data in our ERP system, and what can the purchasing data tell us about the business?**

That became the starting point for this project.

The data is synthetic, so it can be shared publicly on GitHub without exposing real suppliers or company information.

## 🎯 The business problem

Companies can have thousands of supplier records in an ERP system. Over time, master data can become inconsistent: missing contact information, invalid values, duplicate records or incorrect payment terms.

These issues can affect reporting, purchasing, payments and downstream systems.

At the same time, procurement teams need visibility into where money is being spent.

So I combined **data-quality analysis with procurement analytics**.

## 📌 Questions I wanted to answer

1. How complete and consistent is the vendor master data?
2. Which data-quality rules are failing?
3. Are there possible duplicate vendor records?
4. Which procurement categories receive the most spending?
5. How could these checks become a repeatable process?

## 📊 Project snapshot

| Metric | Result |
|---|---:|
| Vendor records | **3,500** |
| Purchase orders | **12,000** |
| Data-quality rules | **6** |
| Procurement spend | **€40.19M** |
| Failed quality records | **716** |

## 📸 Dashboard

![ERP Data Quality Dashboard](./screenshots/erp_data_quality_dashboard.png)

The dashboard brings vendor volume, purchase-order volume, spend and data-quality exceptions into one view.

## 🔎 Data quality analysis

I created repeatable checks for:

- Email completeness
- Email format
- Currency validity
- Payment-term validity
- Possible duplicate vendor names
- Tax ID completeness

![Data Quality Issues](./screenshots/data_quality_issues.png)

This taught me that data quality should be measured explicitly. A table can look fine at first glance while still containing issues that can affect downstream processes.

## 💰 Procurement analysis

![Procurement Spend](./screenshots/procurement_spend_by_category.png)

I also analyzed purchase orders to understand spending by category and business unit.

This connects the technical data-quality work to a business question: **how can clean, trusted data support better procurement decisions?**

## 📊 Excel component

I created `excel/ERP_Data_Quality_Analysis.xlsx` as a business-friendly reporting workbook.

It contains:

- Executive KPI summary
- Data-quality results
- Vendor master data
- Purchase-order data
- Monthly procurement analysis
- Excel formatting and charting

Excel is important here because business teams often need a familiar way to review and share data.

## 🧠 What I learned

This project helped me learn how to:

- Think about **data quality as a business problem**
- Design repeatable master-data validation rules
- Connect ERP-style master data with transactional procurement data
- Use SQL to investigate business questions
- Use Excel as a reporting and communication tool
- Pay attention to small data issues that can have larger downstream effects
- Explain technical findings in a way that business users can understand

## 🤝 Team perspective

In a real company, I would not simply change supplier records myself.

I would identify the issue, document it clearly, and work with Procurement, Finance, IT or the ERP owner to confirm the correct action.

That is an important part of data management: **good analysis also requires good communication and collaboration.**

## 🛠️ Tools

**Excel** — reporting and business-friendly analysis

**Python / Pandas** — data preparation and quality checks

**SQL** — database analysis

**Matplotlib** — visualizations

**GitHub** — version control and portfolio presentation

## 📁 Project structure

```text
erp-data-quality-analytics-portfolio/
├── README.md
├── data/
│   ├── vendors_master.csv
│   └── purchase_orders.csv
├── excel/
│   └── ERP_Data_Quality_Analysis.xlsx
├── screenshots/
│   ├── erp_data_quality_dashboard.png
│   ├── data_quality_issues.png
│   └── procurement_spend_by_category.png
├── reports/
├── sql/
│   ├── schema.sql
│   └── analysis_queries.sql
├── src/
│   ├── data_quality.py
│   └── procurement_analysis.py
└── docs/
    └── INTERVIEW_GUIDE.md
```

## ▶️ Running the Python analysis

```bash
pip install -r requirements.txt
python src/data_quality.py
python src/procurement_analysis.py
```

## 🚀 What I would do next

If I continued developing this project, I would connect it to a real SQL database, automate the quality checks, create a vendor data-quality score, build an exception-management workflow and add Power BI reporting.

## 💼 Why this project belongs in my portfolio

I wanted to show that I can do more than write code or make charts.

I can:

**understand a business problem → work carefully with data → identify quality issues → analyze the information → communicate the findings → and suggest what the business should do next.**

That is the kind of practical experience I want to develop in an IT, data, business-informatics or ERP environment.

## 👨‍💻 About me

I'm building my portfolio around practical projects that combine **data analysis, data quality, business processes and technology**.

**LinkedIn:** `YOUR_LINKEDIN_URL`

**GitHub:** `YOUR_GITHUB_URL`
