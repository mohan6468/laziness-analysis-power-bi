# Workforce Productivity & Laziness Analysis | Power BI

![Power BI](https://img.shields.io/badge/Tool-Power%20BI-yellow?logo=powerbi)
![DAX](https://img.shields.io/badge/Analysis-DAX-blue)
![Portfolio Project](https://img.shields.io/badge/Status-Portfolio%20Project-informational)

An interactive Business Intelligence project designed to analyze employee productivity, workplace behaviour, and activity patterns using Microsoft Power BI. This project explores the assignment-defined **Laziness Index** for a fictional organization, WorkSmart Pvt Ltd, and transforms workforce activity data into meaningful analytical insights.

> **Important:** "Laziness" is the terminology used in the supplied assignment. The index is an analytical proxy based on recorded activity indicators, not a judgement about an employee's character or effort. Results should always be interpreted in context.

---

## 📊 Dashboard Preview

### 1. Workforce Productivity Overview
![Workforce Productivity Overview](screenshots/dashboard-overview.png)

### 2. HR Insights & Advanced Analytics
![HR Insights](screenshots/hr-insights.png)

### 3. Decomposition Tree
![Decomposition Tree](screenshots/decomposition-tree.png)

---

## 🏢 Business Context

The HR department of WorkSmart Pvt Ltd wants to analyze employee productivity and identify patterns in workplace activity.

The assignment describes 200 employee activity records collected over one month. Each record represents an employee's weekly activity summary.

The project uses Power BI to consolidate employee activity indicators, compare productivity patterns, and help identify areas that may require further HR investigation.

## 🎯 Project Objectives

- Analyze the Laziness Index across different departments.
- Compare employee productivity between WFH and Office work modes.
- Evaluate task completion rates and missed deadlines.
- Examine idle time, break duration, and social media usage.
- Explore relationships between login hours and completed tasks.
- Identify employees and departments requiring further investigation.
- Simulate reduced break time using What-If analysis.

## 🛠️ Technologies Used

| Technology | Application |
|---|---|
| Microsoft Power BI | Interactive dashboard development |
| Power Query | Data cleaning and transformation |
| DAX | Calculated columns, measures and analytical calculations |
| Data Visualization | KPI cards, charts and interactive reports |
| Business Intelligence | Workforce analysis and insight generation |

## 📈 Key Performance Indicators

The assignment specifies the following KPI cards:

- Total Employees
- Average Laziness Index
- Average Completion Percentage
- High Laziness Employees

## 📊 Dashboard Visualizations

The required analytical visuals include:

| Visualization | Purpose |
|---|---|
| Bar Chart | Laziness Index by Department |
| Stacked Column Chart | Work Mode vs Productivity Category |
| Pie Chart | Productivity Category Distribution |
| Scatter Plot | Login Hours vs Tasks Completed |
| Employee Table | Top 10 employees by Laziness Index |
| Slicers | Department, Work Mode and Salary Level |

The scatter plot also uses Social Media Usage as the bubble-size indicator.

## 🚀 Advanced Power BI Features

The assignment includes the following advanced requirements:

- Dynamic Titles using DAX.
- Conditional Formatting for Laziness Index.
- Employee Details Drillthrough.
- Decomposition Tree for analyzing potential laziness drivers.
- What-If Parameter to simulate reduced break time.

## 📑 Productivity Categories

The supplied assignment defines these categories:

| Laziness Index | Productivity Category |
|---|---|
| Below 0.25 | Productive |
| 0.25 – 0.40 | Moderate |
| 0.40 threshold | High Laziness |

The exact comparison operators at the 0.40 boundary should be verified against the DAX implementation.

## 🔍 Business Questions Explored

The project addresses seven analytical questions:

1. Which department has the highest average laziness?
2. Is WFH more associated with laziness?
3. Does salary level impact productivity?
4. What is the relationship between social media usage and missed deadlines?
5. Who are the five most productive employees?
6. Is meeting attendance affecting task completion?
7. Which department needs HR intervention?

Actual findings should be documented after validating the report results.

## 📂 Repository Structure

```text
laziness-analysis-power-bi/
│
├── README.md
├── DESCRIPTION.txt
├── .gitignore
│
├── dashboard/
│   └── Laziness_Analysis.pbix
│
├── documentation/
│   ├── Assignment_Requirements.pdf
│   ├── PROJECT_OVERVIEW.md
│   ├── DASHBOARD_GUIDE.md
│   ├── DATA_DICTIONARY.md
│   └── ANALYTICAL_QUESTIONS.md
│
└── screenshots/
    ├── dashboard-overview.png
    ├── hr-insights.png
    ├── decomposition-tree.png
    └── README.md
```

## 💻 How to Open the Dashboard

1. Navigate to the `dashboard` folder.
2. Download `Laziness_Analysis.pbix`.
3. Open the file using Microsoft Power BI Desktop.
4. Reconnect the dataset if Power BI requests its source location.
5. Refresh the data if the source is available.
6. Explore the report pages, slicers and interactive visualizations.

## 📌 Data and Interpretation Notes

- The assignment describes 200 employee activity records.
- The original assignment requirements are available in the documentation folder.
- Dataset characteristics and calculations should be validated against the actual model.
- Do not publish confidential or personally identifiable employee information.
- State the dataset source and license before redistributing it.
- Correlation between activity indicators does not establish causation.

## 🔮 Future Improvements

- Add verified business findings and recommendations.
- Document important DAX formulas.
- Improve dashboard interactivity and user experience.
- Include a project demonstration video.
- Add further employee productivity analysis.

## 👨‍💻 Author

**Mohana Raghavendra Doppalapudi**

- GitHub: [@mohan6468](https://github.com/mohan6468)
- LinkedIn: Add your LinkedIn profile URL.

---

⭐ If you find this project useful, consider giving this repository a star!

