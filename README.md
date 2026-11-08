<div align="center">

<img src="assets/header.svg" alt="Darshan R. - AI & Data Science" width="100%" />

<br/>

[![GitHub](https://img.shields.io/badge/GitHub-Darshan--2006-0F172A?style=flat-square&logo=github&logoColor=white)](https://github.com/Darshan-2006)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Darshan--R-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/darshan-r-b71675424/)
[![Education](https://img.shields.io/badge/MCA-Artificial_Intelligence-1E293B?style=flat-square)](https://github.com/Darshan-2006)
[![Location](https://img.shields.io/badge/Location-Bengaluru%2C_India-334155?style=flat-square)](https://github.com/Darshan-2006)

</div>

---

### Executive Overview

I am an emerging **Artificial Intelligence and Data Science professional** pursuing an **MCA in Artificial Intelligence** at **Dayananda Sagar**, with an academic foundation in Computer Applications (**BCA**, CGPA 8.97/10) from Bangalore Institute of Management Science and Research.

My focus centers on bridging theoretical machine learning and empirical data analysis with production-ready software and interactive business intelligence. Rather than treating models and dashboards in isolation, I develop end-to-end solutions—from automated feature extraction pipelines and statistical data validation to star-schema dimensional modeling and responsive web applications.

---

## Technical Capabilities

Verified technical proficiencies demonstrated across public repositories and implementations:

```
├── Programming & Querying         Python (3.8+), SQL
├── Machine Learning & Modeling     Scikit-learn, Gradient Boosting, Supervised Learning,
│                                   Feature Engineering, Model Serialization (Pickle)
├── Data Analysis & Validation      Pandas, NumPy, Exploratory Data Analysis (EDA),
│                                   Data Profiling, Missing-Value Imputation
├── Business Intelligence           Microsoft Power BI (Desktop, Power Query, Star Schema),
│                                   DAX (Time Intelligence, Filter Context, CALCULATE),
│                                   Microsoft Excel (Dynamic Lookups, Pivot Tables)
├── Visualization                   Power BI Multi-Page Reports, Matplotlib, Seaborn
├── Web & API Systems               Flask, SQLite, RESTful Endpoints, BeautifulSoup (Scraping)
└── Engineering Tools               Git, GitHub, Jupyter Notebook, Virtual Environments (venv)
```

---

## Featured Engineering & Analytics Projects

### 01. PhishGuard-ML — Real-Time Phishing URL Detection System
*An end-to-end cybersecurity machine learning web application featuring on-the-fly feature extraction and automated classification.*

- **Problem:** Phishing attacks continuously evolve to evade static URL blacklists, requiring real-time heuristic and algorithmic detection to protect users from credential theft and deceptive domains.
- **Approach:** Combined a supervised **Gradient Boosting Classifier** with a lightweight **Flask** web service and an **SQLite** authentication engine, eliminating dependency on third-party threat intelligence APIs.
- **Key Work:**
  - Implemented an automated feature extraction engine (`feature.py`) parsing **30 distinct lexical and network attributes** in real time (IP address usage, URL length, HTTPS tokens, multi-level subdomain depth, WHOIS age/expiration, anchor ratio, and script tags).
  - Built a repeatable retraining pipeline (`retrain.py`) using **Scikit-learn** to fit and serialize the trained model (`models/model.pkl`).
  - Created a responsive Flask web interface (`app.py`) with secure user registration, session management, and instant URL safety scoring.
  - Documented model experimentation and exploratory findings in a dedicated Jupyter Notebook.
- **Outcome:** Delivered a fully autonomous, local classification pipeline that extracts 30 features dynamically from user-submitted URLs and outputs binary threat assessments within milliseconds.
- **Technologies:** `Python` · `Scikit-learn` · `Flask` · `SQLite` · `BeautifulSoup` · `python-whois` · `Jupyter`
- **Repository:** [`Darshan-2006/PhishGuard-ML`](https://github.com/Darshan-2006/PhishGuard-ML)

---

### 02. Motor Insurance Risk Profiling & Analytics Dashboard
*Large-scale actuarial analysis of 508,499 policy records coupling Python data profiling with an interactive Power BI dimensional model.*

- **Problem:** Underwriters and portfolio managers require granular visibility into vehicle segment claim patterns, policyholder loss frequencies, and overall premium-to-claims solvency across multi-year cycles.
- **Approach:** Followed a two-stage architecture: rigorous programmatic data auditing and validation in **Python (Pandas)** followed by dimensional data modeling and visual analytics in **Microsoft Power BI**.
- **Key Work:**
  - Authored a Python profiling utility (`scripts/profile_data.py`) to systematically audit 508K raw records, identifying missing data patterns (93% non-claim baseline), isolating 78 exact duplicates, and verifying baseline KPIs outside the BI tool.
  - Designed a dimensional star model linking the core 508K-row fact table (`policies`) to a custom multi-hierarchy date table (`calendar`).
  - Formulated explicit DAX measures including `Premium To Claims Ratio`, `Total Premium` (4.04B), `Total Claims Paid` (9.18B), average claim frequency, and dynamic tooltip headers.
  - Built custom multi-visual analytical views: claims trend by usage (ribbon chart), top 10 makes (treemap), vehicle volume distributions, and a usage × year profitability heatmap.
- **Outcome:** Uncovered critical portfolio dynamics—motorcycles drove the largest policy volume (~106K) with minimal claim frequency (0.5%), whereas commercial trucks and buses accounted for the majority of claim costs, establishing a baseline portfolio claims ratio of 44%.
- **Technologies:** `Power BI Desktop` · `DAX` · `Python (Pandas)` · `Power Query` · `Excel Data Modeling`
- **Repository:** [`Darshan-2006/motor-insurance-powerbi-dashboard`](https://github.com/Darshan-2006/motor-insurance-powerbi-dashboard)

---

### 03. Enterprise Retail Sales Intelligence Solution
*Comprehensive multi-page Power BI solution built on a Star Schema data model with 35+ explicit DAX business measures.*

- **Problem:** Fragmented transactional retail data lacked centralized visibility across multi-year store operations, customer geographic distribution, and channel-level profitability.
- **Approach:** Designed an enterprise-grade reporting architecture prioritizing clean dimensional boundaries, optimized calculation filter context, and unified user-driven slicer controls.
- **Key Work:**
  - Modeled a production **Star Schema** pairing a central `Fact Sales` table with four normalized dimensions: `Dim Customer`, `Dim Product`, `Dim Store`, and `Dim Calendar`.
  - Engineered **35+ explicit DAX measures** covering core revenue/profit aggregations, city-level statistical distributions, channel partitions (Online vs. Physical Store), and advanced filter context operations (`CALCULATE`, `ALL`, `ALLEXCEPT`, `REMOVEFILTERS`).
  - Implemented Time Intelligence logic comparing Year-To-Date (YTD), Quarter-To-Date (QTD), Month-To-Date (MTD), and previous-period benchmarks (`SAMEPERIODLASTYEAR` / `DATEADD`).
  - Structured **16 synchronized report pages** containing **68 visuals**, incorporating custom theme styling and interactive drill-downs.
- **Outcome:** Delivered a production-ready operational dashboard that enables stakeholders to diagnose product category margin drivers, city-level customer penetration, and period-over-period sales velocity.
- **Technologies:** `Power BI Desktop` · `Advanced DAX` · `Data Modeling (Star Schema)` · `Power Query`
- **Repository:** [`Darshan-2006/pbi-retail-sales-dashboard`](https://github.com/Darshan-2006/pbi-retail-sales-dashboard)

---

### 04. Zepto Quick-Commerce Sales & Delivery Analytics
*Transactional performance analysis of 1,500 orders evaluating hero SKUs, customer segmentation, and delivery SLA economics.*

- **Problem:** Quick-commerce operations require high inventory precision and tight delivery window adherence to preserve unit economics and prevent fulfillment drop-off.
- **Approach:** Audited transactional data using structured Excel modeling and pivot architectures to evaluate product concentration, customer value distributions, and delivery failure costs.
- **Key Work:**
  - Analyzed 1,500 transactions across 200 SKUs and 300 customers totaling ₹5.64L in gross sales during Q1 2025.
  - Performed SKU Pareto analysis identifying that top 10 hero SKUs generate ~8% of total revenue from just 5% of the active product catalog.
  - Evaluated customer segments, discovering Bulk customers generate 83% of total revenue and the Office segment leads corporate volume.
  - Diagnosed fulfillment operations, establishing an average delivery duration of 24.7 minutes and highlighting that a 16.3% non-delivery rate (cancellations, failed attempts, returns) accounted for ₹94,392 in uncaptured revenue.
- **Outcome:** Formulated seven strategic business recommendations targeting SKU inventory allocation, delivery SLA compression into the sub-20-minute threshold, and digital payment retention (33% UPI share).
- **Technologies:** `Microsoft Excel` · `Pivot Tables & Pivot Charts` · `Descriptive Analytics` · `KPI Modeling`
- **Repository:** [`Darshan-2006/zepto-sales-analytics`](https://github.com/Darshan-2006/zepto-sales-analytics)

---

## Technical Repository Catalog

Additional public repositories documenting foundational technical milestones and specialized exercises:

| Repository | Primary Focus | Architecture / Stack | Key Implementation |
|:---|:---|:---|:---|
| [`Superstore-Sales-Performance-Analysis`](https://github.com/Darshan-2006/Superstore-Sales-Performance-Analysis) | Profitability & Margin Analysis | Excel, Pivot Tables, Formulated Models | Analyzed 9,994 order lines ($2.3M sales); isolated margin destruction where discounts exceed 45%. |
| [`powerbi-portfolio`](https://github.com/Darshan-2006/powerbi-portfolio) | Progressive BI Portfolio (7 Projects) | Power BI, Power Query, DAX | Structured progression covering ETL cleaning, web scraping, star schemas, HR payroll modeling, and capstone BI. |
| [`Lookups`](https://github.com/Darshan-2006/Lookups) | Advanced Excel Retrieval & Logic | Excel Formulas, Dynamic Arrays | 12-sheet practice workbook mastering `XLOOKUP`, `VLOOKUP`, `HLOOKUP`, `INDEX/MATCH`, and multi-column lookups. |

---

## Current Learning & Technical Focus

I treat technical growth as an active, continuous engineering process. Currently expanding capabilities in:

- **Deep Learning & Neural Architectures:** Developing foundational intuition for recurrent architectures, transformers, and deep neural networks using PyTorch.
- **Machine Learning System Design & MLOps:** Structuring reproducible training pipelines, API containerization, model monitoring, and automated testing.
- **Advanced Python & Algorithmic Problem Solving:** Optimizing computational efficiency, algorithm design, and data structures for high-throughput data processing.
- **Scalable Data Engineering:** Deepening knowledge in relational schema design, SQL optimization, and distributed data paradigms.

---

## Connect & Collaborate

I welcome discussions regarding Artificial Intelligence, Data Science, Machine Learning internships, and analytical engineering roles.

<p align="left">
  <a href="https://www.linkedin.com/in/darshan-r-b71675424/">
    <img src="https://img.shields.io/badge/LinkedIn-Connect%20with%20Darshan%20R-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  &nbsp;
  <a href="https://github.com/Darshan-2006">
    <img src="https://img.shields.io/badge/GitHub-View%20Repositories-0F172A?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
  </a>
</p>

---

<div align="center">

*"Committed to foundational technical rigor, continuous learning, and building practical data-driven systems that solve real-world problems."*

</div>
