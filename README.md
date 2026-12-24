# 📊 HR Analytics Dashboard | Power BI

<p align="center">
  <strong>An Interactive Human Resources Analytics & Employee Attrition Dashboard</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" />
  <img src="https://img.shields.io/badge/Microsoft-Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white" />
  <img src="https://img.shields.io/badge/Data-Analytics-blue?style=for-the-badge" />
</p>

<p align="center">
  <img src="Powerbi_dashboard.jpeg" width="100%" alt="HR Analytics Power BI Dashboard" />
</p>

---

## 📌 Project Overview

The **HR Analytics Dashboard** is an interactive data visualization project developed using **Microsoft Power BI** to analyze employee demographics, workforce distribution, job satisfaction, and employee attrition.

This dashboard transforms raw HR data into meaningful insights through interactive KPI cards, charts, and slicers, helping users explore workforce trends and identify patterns associated with employee attrition.

### 🎯 Project Objectives

- Analyze employee attrition patterns.
- Understand workforce demographics by age and gender.
- Compare department-wise and job role-wise attrition.
- Explore employee job satisfaction levels.
- Monitor key HR performance indicators.
- Enable interactive data exploration using slicers.

---

## 📊 Key Performance Indicators (KPIs)

The dashboard displays the following KPIs based on the currently selected filters (**Male + High School**).

| KPI | Dashboard Value |
|:---|---:|
| Total Employees | 110 |
| Total Attrition | 20 |
| Attrition Rate | 18.18% |
| Active Employees | 90 |
| Average Age | 32 |
| Average Monthly Pay | 5,564 |

<p align="center">
  <img src="KPIs_powerbi.jpeg" width="100%" alt="HR Dashboard KPI Cards" />
</p>

### 📈 Overall Dataset Statistics

The complete dataset contains 1,470 employee records.

| Metric | Value |
|:---|---:|
| Total Employees | 1,470 |
| Employees Left (Attrition = Yes) | 237 |
| Active Employees (Attrition = No) | 1,233 |
| Overall Attrition Rate | 16.12% |

**Note:** The KPI values above represent the filtered dashboard view (Male + High School), whereas the dataset statistics represent all 1,470 employee records.

---

## 📈 Dashboard Analysis & Visualizations

The dashboard provides multiple visual perspectives to understand employee behavior and organizational trends.

| Visualization | Description |
|:---|:---|
| Employees by Age Group & Gender | Analyzes workforce distribution across age groups and gender. |
| Attrition by Age | Explores employee attrition across different age groups. |
| Department-wise Attrition | Compares employee attrition across R&D, Sales, and HR. |
| Attrition Rate by Job Role | Identifies differences in attrition rates across job roles. |
| Job Satisfaction Rating | Examines employee satisfaction levels by job role. |
| Attrition by Education Field | Analyzes attrition across different educational backgrounds. |

<p align="center">
  <img src="Charts & Data Visuals_pb.jpeg" width="100%" alt="HR Analytics Charts and Visualizations" />
</p>

---

## 🎛️ Interactive Filters & Slicers

The dashboard includes interactive slicers that allow users to explore specific employee segments.

**Available Filters:**
- Education
- Gender
- Marital Status
- Business Travel

### Education Filter

<p align="center">
  <img src="Slicers_pb_1.jpeg" width="85%" alt="Education Filter" />
</p>

### Additional Filters

<p align="center">
  <img src="Slicers_pb_2.jpeg" width="85%" alt="Gender, Marital Status and Business Travel Filters" />
</p>

### 🔄 Clear All Slicers

A dedicated **Clear All Slicers** button allows users to reset the applied filters and return to the default dashboard view.

<p align="center">
  <img src="Macro_pb.jpeg" width="85%" alt="Clear All Slicers Button" />
</p>

---

## 🛠️ Tools & Technologies

| Technology | Purpose |
|:---|:---|
| Microsoft Power BI Desktop | Dashboard development and visualization |
| Microsoft Excel | Data source and dataset management |
| Power Query | Data loading and preparation |
| DAX | Measures and analytical calculations, where implemented |

---

## 📂 Repository Structure

```text
HR-Analytics-Dashboard/
│
├── README.md
│
├── HR_Analytics_Dashboard_PowerBi_Project.pbix
│
├── Company_Data_PowerBi_Project.xlsx
│
└── assets/
    ├── Powerbi_dashboard.jpeg
    ├── KPIs_powerbi.jpeg
    ├── Slicers_pb_1.jpeg
    ├── Slicers_pb_2.jpeg
    ├── Charts & Data Visuals_pb.jpeg
    └── Macro_pb.jpeg
```

**Important:** Keep the image filenames and extensions consistent with the actual files uploaded to your repository. The image references in this README must point to the correct locations.

---

## 🚀 How to Run the Project

Follow these steps to explore the dashboard:

1. Clone or download this repository.
2. Install [Microsoft Power BI Desktop](https://www.microsoft.com/en-us/power-platform/products/power-bi/desktop).
3. Open `HR_Analytics_Dashboard_PowerBi_Project.pbix`.
4. If prompted, reconnect the data source using `Company_Data_PowerBi_Project.xlsx`.
5. Navigate through the dashboard and explore the available visualizations.
6. Apply different slicers to analyze specific employee groups.
7. Click **Clear All Slicers** to reset the filters.

**Note:** If the source workbook cannot be located automatically, update the data source path through Power BI Desktop.

---

## 📁 Dataset Information

| Property | Details |
|:---|:---|
| Dataset File | Company_Data_PowerBi_Project.xlsx |
| Worksheet | HR data |
| Total Records | 1,470 |
| Total Columns | 24 |
| Data Category | Human Resources |

The dataset contains employee-related information, including:

- Employee Number
- Attrition
- Business Travel
- Age Group
- Department
- Education Field
- Gender
- Job Role
- Marital Status
- Age
- Monthly Income
- Job Satisfaction
- Work-Life Balance
- Years of Experience

---

## 🔐 Data Privacy

This project is intended for educational, analytical, and portfolio demonstration purposes.

Please ensure that no confidential, personally identifiable, or organization-sensitive information is included when publishing the dataset or project files publicly.

---

## 👨‍💻 Author

**Jahir Mondal**

📍 West Bengal, India

<p align="center">
  <strong>⭐ If you find this project useful, consider giving this repository a star!</strong>
</p>

<p align="center">
  Made with ❤️ using Microsoft Power BI
</p>
