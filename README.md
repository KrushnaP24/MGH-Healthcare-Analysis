# 🏥 MGH Healthcare Analysis | Power BI Project

## 📌 Project Overview

MGH Healthcare Analysis is a data analytics and business intelligence project focused on analyzing hospital operations, financial performance, patient behavior, and healthcare service utilization.

The project uses a hospital healthcare database containing **100,000+ records** to transform raw data into meaningful business insights through data cleaning, data manipulation, analysis, and interactive Power BI dashboards.

The main objective is to help hospital management understand financial performance, monitor insurance coverage, identify high-cost procedures, analyze patient trends, and improve operational efficiency through data-driven insights.

## 🎯 Project Objectives

- Analyze overall hospital performance and healthcare operations.
- Monitor total claim costs and insurance payer coverage.
- Identify high-cost and frequently performed medical procedures.
- Analyze patient visits and encounter trends.
- Identify patients with repeat encounters within 30 days.
- Understand patient behavior and engagement patterns.
- Generate business insights and recommend actionable improvements.

## 📊 Power BI Dashboards

Explore the interactive dashboards developed using Microsoft Power BI.
![Main Dashboard](./Dashbords/main-dashboard.png)

### 1. Main Dashboard
Provides an overall overview of hospital performance, including key metrics and important KPIs.

![Main Dashboard](./Dashbords/mainpage.png)

### 2. Business Overview Dashboard
Provides insights into hospital financial performance, claim costs, payer coverage, and procedure analysis.

🔗 [View Business Overview Dashboard](PASTE_BUSINESS_OVERVIEW_LINK_HERE)

### 3. Patient & Encounter Analysis Dashboard
Focuses on patient behavior, encounter trends, readmissions, patient recency, and healthcare utilization.

🔗 [View Patient & Encounter Analysis Dashboard](PASTE_PATIENT_ENCOUNTER_LINK_HERE)

### 1. Main Dashboard
Provides a high-level overview of hospital performance through key performance indicators (KPIs) and important healthcare metrics.

### 2. Business Overview Dashboard
Focuses on the financial performance and business operations of the hospital.

**Key Analysis:**
- Total Claim Cost
- Average Claim Cost
- Total Payer Coverage
- Payer Coverage Performance
- Zero Payer Coverage
- High-Cost Procedures
- Frequently Performed Procedures
- Year-wise Cost Trends

### 3. Patient & Encounter Analysis Dashboard
Provides insights into patient behavior, hospital visits, and encounter patterns.

**Key Analysis:**
- Total Patient Encounters
- New vs. Returning Patients
- Encounter Class Distribution
- 30-Day Readmission Analysis
- Patient Recency Analysis
- Average Encounter Duration
- Patient Visit Frequency
- High Claim Cost Patients

## 💡 Key Business Insights

Based on the dashboard analysis, several important business insights were identified.

| Business Metric | Key Finding |
|---|---|
| Total Claim Cost | $101.51 Million |
| Average Claim Cost | $3.64K |
| Total Payer Coverage | $31.10 Million |
| Payer Coverage Percentage | 30.64% |
| Zero Payer Coverage | Approximately 14K encounters |
| Returning Patients | 87.68% |
| New Patients | 12.32% |
| 30-Day Readmissions | 770 cases |
| Ambulatory Encounters | 44.95% |
| Inactive Patients | Approximately 340 |
| Average Encounter Duration | 7 Hours 16 Minutes |

### Recommended Business Actions

- Improve insurance verification and payer coordination.
- Monitor high-cost procedures and healthcare expenses.
- Strengthen patient follow-up processes to monitor repeat encounters.
- Improve appointment scheduling and resource allocation.
- Introduce patient engagement and re-engagement programs.
- Monitor inactive patients and encourage regular health check-ups.

## 🗄️ Database Information

The project uses a relational hospital database containing five related tables.

| Table Name | Description |
|---|---|
| Encounters | Patient visits, encounter types, and healthcare costs |
| Patients | Patient demographic information |
| Procedures | Medical procedures and associated costs |
| Payers | Insurance provider information |
| Organizations | Hospital organization details |

These tables are connected through relevant identifiers to support integrated healthcare analysis.

## 🛠️ Tools & Technologies

| Tool / Technology | Purpose |
|---|---|
| **Microsoft SQL Server** | Data cleaning, data validation, and database management |
| **Python** | Data manipulation and preprocessing |
| **NumPy** | Numerical operations and data processing |
| **Pandas** | Data manipulation, transformation, and analysis |
| **Microsoft Power BI** | Interactive charts, reports, and dashboard development |
| **Power Query** | Data transformation and preparation |
| **DAX** | Creating calculated measures, KPIs, and business metrics |
| **Power BI Data Modeling** | Creating relationships between tables and developing analytical data models |
| **Microsoft Word** | Preparing BRD, Data Quality Report, and Business Insights documentation |

## 🔄 Project Workflow

The project follows a structured data analytics workflow:

1. **Data Source:** Collected hospital healthcare data containing 100,000+ records.
2. **Data Cleaning:** Used Microsoft SQL Server to clean, validate, and prepare the datasets.
3. **Data Manipulation:** Used Python libraries (Pandas and NumPy) for data manipulation and preprocessing.
4. **Data Modeling:** Created relationships between different hospital datasets in Power BI.
5. **Data Analysis:** Used DAX to calculate KPIs and important business metrics.
6. **Data Visualization:** Developed three interactive dashboards using Microsoft Power BI.
7. **Business Insights:** Identified key business insights and prepared recommended actions for hospital management.

## 📁 Project Structure

```text
MGH-Healthcare-Analysis/
│
├── Dashboards/
│   ├── Main Dashboard
│   ├── Business Overview
│   └── Patient & Encounter Analysis
│
├── MGH_Healthcare_Analysis_DQR/
│
├── Business Insights & Recommended Actions Report.docx
│
├── MGH_Healthcare_Analysis_BRD.docx
│
├── PROJECT_REQUIRED_TOOLS.docx
│
└── README.md
```

## 📑 Project Documentation

The repository includes the following supporting documents:

- **Business Requirements Document (BRD):** Defines the project background, business objectives, scope, data sources, and analytical requirements.
- **Data Quality Report (DQR):** Documents data validation and quality checks.
- **Business Insights & Recommended Actions Report:** Highlights important business findings and recommended actions for hospital management.
- **Project Required Tools:** Contains the project tool requirements.

## 📈 Project Outcome

This project demonstrates how raw healthcare data can be transformed into meaningful business insights using SQL Server, Python, and Power BI.

The interactive dashboards provide hospital management with a structured view of financial performance, insurance coverage, patient behavior, and hospital operations.

The analysis helps identify potential financial risks, patient management opportunities, and areas where operational efficiency can be improved.

Through this project, I gained practical experience in data cleaning, data manipulation, data modeling, business analysis, KPI development, and interactive dashboard creation.

---

## 👨‍💻 Author

**Krushna Pawar**

Data Analyst

- LinkedIn: [Krushna Pawar](https://www.linkedin.com/in/krushna-pawar-/)
- GitHub: [KrushnaP24](https://github.com/KrushnaP24)

**Project:** MGH Healthcare Analysis  
**Domain:** Healthcare Analytics  
**Category:** Data Analytics & Business Intelligence

⭐ If you find this project useful, feel free to explore the repository and share your feedback.
