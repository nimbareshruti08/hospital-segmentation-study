# Hospital Segmentation Study

## Patient & Operations Analytics | Python | Power BI | Data Analysis

An end-to-end healthcare analytics project analysing a fictional four-hospital network in Hyderabad using 500,000 synthetic encounter records from 2022–2024.

The project explores patient behaviour, hospital operations, patient segmentation, financial performance, and data-driven engagement strategies using **Python** for statistical modelling and **Microsoft Power BI** for executive business intelligence.

## Project Objectives

- Audit and clean healthcare encounter data.
- Analyse patient recency, frequency, and monetary value (RFM).
- Apply K-means clustering to identify patient segments.
- Evaluate segment performance and patient migration.
- Analyse hospital bed occupancy and subsequent admissions.
- Develop segment-specific engagement strategies.
- Estimate campaign costs, benefits, and ROI using scenario assumptions.
- Build a multi-page interactive **Power BI** executive dashboard covering Executive Overview, Clinical & Operations, and Financial & Revenue Analytics.

## Tech Stack

- **Data Analysis & Modelling:** Python, Pandas, NumPy, Scikit-learn, Jupyter Notebook
- **Visualization & BI:** Microsoft Power BI (DAX, Star Schema Data Modeling), Matplotlib, Seaborn
- **Data & Reporting:** CSV datasets, PDF & DOCX executive reports

## Project Structure

```text
Hospital-Segmentation-Study/
├── data/
│   ├── raw/
│   └── processed/
├── notebooks/
│   └── 01_Data_Understanding.ipynb
├── reports/
│   └── Hospital_Segmentation_Study_Report_REVISED.docx
├── visualizations/
├── dashboard/
├── 01_Executive_Overview.png
├── 02_Clinical_Operations.png
├── 03_Financial_Revenue.png
├── Hospital_Network_Intelligence_Report.pdf
├── README.md
└── .gitignore
Key Findings
Analysed 500,000 encounter records across four fictional hospitals (118K unique patients).

Identified four actionable patient segments using K-means clustering.

The Established High-Value segment represented 31.37% of patients and generated 51.93% of corrected revenue.

Generated ₹ 3.61bn in total corrected billing (₹ 2.98bn collected at an 82.61% payment collection rate, with ₹ 627.85M outstanding receivables).

Achieved a 94.01% appointment completion rate (470K completed encounters) with an average inpatient length of stay (ALOS) of 4.20 days.

Average hospital bed occupancy was approximately 47.67%–48.79%.

Evaluated patient migration, repeat visits, reactivation, and subsequent admissions.

Developed segment-level engagement plans and scenario-based financial estimates.

Interactive Power BI Dashboard (Hospital Network Intelligence)
A 3-page executive Power BI report built on a dimensional star schema (FactEncounters, DimDate, DimHospital) with interactive Year and Hospital slicers and custom DAX KPIs.

1. Executive Overview
KPIs: 5,00,000 Total Encounters | 118K Unique Patients | ₹ 3.61bn Total Corrected Billing | 82.61% Payment Collection Rate | 47.67% Calculated Occupancy Rate

Highlights: Monthly encounter seasonality, visit-type split (OPD 68.14%, IPD 24.9%, Emergency 6.97%), payer-wise billing breakdown, age-group distribution, and hospital-level revenue ranking.

2. Clinical & Operations
KPIs: 4.20 Days Avg Length of Stay | 94.01% Completion Rate | 470K Completed Encounters | 17K Cancelled | 13K No-Shows

Highlights: Department-wise encounter outcomes, monthly cancellation & no-show trend tracking, hospital-level completion efficiency, and top diagnoses ranked by inpatient length of stay.

3. Financial & Revenue Analytics
KPIs: ₹ 3.61bn Gross Billing | ₹ 228.28M Total GST | ₹ 2.98bn Payment Received | ₹ 627.85M Outstanding Balance | ₹ 7.22K Avg Revenue per Encounter

Highlights: Gross billing vs. cash realization by visit type, collection efficiency (%) across payer categories, monthly billing-to-collection gap, and facility-wise uncollected receivables.

📄 **[View Full 3-Page Power BI PDF Report](Hospital_Network_Intelligence_Report.pdf)** | 📂 **[Download Interactive Power BI File (.pbix)](https://drive.google.com/file/d/11wbrJaC-FT5tNvTgqDb2TtDyH3UFnIYH/view?usp=sharing)**

Methodology
Data understanding and quality assessment

Data cleaning and standardisation

RFM feature engineering

RFM scoring and K-means clustering

Cluster evaluation and profiling

Operational KPI analysis

Patient migration analysis

Campaign cost-benefit modelling

Star-schema data modelling, DAX measure development, and interactive Power BI dashboarding

Important Note
This project uses synthetic data for educational and portfolio purposes. It does not contain real patient records or represent actual hospital performance.

Financial ROI estimates are scenario-based assumptions, not observed results. The subsequent-admission metric is not a validated clinical readmission measure.

Author
Shruti Nimbare

Data Analytics Project
