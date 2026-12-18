Workforce Productivity & Laziness Analysis | Power BI

[![Power BI](https://img.shields.io/badge/Tool-Power%20BI-yellow?logo=powerbi)](https://powerbi.microsoft.com/)
[![DAX](https://img.shields.io/badge/Analysis-DAX-blue)](https://learn.microsoft.com/en-us/dax/)
[![Status](https://img.shields.io/badge/Status-Portfolio%20Project-informational)]()

An interactive Power BI project designed to explore employee work patterns, productivity indicators, idle time, break time, and the assignment-defined **Laziness Index** for a fictional organization, WorkSmart Pvt Ltd.

> Important: “Laziness” is the label used in the supplied assignment. It is an analytical proxy based on recorded activity indicators, not a judgement about an employee's character or effort. Interpret results in context and avoid using a single metric for employment decisions.

Dashboard preview

Add screenshots exported from your own Power BI report to the `screenshots/` folder, then uncomment or update the image links below.

<!--
![Workforce Productivity Overview](screenshots/dashboard-overview.png)
![HR Insights and Advanced Analytics](screenshots/hr-insights.png)
![Decomposition Tree](screenshots/decomposition-tree.png)
-->

Screenshots are not included yet. Replace this note with images captured from the final PBIX report.*

Business context

The supplied assignment describes an HR analytics use case for WorkSmart Pvt Ltd. The stated objective is to analyze employee productivity and identify patterns associated with higher idle time and lower task completion. The assignment describes 200 employee weekly activity records collected over one month.

Project objectives

- Compare the Laziness Index across departments.
- Examine productivity categories by work mode (WFH / Office).
- Review task completion, idle time, break time, and social-media usage indicators.
- Explore relationships between login hours, tasks completed, and missed deadlines.
- Support HR investigation with employee-level and decomposition analysis.
- Explore a reduced-break-time scenario using a What-If parameter, if enabled in the report.

Tools and skills

- Power BI Desktop — report design and interactive visualizations
- Power Query — data import and preparation (as applicable in the PBIX)
- DAX — calculated columns, measures, dynamic titles, and scenario calculations (as implemented)
- Data storytelling — translating workforce metrics into questions for HR review

Report pages

The uploaded PBIX contains these report pages:

1. Workforce Productivity Overview — overview page for workforce productivity metrics.
2. HR Insights & Advanced Analytics — deeper HR-oriented analysis.
3. Decomposition Tree — decomposition-tree analysis page.

The exact visuals and interactions should be reviewed in Power BI Desktop.

Assignment-defined analytical scope

The assignment asks for the following KPI cards:
- Total Employees
- Average Laziness Index
- Average Completion %
- High Laziness Employees

It also specifies:
- Laziness Index by Department (bar chart)
- Work Mode vs Productivity Category (stacked column)
- Productivity Category Distribution (pie chart)
- Login Hours vs Tasks Completed, with Social Media Usage as bubble size (scatter plot)
- Top 10 employees by Laziness Index (table)
- Department, Work Mode, and Salary Level slicers

Advanced tasks listed in the assignment include a DAX dynamic title, conditional formatting, an employee details drillthrough page, a decomposition tree, and a What-If parameter for reduced break time.

Productivity category thresholds

The supplied assignment states these categories:
- Productive: index below 0.25
- Moderate: 0.25 to 0.40
- High Laziness: 0.40 is shown as the high-laziness threshold in the assignment

The assignment wording at the 0.40 boundary is not fully explicit. Confirm the exact comparison operators used in the PBIX DAX before interpreting employees whose index equals 0.40.

Repository contents

Laziness-analysis-power-bi/
├── README.md
├── DESCRIPTION.txt
├── .gitignore
├── dashboard/
│   └── Laziness_Analysis.pbix
├── documentation/
│   ├── Assignment_Requirements.pdf
│   ├── PROJECT_OVERVIEW.md
│   ├── DASHBOARD_GUIDE.md
│   ├── DATA_DICTIONARY.md
│   └── ANALYTICAL_QUESTIONS.md
└── screenshots/
    └── README.md

How to open the dashboard

1. Download `dashboard/Laziness_Analysis.pbix`.
2. Open it using Microsoft Power BI Desktop.
3. If Power BI requests a source file, reconnect the dataset using the correct local source path.
4. Refresh the data if the source is available.
5. Review all report pages and interact with the slicers and visuals.

Data and interpretation notes

- The assignment describes 200 records; validate the actual row count in the final model.
- The supplied assignment PDF is included in `documentation/`.
- Do not publish confidential or personally identifiable employee data.
- If the dataset is synthetic or generated for practice, state that clearly in the repository.
- Add the dataset's source and license before publishing it separately.
- Validate DAX definitions and report outputs in Power BI before using numerical claims in a portfolio or interview.

Future improvements

- Add final dashboard screenshots.
- Document the exact Laziness Index and Task Completion % DAX expressions.
- Add a concise findings section with verified values from the report.
- Include a data-source note and dataset license.
- Add a short demo video or GIF showing report interactions.

Author

Mohana Raghavendra Doppalapudi

- GitHub: [@mohan6468](https://github.com/mohan6468)
- LinkedIn: Add your LinkedIn profile URL here.


If you find this project useful, consider giving the repository a ⭐.
