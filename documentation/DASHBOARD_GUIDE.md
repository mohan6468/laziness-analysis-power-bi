Dashboard Guide

The uploaded Power BI file contains the following report pages:

1. Workforce Productivity Overview
The PBIX page metadata identifies this as the first report page. Use it as the starting point for the report's workforce-level overview. Review the KPI cards, department comparisons, work-mode breakdowns, and other visuals present in the actual report.

2. HR Insights & Advanced Analytics
This page is named in the PBIX metadata. Use it to inspect the report's deeper analytical views and HR-oriented comparisons.

3. Decomposition Tree
This page is named in the PBIX metadata. Use the decomposition tree to explore how the selected measure can be broken down by available dimensions. The interpretation depends on the fields configured in the visual.

Interactions to test
- Change each slicer and verify that relevant visuals respond.
- Select a department or work mode and inspect the resulting KPI changes.
- Check tooltips and cross-filtering between visuals.
- Test employee-level drill through if configured.
- Test the What-If parameter and confirm which measure(s) respond.
- Confirm conditional formatting uses the intended threshold logic.

Before publishing
1. Open the PBIX in Power BI Desktop.
2. Refresh or reconnect the source if required.
3. Confirm all visuals load without errors.
4. Verify the DAX measures and calculated columns.
5. Capture clean screenshots of each report page.
6. Add the screenshots to `screenshots/` and update the image links in the root README.
7. Record only findings that are directly supported by the report.
