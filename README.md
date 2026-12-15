# Healthcare-Analytics-PowerBI
An interactive Healthcare Analytics Dashboard built using Power BI, Excel and DAX.
# 🏥 Healthcare Analytics Dashboard using Power BI

## AIM

To develop an interactive Healthcare Analytics Dashboard using Microsoft Power BI to analyze hospital performance, patient visits, department-wise revenue, and billing information.

## PROJECT OVERVIEW

This project focuses on analyzing healthcare data and transforming raw hospital records into meaningful business insights through interactive visualizations.

The dashboard helps understand patient demographics, hospital encounters, revenue trends, department performance, and insurance coverage.

## TOOLS USED

- **Microsoft Power BI** – Dashboard development and visualization
- **Microsoft Excel** – Dataset storage and preparation
- **DAX** – Calculations and KPI creation
- **Data Modeling** – Star Schema

## DATASET DESCRIPTION

The project uses a synthetic healthcare dataset created for learning and analytical purposes.

The Excel workbook contains 9 sheets:

1. README
2. Key_Map
3. Relationships
4. Dim_Patient
5. Dim_Doctor
6. Dim_Department
7. Dim_Date
8. Fact_Encounters
9. Fact_Billing

**Dataset Details:**
- 500 Patients
- 35 Doctors
- 10 Departments
- 2,500 Hospital Encounters
- 2,500 Billing Records
- Date Range: January 2024 – December 2025

## DATA MODEL

A Star Schema data model was implemented to organize the healthcare data.

Dimension Tables:
- Dim_Patient
- Dim_Doctor
- Dim_Department
- Dim_Date

Fact Tables:
- Fact_Encounters
- Fact_Billing

Relationships were established using primary keys and foreign keys with one-to-many cardinality.

## DEVELOPMENT STEPS

**STEP 1: Data Import**

Imported the healthcare Excel workbook into Microsoft Power BI.

**STEP 2: Data Preparation**

Reviewed the tables, checked the data types, and prepared the data for analysis.

**STEP 3: Data Modeling**

Created relationships between dimension tables and fact tables using unique keys.

**STEP 4: DAX Measures**

Created measures to calculate important healthcare KPIs.

**STEP 5: Dashboard Development**

Designed interactive visualizations to analyze hospital performance, patient visits, and billing insights.

## KEY DAX MEASURES

**Total Patients**
```dax
Total Patients =
DISTINCTCOUNT(Fact_Encounters[Patient_Key])
```

**Total Encounters**
```dax
Total Encounters =
DISTINCTCOUNT(Fact_Encounters[Encounter_ID])
```

**Total Billing**
```dax
Total Billing =
SUM(Fact_Billing[Total_Charge])
```

**Average Visit Duration**
```dax
Average Visit Duration =
AVERAGE(Fact_Encounters[Visit_Duration_Minutes])
```

## DASHBOARD HIGHLIGHTS

- Total Patients and Hospital Encounters
- Department-Wise Revenue Analysis
- Monthly Revenue Trends
- Payment Status Distribution
- Gender-Wise Patient Analysis
- Insurance Coverage Analysis
- Average Visit Duration

## DASHBOARD OUTPUT

Add your actual Power BI dashboard screenshot here.

<img width="922" height="540" alt="image" src="https://github.com/user-attachments/assets/28fbba43-2d8b-45df-af35-748b2f6aff6d" />


## RESULT

Successfully developed an interactive Healthcare Analytics Dashboard using Microsoft Power BI. The project helped transform healthcare data into meaningful visual insights and strengthened practical knowledge of data modeling, DAX, and data visualization.

## PROJECT STRUCTURE
```text
Healthcare-Analytics-PowerBI/
│
├── Dataset/
│   └── Healthcare_Analytics_Star_Schema.xlsx
│
├── PowerBI/
│   └── Healthcare_Analytics.pbix
│
├── Dashboard/
│   └── Dashboard.png
│
├── README.md
│
└── SQL/
    └── Analysis_Queries.sql
```

