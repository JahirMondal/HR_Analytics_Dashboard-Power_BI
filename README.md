<div align="center">

# 📊 HR Analytics Dashboard — Power BI

**An interactive Human Resources analytics dashboard for exploring employee attrition, workforce demographics, job satisfaction, and department-level trends.**

</div>

---

## 📌 Project Overview

This project presents an **HR Analytics Dashboard built with Microsoft Power BI**. It uses an employee dataset to help explore workforce composition and understand patterns associated with employee attrition.

The report includes interactive slicers, KPI cards, and visual analysis across age groups, departments, job roles, education fields, and job satisfaction. The dashboard is designed to let users filter the workforce and examine the resulting metrics.

> **Dashboard screenshot note:** The preview below shows the report with the **Male** and **High School** selections active. The six screenshots referenced in this README should be uploaded to the repository's `assets/` folder using the exact filenames shown in the Repository Structure section.

## 🖥️ Dashboard Preview

![HR Analytics Dashboard](assets/Powerbi_dashboard.webp)

## 🎯 Key Performance Indicators

The dashboard screenshot above shows the following values for its currently selected view (**Male + High School**):

| KPI | Dashboard value |
|---|---:|
| Total Employees | 110 |
| Total Attrition | 20 |
| Attrition Rate | 18.18% |
| Active Employees | 90 |
| Average Age | 32 |
| Average Monthly Pay | 5,564 |

### Dataset-wide context

The supplied Excel workbook contains **1,470 employee records**. Across the full dataset, **237 employees** have `Attrition = Yes` and **1,233** have `Attrition = No`, giving an overall attrition rate of approximately **16.12%**.

| Metric | Full dataset |
|---|---:|
| Employee records | 1,470 |
| Attrition = Yes | 237 |
| Attrition = No | 1,233 |
| Overall attrition rate | 16.12% |

**Important:** The dashboard KPIs and the dataset-wide figures above represent different scopes. The dashboard screenshot is filtered to Male + High School; the dataset-wide figures are calculated from all rows in the Excel source.

![KPI cards](assets/KPIs_powerbi.webp)

## 📈 Dashboard Analysis

The report contains visual sections for:

- **Employees by Age Group & Gender** — workforce distribution across age bands.
- **Attrition by Age** — explores how attrition is distributed across employee ages.
- **Department-wise Attrition** — compares attrition across R&D, Sales, and HR.
- **Attrition Rate by Job Role** — compares attrition rates across job roles.
- **Job Satisfaction Rating** — displays satisfaction ratings by job role.
- **Attrition by Education Field** — compares attrition across education fields.

![Charts and Data Visuals](assets/Charts%20%26%20Data%20Visuals_pb.webp)

## 🎛️ Interactive Filters & Slicers

The dashboard provides interactive controls to filter the report:

- Education
- Gender
- Marital Status
- Business Travel

Use these slicers to explore different employee groups and see how the dashboard visuals and KPI values respond.

### Education filter

![Education slicer](assets/Slicers_pb_1.webp)

### Other slicers

![Gender, marital status and business travel slicers](assets/Slicers_pb_2.webp)

## 🔄 Clear All Slicers

The report includes a **Clear all slicers** button to reset the applied selections and return to an unfiltered view.

![Clear all slicers button](assets/Macro_pb.webp)

## 🧰 Tools & Technologies

| Tool | Purpose |
|---|---|
| Microsoft Power BI Desktop | Dashboard development and data visualization |
| Microsoft Excel | Source dataset |
| Power Query / Power BI data preparation | Data loading and preparation within the report |
| DAX | Power BI measures and calculations, where implemented in the report |

## 🗂️ Repository Structure

Keep the files in the following locations and use the exact screenshot filenames:

```text
HR-Analytics-Dashboard/
│
├── README.md
├── HR_Analytics_Dashboard_PowerBi_Project.pbix
├── Company_Data_PowerBi_Project.xlsx
│
└── assets/
    ├── Powerbi_dashboard.webp
    ├── KPIs_powerbi.webp
    ├── Slicers_pb_1.webp
    ├── Slicers_pb_2.webp
    ├── Charts & Data Visuals_pb.webp
    └── Macro_pb.webp
```

## 🚀 How to Open the Project

1. Download or clone this repository.
2. Install **Microsoft Power BI Desktop**.
3. Open `HR_Analytics_Dashboard_PowerBi_Project.pbix`.
4. If Power BI asks for the source workbook, select `Company_Data_PowerBi_Project.xlsx` from the repository folder.
5. Explore the report using the available slicers.
6. Use **Clear all slicers** to reset the filters.

> The exact data-source path configured inside a PBIX file can depend on the computer where it was created. If Power BI cannot locate the workbook automatically, update the source path in Power BI Desktop to the local copy of `Company_Data_PowerBi_Project.xlsx`.

## 📊 Data Source

**File:** `Company_Data_PowerBi_Project.xlsx`  
**Worksheet:** `HR data`  
**Records:** 1,470 employees  
**Columns:** 24

The source includes fields such as employee number, attrition, business travel, age group, department, education field, gender, job role, marital status, age, monthly income, job satisfaction, work-life balance, and years of experience.

## 🔐 Data & Privacy

This repository is intended for project demonstration and learning. Review the source workbook before publishing it publicly. Remove or anonymize any personal, confidential, or organization-sensitive information before sharing.

## 👨‍💻 Author

**Jahir Mondal**  
AI/ML Undergraduate | Python Developer

- **GitHub:** [JahirMondal](https://github.com/JahirMondal)
- **LinkedIn:** [Jahir Mondal](https://www.linkedin.com/in/jahir-mondal-667865326)

---

<div align="center">

**If you find this project useful, consider giving the repository a ⭐**

</div>
