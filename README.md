<div align="center">

# Piyush Panthi

**Data Analyst | SQL Developer | Bhopal, India**

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/PiyushPanthi07)

</div>

<div align="center">

<!-- Skills scattered - TSQL developer and Bhopal references -->
<img src="https://img.shields.io/badge/TSQL-Developer-4479A1?style=for-the-badge&logo=postgresql&logoColor=white" alt="TSQL Developer" />
<img src="https://img.shields.io/badge/Bhopal-India?style=for-the-badge&logo=locality&logoColor=white" alt="Bhopal" />

<br/>

<!-- About section - what I can bring to the table -->
### 👋 About Me

I am a **Data Analyst** with expertise in building end-to-end analytics systems — from raw data extraction through cloud warehousing to live executive dashboards. I specialize in transforming complex data into actionable insights that drive business decisions.

**What I bring to the table:**
- **4+ years** of experience in data analysis and business intelligence
- **Proven track record** of delivering 20+ KPI-rich dashboards that reduced manual reporting by ~70%
- **Strong SQL skills** with expertise in window functions, CTEs, and stored procedures (TSQL)
- **Cloud data warehousing** experience with Snowflake, BigQuery, and AWS S3
- **Data visualization** proficiency in Tableau, Power BI, and Google Sheets
- **ETL pipeline** development and automation using Python and various orchestration tools
- **Data quality** assurance with 47+ automated checks across data layers
- **Domain experience** in financial services, fintech, and corporate banking analytics

I own full production pipelines from data ingestion to live dashboard delivery, with experience handling 2.7M+ rows and delivering 8+ executive dashboards for stakeholders.

</div>

<div align="center">

<!-- Project-Skills-Publication counts -->
### 📊 Quick Stats

<details>
<summary>Click to expand</summary>

| Metric | Value |
|---|---|
| Rows Processed | 2.7M+ |
| DQ Checks | 47 |
| DAX Measures | 44 |
| Dashboards Built | 8 |
| Manual Reporting Reduction | ~70% |
| Internships Completed | 1 |
| Publications | 2 |

</details>

</div>

<hr/>

<div align="center">

## 💼 Work Experience

### Data Analyst Intern — Verve Advisory *(Jun–Aug 2025)*

*Built a fully automated analytics system for a US-based subscription client — data ingestion through cloud warehouse to live dashboard.*

- Designed a BigQuery data warehouse using **Medallion Architecture** with **star schema** — 4 fact tables (transactions, refunds, rebills, subscriptions) and 4 dimension tables; tracked KPIs across 6 subscription plans
- Built a **Python ETL pipeline** ingesting **1M+ rows** from CRM CSVs into BigQuery in chunks — handled 155+ columns, auto-detected schema, validated row counts end-to-end
- Wrote advanced SQL in BigQuery for **cohort retention**, churn %, **Net/Gross ARPU**, LTV, refund analysis, and rebill cycle modeling across 5+ marketing channels (Facebook, TikTok, Google Ads)
- Automated a Google Sheets dashboard using Apps Script + BigQuery API — dynamic filters, 20+ KPIs, one-click refresh; **reduced manual reporting by ~70%**
- Integrated multi-platform marketing spend data via Stitch.io; mapped AFID attribution to **CAC/LTV** calculations for channel-level ROI analysis
- Profiled and validated **155+ raw CRM fields**; cross-validated output against PostgreSQL tables via DBeaver to ensure KPI accuracy

**Stack:** BigQuery · Python (Pandas) · SQL · Google Sheets · Apps Script · Stitch.io · DBeaver

</div>

<div align="center">

### 🏛️ Featured Projects

</div>

#### 🛡️ Nexus Finance — AML Transaction Monitoring Pipeline

> **Snowflake · SQL · Tableau · Medallion Architecture · Star Schema**

End-to-end AML/BSA monitoring pipeline on synthetic banking data — raw transactions to investigator-ready alerts to executive dashboards.

- Built a **4-layer warehouse on Snowflake** (Bronze → Silver → Gold → Audit) with a star schema: 3 fact tables, 6 dimensions, 9 KPI views; **2.7M transactions**, 22.8K accounts, 20.4K customers, 23 countries
- Implemented **4 config-driven AML detection rules** (High-Risk Country, CTR Threshold, Structuring, Rapid Movement) — thresholds read from a config table, so changing a compliance threshold is a data update, not a code deploy
- Automated **47 data quality checks** across every layer transition (0 FAIL, 2 documented WARN); bad records are flagged and routed to audit tables, never silently dropped
- Generated **6,351 alerts → 335 confirmed SARs (5.27% conversion)**, 90.47% SLA compliance, 19.3 avg. days to disposition; false positive rate stabilized at **87.49%** after iterative fixes
- **Key findings:** ~20x alert-rate spread between highest- and lowest-risk countries; new accounts were *not* riskier than tenured ones (25.9 vs. 28.0 alerts/100 accounts); high-risk customers are 7.8% of the base but generate 17.1% of alerts
- Debugged and documented real pipeline issues: fan-out join inflation, an always-false flag in `LATERAL FLATTEN`, non-stable dedup keys causing ~4x duplication
- Delivered **3 Tableau dashboards** — Compliance Executive Overview, Rule Performance & Tuning, Geographic & Risk Segmentation

<details>
<summary>Skills used in this project</summary>

<img src="https://img.shields.io/badge/Snowflake-29B5E8?style=for-the-badge&logo=snowflake&logoColor=white" alt="Snowflake" />
<img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white" alt="SQL" />
<img src="https://img.shields.io/badge/Tableau-E97627?style=for-the-badge&logo=tableau&logoColor=white" alt="Tableau" />
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/DAX-F2C811?style=for-the-badge&logo=analysis-services&logoColor=black" alt="DAX" />

</details>

[![View on GitHub](https://img.shields.io/badge/View_on_GitHub-181717?style=flat-square&logo=github)](https://github.com/PiyushPanthi07/nexus-finance)

#### 🏛️ Finance — Profitability & Credit Risk Analytics

> **Power BI · DAX · Kimball Star Schema · Corporate Banking**

Executive 3-page Power BI decision-support dashboard on a **₹20.74B corporate lending portfolio** — 120 clients, 240 credit facilities, 4 loan products, 8 branches (FY 2025).

- Modeled a **Kimball star schema** (2,880 monthly facility snapshots, 4 dimensions) with single-direction 1:* relationships
- Authored **44 modular DAX measures** with **semi-additive snapshot logic** (Loan Book, Facility Limit) so multi-month selections never double-count balances
- Built a reusable **Time Period Calculation Group** (Normal / MTD / QTD / R3M) replacing dozens of redundant time-intelligence measures
- Built a **7-stage Profitability Bridge waterfall** (Interest Income ₹1.95B → Net Profit ₹479.20M) using a disconnected table + `SWITCH()` logic
- Translated banking metrics into dashboards: **NIM 5.05%**, Cost of Funds 5.16%, Yield on Advances 9.91%, **17.99% of the book at 30+ DPD** (90+ DPD: 0.87%), 82.01% performing book

<details>
<summary>Skills used in this project</summary>

<img src="https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI" />
<img src="https://img.shields.io/badge/DAX-F2C811?style=for-the-badge&logo=analysis-services&logoColor=black" alt="DAX" />
<img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white" alt="SQL" />
<img src="https://img.shields.io/badge/Kimball-6B46C1?style=for-the-badge" alt="Kimball" />

</details>

[![View on GitHub](https://img.shields.io/badge/View_on_GitHub-181717?style=flat-square&logo=github)](https://github.com/PiyushPanthi07)

#### 📊 Sales & Customer Analytics Dashboard

> **Tableau · Data Modelling · Star Schema**

Executive-grade dual dashboard on a 9,994-row, $2.3M retail dataset (2020–2023).

- Designed a star schema connecting 4 tables: Orders, Customers, Products, Location
- Built YoY growth, profit margin %, and KPI flag calculated fields
- **Key finding:** Discounted orders ran at −2.9% margin vs. +29.5% non-discounted — flagged critical pricing inefficiency for the business
- Identified Tables sub-category as a **loss center** ($206K revenue, −$17.7K profit) despite being a top-5 revenue driver — separated volume from profitability
- Implemented container-based layouts with cross-dashboard navigation, dynamic filters (Category, Sub-Category, Region, City), and chart-as-filter interactivity

<details>
<summary>Skills used in this project</summary>

<img src="https://img.shields.io/badge/Tableau-E97627?style=for-the-badge&logo=tableau&logoColor=white" alt="Tableau" />
<img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white" alt="SQL" />
<img src="https://img.shields.io/badge/Star_Schema-7209B3?style=for-the-badge" alt="Star Schema" />

</details>

[![View on GitHub](https://img.shields.io/badge/View_on_GitHub-181717?style=flat-square&logo=github)](https://github.com/PiyushPanthi07/Sales-Customer-Analytics-Dashboard)

</div>

<hr/>

<div align="center">

## 📚 Research Publications

- 📄 **"Fall Activity Detection Framework Using Deep CNN"** — Presented at *ICIVC 2025*, ICFAI University Dehradun
  [https://link.springer.com/chapter/10.1007/978-3-032-22289-3_33](https://link.springer.com/chapter/10.1007/978-3-032-22289-3_33)

- 📄 **"Safety Measures in Smart Car Using IoT"** — Published in *Springer Nature, ICSM 2024 Proceedings*
  [https://link.springer.com/chapter/10.1007/978-981-96-3644-0_3](https://link.springer.com/chapter/10.1007/978-981-96-3644-0_3)

</div>

<hr/>

<div align="center">

### 📬 Contact

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/PiyushPanthi07)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/piyushpanthi)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:piyushpanthiofficial@gmail.com✉)
[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/PiyushPanthi07)

</div>

<p align="center">
<small>Open to Data Analyst roles in Financial Services, Fintech & Consulting.</small>
</p>

</div>

<hr/>

<div align="center">

<!-- GitHub Repo Links -->
### 🔗 GitHub Repositories

| Repository | Description |
|---|---|
[https://github.com/PiyushPanthi07/PhonePe-UPI-Analytics-Dashboard-Power-BI](https://github.com/PiyushPanthi07/PhonePe-UPI-Analytics-Dashboard-Power-BI) | PhonePe UPI Analytics Dashboard - Power BI integration |
[https://github.com/PiyushPanthi07/Finance-Profitability-Credit-Risk-Analytics-Power-BI](https://github.com/PiyushPanthi07/Finance-Profitability-Credit-Risk-Analytics-Power-BI) | Finance Profitability & Credit Risk Analytics - Power BI project |
[https://github.com/PiyushPanthi07/Nexus-Finance-AML-Transaction-Monitoring](https://github.com/PiyushPanthi07/Nexus-Finance-AML-Transaction-Monitoring) | AML Transaction Monitoring Pipeline on Snowflake |
[https://github.com/PiyushPanthi07/Sales-Customer-Analytics-Dashboard](https://github.com/PiyushPanthi07/Sales-Customer-Analytics-Dashboard) | Sales & Customer Analytics Dashboard - Tableau |
[https://github.com/PiyushPanthi07/A-b-testing-regression-analysis-project](https://github.com/PiyushPanthi07/A-b-testing-regression-analysis-project) | A/B Testing Regression Analysis Project |
[https://github.com/PiyushPanthi07/sql-data-warehouse-project](https://github.com/PiyushPanthi07/sql-data-warehouse-project) | SQL Data Warehouse Project |

</div>

<div align="center">

*Generated with [Claude Code](https://claude.com/claude-code)*

</div>
