<div align="center"><img src="assets/animations/hospital-wave-header.gif" width="100%" alt="Animated Hospital Analytics header">Hospital Analytics
Interactive Tableau Dashboard Project
Turning Healthcare Data into Actionable Insights
<p>
  <img src="https://img.shields.io/badge/Tableau-287F83?style=for-the-badge&logo=tableau&logoColor=white" alt="Tableau">
  <img src="https://img.shields.io/badge/Microsoft_Excel-173B4D?style=for-the-badge&logo=microsoftexcel&logoColor=white" alt="Microsoft Excel">
  <img src="https://img.shields.io/badge/Data_Analytics-102A43?style=for-the-badge" alt="Data Analytics">
  <img src="https://img.shields.io/badge/Data_Visualization-72B8C1?style=for-the-badge" alt="Data Visualization">
</p>
Overview · Workflow · Dashboards · Insights · How to Run
</div>Table of Contents
1. Project Overview
2. Business Objectives
3. Dataset
4. Project Workflow
5. Data Preparation
6. KPIs and Analysis
7. Dashboard Gallery
8. Business Questions
9. Skills Demonstrated
10. Limitations and Future Improvements
11. Explore the Project
12. Author
<a id="project-overview"></a>
1. Project Overview
Hospital Analytics is an interactive Tableau project that explores hospital operations through patient volume, admissions, departments, length of stay, patient satisfaction, billing, and payment status.

The analysis is organized into four connected dashboards. Each dashboard focuses on a different management perspective while maintaining a consistent visual design, KPI banner, filters, and dashboard navigation.
Project snapshot
Total Patients	Total Encounters	Total Revenue	Average Hospital Bill
9,821	14,878	475.87M	31,914


These figures are transcribed from the current dashboard documentation. The currency and measurement units are not labelled in the dashboard and should be confirmed before interpreting or comparing monetary values.

<a id="business-objectives"></a>
2. Business Objectives
The project aims to make key hospital operations easier to explore and understand.
- Monitor headline patient, encounter, and billing measures.
- Compare admission types, age groups, and departments.
- Examine average length of stay across departments.
- Explore department-level revenue and payment status.
- Review monthly and yearly admission patterns.
<a id="dataset"></a>
3. Dataset
Item	Details
Source	Healthcare_Hospital_Raw_Dataset.xlsx
Tableau workbook	Hospital Performance & Healthcare Analytics Dashboard.twbx
Time coverage shown	2023, 2024, and 2025
Admission types	Elective, Emergency, Urgent
Age bands shown	Under 18, 18–30, 31–45, 46–60, Above 60
Department labels shown	Dermatology, Neurology, Cardiology, General Medicine, Gynaecology, Oncology, Ortho, Paediatrics; Unknown also appears in a filter


The dataset's original publisher, licence, exact row count, and exact column count are not confirmed in the current project documentation. The data should not be presented as live patient information.

<a id="project-workflow"></a>
4. Project Workflow
<img src="assets/visuals/project-workflow.svg" width="100%" alt="Hospital analytics project workflow">The project follows this analytics sequence:
1. Understand the questions — identify operational and financial areas to explore.
2. Review the source data — inspect the Excel dataset and the fields used in the analysis.
3. Prepare the data — review department labels, dates, and age categories.
4. Build Tableau worksheets — create comparisons, distributions, and time-series views.
5. Assemble dashboards — organize the worksheets into four dashboards with filters and navigation.
6. Communicate findings — use the dashboards to support further operational investigation.
<a id="data-preparation"></a>
5. Data Preparation
The dashboard documentation indicates the following preparation and presentation choices:
- Department categories are presented consistently across the views.
- Admission dates are explored at year and month levels.
- Patients are grouped into five age bands.
- An Unknown department value remains available in a dashboard filter.
- The label “Nuerology” appears in the earlier dashboard documentation and should be checked and corrected in the workbook if it is a spelling error.
This section describes the documented dashboard treatment; it is not a complete source-data quality audit.

<a id="kpis-and-analysis"></a>
6. KPIs and Analysis
KPI / measure	Dashboard use
Total Patients	Headline KPI
Total Encounters	Headline KPI and encounter-volume analysis
Total Revenue	Headline KPI and department revenue analysis
Average Hospital Bill	Headline KPI and satisfaction-versus-billing view
Average Length of Stay	Department comparison and monthly trend
Average Patient Satisfaction	Satisfaction-versus-billing view
Admission Type	Admission mix and monthly trends
Payment Status	Department payment analysis


Calculation note: Exact Tableau calculated-field formulas are not listed here because they have not been independently checked against the packaged workbook. Formulas should be copied from the workbook rather than guessed.

<a id="dashboard-gallery"></a>
7. Dashboard Gallery
The four screenshots below are the actual dashboard images to add from Tableau. Save them using the exact filenames and paths shown.
01 · Executive Overview
Hospital Performance at a Glance

This dashboard presents the headline KPIs and an overview of hospital activity, including monthly admissions and admission-type analysis.
02 · Patient & Clinical Insights
Patient Demographics & Clinical Performance

This dashboard explores age-group and admission-type patterns, average length of stay by department, department admission mix, and satisfaction versus billing.
03 · Revenue & Financial Operations
Financial Performance & Department Billing

This dashboard examines department encounter volume, monthly revenue versus encounters, department revenue contribution, and payment status.
04 · Patient Admission & Trends
Monthly Admissions · Seasonal Patterns · Patient Flow

This dashboard explores monthly admission volume, yearly patterns by admission type, and monthly encounters versus average length of stay.
Animated project preview
<img src="assets/animations/dashboard-preview.gif" width="100%" alt="Illustrative animated dashboard preview"><sub>This animation is a visual concept to add movement to the README. It is not a Tableau screen recording and does not represent additional measured data. The four static dashboard screenshots above should remain the primary project evidence.</sub>

<a id="business-questions"></a>
8. Business Questions
Analysis area	Questions the dashboards help explore
Patient volume	How does encounter volume change over time?
Admissions	Which admission types contribute to hospital activity?
Departments	Which departments record higher encounter volume?
Length of stay	Which departments have higher average stays?
Revenue	How is billed revenue distributed across departments and months?
Payments	How are encounters distributed by payment status?
Satisfaction	How do average bill values and satisfaction scores appear together?


These views can help management identify areas for further investigation. They do not, by themselves, establish causes, clinical quality, profitability, or reasons for unpaid bills.

<a id="skills-demonstrated"></a>
9. Skills Demonstrated
- Tableau dashboard development
- Data visualization and exploratory analysis
- KPI presentation
- Interactive filters and dashboard navigation
- Time-series analysis
- Dual-axis charts
- Heatmaps, treemaps, scatter plots, and stacked charts
- Data storytelling and business-focused documentation
<a id="limitations-and-future-improvements"></a>
10. Limitations and Future Improvements
- Add currency and unit labels to all relevant KPIs and charts.
- Verify chronological sorting in the monthly revenue chart.
- Use month names and correct month order in trend charts.
- Check and correct the department spelling “Nuerology” if applicable.
- Verify the formulas and aggregation level of all KPIs in Tableau.
- Document the dataset source, licence, row count, and column count.
- Add a Tableau Public link if the workbook is published online.
<a id="explore-the-project"></a>
11. Explore the Project
Repository files
File	Description
Healthcare_Hospital_Raw_Dataset.xlsx	Excel source dataset
Hospital Performance & Healthcare Analytics Dashboard.twbx	Packaged Tableau workbook
dashboard-screenshots.pdf	Consolidated dashboard screenshots
assets/screenshots/	Individual dashboard screenshots used in this README
assets/animations/	Animated README assets


Open the project locally
1. Clone or download this repository.
2. Open the .twbx file in Tableau Desktop or a compatible Tableau application.
3. If prompted, reconnect the workbook to the included Excel dataset.
4. Start with Executive Overview and use the dashboard navigation and filters to explore the other views.
git clone https://github.com/vinushinde2525-sys/Tableau_Dashboard_Hospital_Analytics.git
<a id="author"></a>
12. Author
Vinayak Shinde
- GitHub
- LinkedIn
- Portfolio
<div align="center"><img src="assets/animations/hospital-wave-footer.gif" width="100%" alt="Animated healthcare wave footer">From hospital records to clearer operational insights.

Built with Tableau · Documented with GitHub
</div>