<div align="center">

# Piyush Panthi
### Data Analyst · SQL · Python · BigQuery · Snowflake · Tableau · Power BI · Excel · Machine Learning

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/piyushpanthi)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:piyushpanthiofficial@gmail.com✉)
[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/PiyushPanthi07)

</div>

<div align="center">

![Rows Processed](https://img.shields.io/badge/Rows_Processed-2.7M+-29B5E8?style=flat-square)
![DQ Checks](https://img.shields.io/badge/Automated_DQ_Checks-47-15803D?style=flat-square)
![DAX Measures](https://img.shields.io/badge/DAX_Measures-44-F2C811?style=flat-square&logoColor=black)
![Manual Reporting](https://img.shields.io/badge/Manual_Reporting-%E2%88%9270%25-EA4335?style=flat-square)
![Dashboards](https://img.shields.io/badge/Dashboards_Built-8-E97627?style=flat-square)

</div>

---

## About

I build **end-to-end analytics systems** — from raw data extraction through cloud warehousing to live executive dashboards. My internship at Verve Advisory had me owning a full production pipeline: ingested 40M+ CRM rows into a BigQuery Medallion warehouse, wrote advanced SQL for cohort retention and LTV modeling, and delivered a Google Sheets dashboard (Apps Script + BigQuery API) that cut manual reporting by ~70%.

Currently targeting **Financial Data Analyst** roles in fintech and financial services — JPMC, Amex, Barclays, Razorpay, Big 4.

---

## Tech Stack

<p>
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white" />
<img src="https://img.shields.io/badge/BigQuery-669DF6?style=for-the-badge&logo=googlebigquery&logoColor=white" />
<img src="https://img.shields.io/badge/Snowflake-29B5E8?style=for-the-badge&logo=snowflake&logoColor=white" />
<img src="https://img.shields.io/badge/Tableau-E97627?style=for-the-badge&logo=tableau&logoColor=white" />
<img src="https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" />
<img src="https://img.shields.io/badge/AWS_S3-569A31?style=for-the-badge&logo=amazons3&logoColor=white" />
<img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" />
<img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" />
</p>

| Layer | Tools |
|---|---|
| **Languages** | Python (Pandas, NumPy) · SQL (Window Functions, CTEs, Subqueries) · DAX |
| **Cloud & Warehouse** | Google BigQuery · Snowflake · AWS S3 · GCP |
| **Orchestration & ETL** | Python ETL pipelines · Stitch.io · Apps Script · DBeaver |
| **BI & Visualization** | Tableau · Power BI · Google Sheets |
| **Data Architecture** | Medallion Architecture (Bronze→Silver→Gold) · Star Schema · Data Modeling |
| **Other** | Microsoft Excel · GitHub · PostgreSQL |

---

## Work Experience

### Data Analyst Intern — Verve Advisory *(Jun–Aug 2025)*
*Built a fully automated cohort analytics system for a US-based subscription client — CRM extraction through BigQuery warehouse to live dashboard.*

- Designed a BigQuery data warehouse using **Medallion Architecture** with **star schema** — 4 fact tables (transactions, refunds, rebills, subscriptions) and 4 dimension tables; tracked KPIs across 6 subscription plans
- Built a **Python ETL pipeline** ingesting **1M+ rows** from Sticky.io CRM CSVs into BigQuery in chunks — handled 155+ columns, auto-detected schema, validated row counts end-to-end
- Wrote advanced SQL in BigQuery for **cohort retention**, churn %, **Net/Gross ARPU**, LTV, refund analysis, and rebill cycle modeling across 5+ marketing channels (Facebook, TikTok, Google Ads)
- Automated a Google Sheets dashboard using Apps Script + BigQuery API — dynamic filters, 20+ KPIs, one-click refresh; **reduced manual reporting by ~70%**
- Integrated multi-platform marketing spend data via Stitch.io; mapped AFID attribution to **CAC/LTV** calculations for channel-level ROI analysis
- Profiled and validated **155+ raw CRM fields**; cross-validated output against PostgreSQL tables via DBeaver to ensure KPI accuracy

*Stack: BigQuery · Python (Pandas) · SQL · Google Sheets · Apps Script · Stitch.io · DBeaver*

---

## Architecture I've Worked With

```mermaid
flowchart TD
    A["Sticky.io CRM CSVs<br/>155+ columns, 1M+ rows"] -->|Python ETL, chunked load| B
    B["BRONZE<br/>Raw ingestion + row-count validation"] --> C
    C["SILVER<br/>Cleaned, typed, deduplicated, FKs enforced"] --> D
    D["GOLD<br/>Star schema, KPI views, cohort models"] -->|Apps Script + BigQuery API| E
    E["Google Sheets Dashboard<br/>20+ KPIs, dynamic filters, one-click refresh"]
    F["Stitch.io<br/>Marketing spend: Facebook, TikTok, Google Ads"] --> C
    style A fill:#f1f5f9,stroke:#64748b,color:#000
    style B fill:#d97706,stroke:#92400e,color:#fff
    style C fill:#94a3b8,stroke:#475569,color:#000
    style D fill:#eab308,stroke:#854d0e,color:#000
    style E fill:#15803d,stroke:#14532d,color:#fff
    style F fill:#f1f5f9,stroke:#64748b,color:#000
```

---

## Featured Projects

### 🛡️ Nexus Finance — AML Transaction Monitoring Pipeline
> Snowflake · SQL · Tableau · Medallion Architecture · Star Schema

End-to-end AML/BSA monitoring pipeline on synthetic banking data — raw transactions to investigator-ready alerts to executive dashboards.

- Built a **4-layer warehouse on Snowflake** (Bronze → Silver → Gold → Audit) with a star schema: 3 fact tables, 6 dimensions, 9 KPI views; **2.7M transactions**, 22.8K accounts, 20.4K customers, 23 countries
- Implemented **4 config-driven AML detection rules** (High-Risk Country, CTR Threshold, Structuring, Rapid Movement) — thresholds read from a config table, so changing a compliance threshold is a data update, not a code deploy
- Automated **47 data quality checks** across every layer transition (0 FAIL, 2 documented WARN); bad records are flagged and routed to audit tables, never silently dropped
- Generated **6,351 alerts → 335 confirmed SARs (5.27% conversion)**, 90.47% SLA compliance, 19.3 avg. days to disposition; false positive rate stabilized at **87.49%** after iterative fixes
- **Key findings:** ~20x alert-rate spread between highest- and lowest-risk countries; new accounts were *not* riskier than tenured ones (25.9 vs. 28.0 alerts/100 accounts); high-risk customers are 7.8% of the base but generate 17.1% of alerts
- Debugged and documented real pipeline issues: fan-out join inflation, an always-false flag in `LATERAL FLATTEN`, non-stable dedup keys causing ~4x duplication
- Delivered **3 Tableau dashboards** — Compliance Executive Overview, Rule Performance & Tuning, Geographic & Risk Segmentation

**Alert funnel (real query output):**

```mermaid
flowchart LR
    T["2,716,211<br/>Transactions monitored"] --> A["6,351<br/>Alerts generated"] --> S["335<br/>Confirmed SARs<br/>5.27% conversion"]
    style T fill:#29B5E8,stroke:#0369a1,color:#fff
    style A fill:#E97627,stroke:#9a3412,color:#fff
    style S fill:#b91c1c,stroke:#7f1d1d,color:#fff
```

```mermaid
flowchart LR
    B["BRONZE<br/>5 raw tables"] --> S["SILVER<br/>cleaned + flagged"] --> G["GOLD<br/>star schema + rule engine"]
    S -.excluded records.-> AU["AUDIT<br/>47 automated checks"]
    G -.validated by.-> AU
    style B fill:#d97706,stroke:#92400e,color:#fff
    style S fill:#94a3b8,stroke:#475569,color:#000
    style G fill:#eab308,stroke:#854d0e,color:#000
    style AU fill:#15803d,stroke:#14532d,color:#fff
```

<!-- Add screenshots after saving them in the repo, e.g.:
![Compliance Executive Overview](https://raw.githubusercontent.com/PiyushPanthi07/nexus-finance/main/dashboards/screenshots/compliance_executive_overview.png)
-->

**Scale:** 2.7M rows · 4 layers · 47 DQ checks · 4 rules · 3 dashboards

[![View Project](https://img.shields.io/badge/View_on_GitHub-181717?style=flat-square&logo=github)](https://github.com/PiyushPanthi07/nexus-finance)

---

### 🏛️ Finance — Profitability & Credit Risk Analytics
> Power BI · DAX · Kimball Star Schema · Corporate Banking

Executive 3-page Power BI decision-support dashboard on a **₹20.74B corporate lending portfolio** — 120 clients, 240 credit facilities, 4 loan products, 8 branches (FY 2025).

- Modeled a **Kimball star schema** (2,880 monthly facility snapshots, 4 dimensions) with single-direction 1:* relationships
- Authored **44 modular DAX measures** with **semi-additive snapshot logic** (Loan Book, Facility Limit) so multi-month selections never double-count balances
- Built a reusable **Time Period Calculation Group** (Normal / MTD / QTD / R3M) replacing dozens of redundant time-intelligence measures
- Built a **7-stage Profitability Bridge waterfall** (Interest Income ₹1.95B → Net Profit ₹479.20M) using a disconnected table + `SWITCH()` logic
- Translated banking metrics into dashboards: **NIM 5.05%**, Cost of Funds 5.16%, Yield on Advances 9.91%, **17.99% of the book at 30+ DPD** (90+ DPD: 0.87%), 82.01% performing book
- Pages: Executive Profitability & Risk Overview · Facility-Level Performance & Risk · Client Portfolio Summary

**Star schema:**

```mermaid
erDiagram
    Dim_Date ||--o{ Fact_Banking_Monthly : DateKey
    Dim_Client ||--o{ Fact_Banking_Monthly : ClientKey
    Dim_Product ||--o{ Fact_Banking_Monthly : ProductKey
    Dim_Branch ||--o{ Fact_Banking_Monthly : BranchKey
```

**FY 2025 portfolio snapshot:**

| Metric | Value |
|---|---|
| Loan Book (Dec) | ₹20.74B |
| Net Profit | ₹479.20M (44.21% NPM) |
| NIM / CoF / YoA | 5.05% / 5.16% / 9.91% |
| Performing book (DPD = 0) | 82.01% |
| 30+ DPD exposure | 17.99% |

<!-- Add dashboard screenshots after saving them in the repo, e.g.:
![Profitability Overview](https://raw.githubusercontent.com/PiyushPanthi07/<repo-name>/main/assets/Finance%20Dashboard-%201.Profitability.PNG)
-->

**Scale:** 44 DAX measures · 3 dashboard pages · 120 clients · 240 facilities

[![View Project](https://img.shields.io/badge/View_on_GitHub-181717?style=flat-square&logo=github)](https://github.com/PiyushPanthi07)

---

### 📊 Sales & Customer Analytics Dashboard
> Tableau · Data Modelling · Star Schema

Executive-grade dual dashboard on a 9,994-row, $2.3M retail dataset (2020–2023).

- Designed a star schema connecting 4 tables: Orders, Customers, Products, Location
- Built YoY growth, profit margin %, and KPI flag calculated fields
- **Key finding:** Discounted orders ran at −2.9% margin vs. +29.5% non-discounted — flagged critical pricing inefficiency for the business
- Identified Tables sub-category as a **loss center** ($206K revenue, −$17.7K profit) despite being a top-5 revenue driver — separated volume from profitability
- Implemented container-based layouts with cross-dashboard navigation, dynamic filters (Category, Sub-Category, Region, City), and chart-as-filter interactivity

[![View Project](https://img.shields.io/badge/View_on_GitHub-181717?style=flat-square&logo=github)](https://github.com/PiyushPanthi07/Sales-Customer-Analytics-Dashboard)

---

## GitHub Stats

<div align="center">

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=PiyushPanthi07&show_icons=true&hide_border=true&theme=default)
![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=PiyushPanthi07&layout=compact&hide_border=true&theme=default)

</div>

---

## Certifications

- 🟣 **Deloitte Australia** — Data Analytics Job Simulation (Forage)
- 🔵 **Microsoft & LinkedIn** — Career Essentials in Data Analysis
- 🟠 **NPTEL** — Data Analytics with Python
- 🟠 **NPTEL** — Big Data Computing
- 🟢 **HackerRank** — SQL (Basic + Intermediate)

---

## Research Publications

- 📄 **"Fall Activity Detection Framework using Deep CNN"** — Presented at *ICIVC 2025*, ICFAI University Dehradun
- 📄 **"Safety Measures in Smart Car Using IoT"** — Published in *Springer Nature, ICSM 2024 Proceedings*

---

## Education

**B.Tech — Artificial Intelligence & Robotics**
Madhav Institute of Technology & Science (MITS), Gwalior · CGPA: 7.7 · *2022–2026*

---

<div align="center">

*Open to Data Analyst roles in Financial Services, Fintech & Consulting.*
*Let's connect — [piyushpanthiofficial@gmail.com✉✉✉](mailto:piyushpanthiofficial@gmail.com✉✉✉)*

</div>
