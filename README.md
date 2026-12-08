# Workforce Analytics and Attrition Study

## 📌 Project Overview

This project focuses on analyzing workforce data and understanding employee attrition patterns using **Tableau**.

The objective is to transform employee data into meaningful HR insights, identify departments and workforce segments with higher attrition, understand recorded reasons for employee exits, and provide practical recommendations to improve employee retention.

The project includes an interactive Tableau dashboard with workforce KPIs, department-wise attrition analysis, overtime impact, salary analysis, job-role analysis, and key business recommendations.

## 🎯 Business Objectives

- Monitor overall workforce strength and employee attrition.
- Identify departments with higher employee attrition rates.
- Analyze the relationship between overtime and employee attrition.
- Understand the major recorded reasons for employee exits.
- Compare average salary across departments.
- Support HR teams in developing data-driven employee retention strategies.

## 📊 Dashboard Preview

![Workforce Analytics Dashboard](workforce_attrition_dashboard_preview.png)

## 📈 Key Performance Indicators

| KPI | Value |
|---|---:|
| Total Employees | 500 |
| Active Employees | 400 |
| Former Employees | 100 |
| Overall Attrition Rate | 20% |

## 🔍 Key Dashboard Features

### 1. Workforce Overview
- Total employee count
- Active employee count
- Former employee count
- Overall attrition rate

### 2. Department-wise Attrition Analysis
- Compares attrition rates across departments.
- Helps identify departments requiring greater retention attention.

### 3. Attrition by Reason
- Examines the recorded reasons behind employee exits.
- Highlights career growth as an important area for HR attention.

### 4. Salary Analysis
- Compares average employee salaries across departments.
- Includes department-level filtering for focused analysis.

### 5. Overtime Attrition Analysis
- Compares attrition rates between employees working overtime and those not working overtime.
- Helps identify potential workforce retention risks associated with overtime.

### 6. Attrition by Job Role
- Compares employee attrition across different job roles.
- Helps identify roles that may require further investigation.

## 💡 Key HR Insights

1. **Department Risk:** Operations has the highest attrition rate at 25.64%, while IT has the lowest at 14.62%.

2. **Overtime Impact:** Employees working overtime have an attrition rate of 32.95%, compared with 12.96% among employees not working overtime.

3. **Top Attrition Reason:** Career Growth is the leading recorded attrition reason, accounting for 34 employees.

## 💼 Business Recommendations

- **Reduce Overtime Pressure:** Review overtime practices and workload distribution to reduce employee burnout.
- **Improve Career Growth:** Introduce clear career progression paths, internal promotion opportunities, and professional development programs.
- **Focus on Operations:** Investigate workload, management practices, and employee satisfaction in the Operations department.
- **Strengthen Retention:** Conduct employee feedback sessions to understand attrition reasons and improve employee retention strategies.

## 🧮 Calculated Fields

The project uses Tableau calculated fields to derive important workforce metrics.

**Attrition Count**
```text
IF [Employment Status] = "Former" THEN 1
ELSE 0
END
```

**Attrition Rate**
```text
SUM([Attrition Count]) / COUNTD([Employee ID])
```

These calculations support employee attrition measurement and department-level analysis.

## 🛠️ Tools and Technologies

- Tableau Desktop
- Microsoft Excel
- Data Cleaning and Preparation
- Calculated Fields
- KPI Development
- Data Visualization
- Dashboard Design
- HR Analytics
- Business Insights and Recommendations

## 📁 Repository Structure

```text
Workforce-Analytics-and-Attrition-Study/
│
├── README.md
├── Workforce_Analytics_and_Attrition_Study.twbx
└── workforce_attrition_dashboard_preview.png
```

## 🚀 How to Use This Project

1. Clone or download this repository.
2. Download the Tableau packaged workbook (`.twbx`).
3. Open the workbook using Tableau Desktop.
4. Explore the dashboard and its visualizations.
5. Use available filters to examine workforce metrics and attrition patterns.

## 📚 Skills Demonstrated

- HR and Workforce Analytics
- Data Analysis
- Data Visualization
- Tableau Calculated Fields
- KPI Development
- Attrition Analysis
- Dashboard Development
- Business Intelligence
- Analytical Thinking
- Data-Driven Decision Making

## 📌 Project Purpose

This project demonstrates how business intelligence and data visualization can help organizations understand employee attrition, identify workforce risks, and make informed HR decisions.

**Developed as part of my Data Analytics and Business Intelligence portfolio.**
