# 📊 TA Intelligence Dashboard

> **An end-to-end Talent Acquisition analytics project** — from raw HR data engineering
> in Python to a fully interactive, published dashboard.

---

## 🔗 Live Dashboard

**👉 [View Live Dashboard → ta-intelligence-dashboard.netlify.app](https://ta-intelligence-dashboard.netlify.app/)**

---

## 📌 Project Background & Problem Statement

Talent Acquisition teams in large organisations generate enormous volumes of recruiting
data — yet most of it sits siloed across ATS systems, spreadsheets, and HR platforms with
no unified view of what's actually happening across the pipeline.

**The core problem:**

- TA leaders can't see in real time *where* candidates are dropping off in the funnel
- Source channel ROI is invisible — teams don't know if LinkedIn or Referrals yield better hires
- Time-to-hire varies wildly by department with no benchmarking in place
- DEI commitments are tracked at hire stage only — not across the full funnel
- Data quality issues in HR systems go undetected until they cause reporting errors

**This project simulates the data infrastructure and analytics layer** that a Global TA
Intelligence team would build to solve all five of these problems — combining Python-based
data engineering with an interactive multi-page dashboard.

---

## 🎯 Project Objectives

1. Build a **clean, reproducible data pipeline** from raw HR data using Python
2. Engineer a **realistic 5-stage recruiting funnel** with industry-calibrated conversion rates
3. Produce **5 aggregated, dashboard-ready CSV outputs** covering the full TA reporting surface
4. Deliver an **interactive analytical dashboard** with visual depth and business-grade metrics
5. Demonstrate **DEI tracking across the funnel** — not just at the hire stage
6. Implement a **data quality audit layer** with anomaly detection and completeness scoring

---

## 🗂️ Repository Structure

```
ta-intelligence-dashboard/
│
├── TA_Intelligence_Dashboard_DataLayer.ipynb   # Full Python data pipeline (Google Colab)
│
├── ta_dashboard_outputs/                        # All 5 exported CSVs
│   ├── funnel_data.csv                          # Stage-by-stage conversion rates
│   ├── source_data.csv                          # Yield and hire rate by source channel
│   ├── time_to_hire.csv                         # Median days to hire by department
│   ├── dei_data.csv                             # Gender breakdown across funnel stages
│   └── data_quality_report.csv                  # Completeness scores + anomaly flags
│
└── README.md
```

---

## 🧱 Tech Stack

| Layer | Tool |
|-------|------|
| Data Engineering | Python 3 · Pandas · NumPy |
| Data Simulation | Custom funnel logic with seeded randomisation |
| Visualisation (EDA) | Matplotlib · Seaborn |
| Notebook Environment | Google Colab |
| Dashboard | Google AI Studio (Gemini) |
| Deployment | Netlify |
| Version Control | GitHub |

---

## 📂 Dataset

**Source:** [IBM HR Analytics Employee Attrition Dataset](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset)  
**Records:** 1,470 employee records · 35 columns  
**License:** Open / Public domain for educational use

The IBM dataset was chosen because it mirrors the kind of structured HR data found in
enterprise ATS and HRIS systems — departments, job levels, tenure, attrition — making it
ideal as a proxy for a real TA dataset.

> ⚠️ The recruiting funnel (Application → Screen → Interview → Offer → Hire) is **synthetically
> engineered** on top of the IBM data using calibrated industry conversion rates. This is
> clearly documented in the notebook and is standard practice in portfolio TA analytics projects.

---

## ⚙️ Data Pipeline — How It Works

The Colab notebook (`TA_Intelligence_Dashboard_DataLayer.ipynb`) runs a 7-section pipeline:

### Section 1 | Imports & Setup
Loads all required libraries, sets a fixed random seed (`42`) for reproducibility, and
configures display and plot settings.

### Section 2 | Load Raw Data
Downloads the IBM HR dataset from a public GitHub mirror. Falls back to a structurally
identical synthetic dataset if the network is unavailable. No Kaggle credentials required.

### Section 3 | Exploratory Data Analysis (EDA)
Read-only analysis of the raw data — distributions, null values, constant columns, and
key TA-relevant fields. No data is modified here.

### Section 4 | Data Cleaning
- Drops constant/meaningless columns (`EmployeeCount`, `Over18`, `StandardHours`)
- Renames all columns to `snake_case` for consistency
- Encodes binary columns (`attrition`, `overtime`) as integers

### Section 5 | Synthetic Recruiting Funnel
Assigns each employee record a realistic recruiting journey:

- **Source channel**: LinkedIn (35%), Referral (25%), Job Board (20%), Careers Page (12%), Agency (8%)
- **Funnel stage reached**: Application → Screen (40%) → Interview (60%) → Offer (50%) → Hire (85%)
- Referral candidates receive a 15% conversion uplift (industry benchmark)
- `application_date`, `hire_date`, and `days_to_hire` assigned based on department benchmarks

### Section 6 | Feature Engineering
Produces all 5 dashboard-ready aggregations:

- **Funnel data**: Cumulative throughput per stage + conversion rates + drop-off counts
- **Source data**: Total applicants, hired count, hire rate %, avg days to hire per channel
- **Time-to-hire**: Median, average, 75th percentile, min/max by department
- **DEI data**: Gender breakdown at every funnel stage using cumulative throughput (not point-in-time)
- **Data quality report**: Completeness %, null rate, IQR outlier detection, anomaly flags

### Section 7 | Export CSVs
Exports all 5 files to `ta_dashboard_outputs/`. Ready to upload directly to any BI tool
or dashboard platform.

---

## 📊 Dashboard Pages

The live dashboard covers **5 analytical views**:

### 1. 🔽 Hiring Funnel
Visual funnel chart showing candidate drop-off across all 5 stages.  
KPI cards: Total Applications · Total Interviews · Overall Hire Rate  
**Key insight:** 1,470 applications → 188 hires (12.8% overall conversion)

### 2. 📡 Source Effectiveness
Channel-by-channel comparison of applicant volume, hired count, and hire rate.  
**Key insight:** Employee Referral is the highest-quality channel at **18.9% hire rate** —
more than double LinkedIn (8.6%)

### 3. ⏱️ Time to Hire
Median days to hire by department with 75th percentile variance bars.  
**Key insight:** HR hires fastest (31 days median) vs R&D slowest (55 days) —
a 78% difference worth addressing

### 4. 🌍 DEI Metrics
Gender distribution tracked across every funnel stage (not just at hire).  
**Key insight:** Female representation holds steady at ~40% across all stages —
no significant funnel drop-off detected

### 5. 🔍 Data Quality Report
Column-level completeness scores and anomaly detection using IQR bounds.  
**Key insight:** 7 columns flagged — `days_to_hire` and `hire_date` intentionally
sparse (only 12.8% complete — only hired candidates have values, as expected)

---

## 🔢 Key Metrics at a Glance

| Metric | Value |
|--------|-------|
| Total candidates in pipeline | 1,470 |
| Total hires | 188 |
| Overall funnel conversion | 12.8% |
| Best source channel | Employee Referral (18.9% hire rate) |
| Fastest hiring department | Human Resources (31 days median) |
| Slowest hiring department | Research & Development (55 days median) |
| Female representation at hire | ~40% |
| Data columns audited | 37 |
| Anomaly flags raised | 7 |
| Avg dataset completeness | 95.3% |

---

## 💡 Business Value & Use Cases

This project directly maps to the reporting needs of an enterprise TA team:

- **TA Managers** → Track funnel efficiency and identify screening bottlenecks
- **Sourcing Teams** → Allocate budget to highest-yield channels (Referral > LinkedIn)
- **HR Business Partners** → Benchmark time-to-hire and set SLAs by department
- **DEI & People Analytics** → Monitor gender representation across the pipeline, not just at hire
- **Data Governance** → Proactively flag data quality issues before they corrupt reports

---

## 🚀 How to Run the Notebook

1. Open the notebook in Google Colab:  
   [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/18haZB71flZGzLsFQNTViT4iLsXBoKRUf)

2. Click **Runtime → Run all**

3. All outputs will be saved to `ta_dashboard_outputs/`

4. Download the 5 CSVs from the Files panel (left sidebar → right-click → Download)

> No API keys, no Kaggle credentials, no external dependencies beyond standard Python libraries.

---

## 👤 Author

**Vaibhav Kumar**  
Data Analyst  
📍 Paris, France  
🌐 [Portfolio](https://vaibhav-kumar-analyst.netlify.app/) · [LinkedIn](https://www.linkedin.com/in/vaibhav-kumar) · [Dashboard](https://ta-intelligence-dashboard.netlify.app/)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).  
The IBM HR dataset is publicly available for educational and portfolio use.

---

*Built as a portfolio project to demonstrate end-to-end TA analytics capability —
from raw data engineering to published, interactive dashboard.*