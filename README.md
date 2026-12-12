<div align="center"><img src="assets/animations/header.svg" width="100%" alt="Animated Hospital Analytics header with flowing teal and blue waves"/>Hospital Analytics: Tableau Dashboard Project
Turning Healthcare Data into Actionable Insights
<p>
  <img src="https://img.shields.io/badge/Tableau-287F83?style=for-the-badge&logo=tableau&logoColor=white" alt="Tableau"/>
  <img src="https://img.shields.io/badge/Microsoft_Excel-173B4D?style=for-the-badge&logo=microsoftexcel&logoColor=white" alt="Microsoft Excel"/>
  <img src="https://img.shields.io/badge/Data_Analytics-102A43?style=for-the-badge" alt="Data Analytics"/>
  <img src="https://img.shields.io/badge/Data_Visualization-72B8C1?style=for-the-badge" alt="Data Visualization"/>
</p>Project Workflow · Dashboard Gallery · Analysis · Explore Files
</div>Table of Contents
- Project Overview
- Business Problem and Objectives
- Dataset Overview
- Project Development Journey
- Data Preparation and Cleaning
- Calculated Fields and KPIs
- Dashboard Preview Gallery
  - 01 · Executive Overview
  - 02 · Patient & Clinical Insights
  - 03 · Revenue & Financial Operations
  - 04 · Patient Admission & Trends
- Tableau Story
- Business Value and Analytical Use Cases
- Challenges and Learning Outcomes
- Skills Demonstrated
- Limitations and Future Enhancements
- How to Explore the Project
- Author
<a id="overview"></a>
01 · Project Overview
Hospital Analytics is an interactive Tableau project that explores hospital operations across patient volume, admissions, departments, length of stay, satisfaction, billing, and payment status.

The project brings these themes together through four linked dashboards with a shared healthcare-inspired visual identity, KPI banner, navigation buttons, and interactive filters.
At-a-glance dashboard KPIs
Total Patients	Total Encounters	Total Revenue	Average Hospital Bill
9,821	14,878	475.87M	31,914


<sub>These are the figures displayed in the current dashboards. Currency and measurement units are not labelled in the dashboard; see <a href="#limits">Limitations</a>.</sub>

<a id="problem"></a>
02 · Business Problem and Objectives
Hospital managers need to understand how many patients are being served, through which admission routes, in which departments, how long patients stay, what they are billed, and whether bills are being paid.

When these answers are spread across raw records, it can be difficult to identify patterns quickly. The dashboards bring related measures together so users can explore operational and financial questions in one place.

Project objectives
- Summarize hospital activity with headline KPIs.
- Compare admission types, age groups, and departments.
- Examine length of stay and its variation across departments.
- Explore billing and payment status by department.
- Track monthly and yearly admission patterns across 2023–2025, as displayed in the dashboards.
<a id="dataset"></a>
03 · Dataset Overview
The repository contains the Excel source file Healthcare_Hospital_Raw_Dataset.xlsx and the Tableau packaged workbook Hospital Performance & Healthcare Analytics Dashboard.twbx.
Dataset detail	Current documented information
Source file	Healthcare_Hospital_Raw_Dataset.xlsx
Row / column count	Not confirmed in the current project documentation
Time coverage	Admission years 2023, 2024, and 2025 appear in the dashboards
Departments visible	Dermatology, Neurology, Cardiology, General Medicine, Gynaecology, Oncology, Ortho, Paediatrics, and Unknown
Admission types	Elective, Emergency, Urgent
Age groups	Under 18, 18–30, 31–45, 46–60, Above 60
Measures visible	Patients, Encounters, Revenue, Hospital Bill, Length of Stay, Patient Satisfaction, Payment Status


Data source and licence: The original dataset provenance and licence have not yet been confirmed. Do not treat the records as live hospital data.

<a id="journey"></a>
04 · Project Development Journey
<img src="assets/animations/pipeline.svg" width="100%" alt="Animated project workflow from Excel source through preparation, Tableau calculations, worksheets, dashboards and analysis"/>The project follows a practical analytics workflow: understand the business questions, review the dataset, prepare fields, develop views, and assemble the dashboards.
Phase	Work performed / documented	Evidence status
1. Business understanding	Defined operational and financial questions for hospital management.	Documented
2. Dataset understanding	Reviewed fields and meanings represented in the dashboards.	Some fields inferred from dashboard views
3. Preparation and cleaning	Reviewed department labels, date levels, and age bands.	Partly visible
4. Calculated fields and KPIs	KPI values are displayed; formulas are not reproduced because the workbook calculations have not been independently documented here.	Values visible; formulas unverified
5. Worksheet development	Built bar, stacked bar, area, line, dual-axis, heatmap, treemap, and scatter views.	Visible in dashboard documentation
6. Dashboard assembly	Organized the analysis into four linked dashboards with shared KPI banner, filters, and navigation.	Visible
7. Tableau Story	A separate Tableau Story is not confirmed in the current repository documentation.	To be confirmed
8. Visual design	Used a light-blue healthcare background, teal/cyan palette, shared healthcare-themed header, and right-side filter panel.	Visible


<a id="cleaning"></a>
05 · Data Preparation and Cleaning
The following items are documented from the current dashboard views. They should not be interpreted as a complete audit of the source data.
Area	Current observation
Department values	Department labels are used consistently across views. Dashboard 03 includes an Unknown department filter value.
Date handling	Admission dates are viewed by year, month, and month number in trend charts.
Age bands	Patients are grouped into five age categories.
Department spelling	The label “Nuerology” appears in the existing dashboard screenshots/documentation and should be corrected in the workbook if it is a spelling error.
Data types, identifiers, validation	Not verifiable from the README and dashboard screenshots alone.


<a id="kpis"></a>
06 · Calculated Fields and KPIs
The headline values below are visible in the dashboards. The exact Tableau formulas are intentionally not included because they have not been verified from the workbook calculations.
KPI / field	Where it appears	Formula status
Total Patients — 9,821	KPI banner on all dashboards	Not documented
Total Encounters — 14,878	KPI banner on all dashboards	Not documented
Total Revenue — 475.87M	KPI banner on all dashboards	Not documented
Average Hospital Bill — 31,914	KPI banner; Dashboard 02 analysis	Not documented
Average Length of Stay	Dashboards 02 and 04	Not documented
Average Patient Satisfaction	Dashboard 02 scatter plot	Not documented
Age Group	Dashboards 02 and 04	Grouping logic not documented


<a id="gallery"></a>
07 · Dashboard Preview Gallery
The repository currently includes a consolidated dashboard image document: [dashboard-screenshots.pdf](dashboard-screenshots.pdf). Open it to inspect the dashboard screenshots.
<div align="center"><a href="dashboard-screenshots.pdf">
  <img src="assets/visuals/dashboard-layers.svg" width="92%" alt="Illustrative layered visualization representing the four-dashboard project"/>
</a>
[Open the dashboard screenshots PDF](dashboard-screenshots.pdf)
</div>
<sub>The animated preview below is a visual illustration of the dashboard layout and project theme. It is not a capture of Tableau, and it does not contain actual hospital records or measured values.</sub>
<img src="assets/animations/dashboard-preview.gif" width="100%" alt="Illustrative animated dashboard preview"/>
<a id="d01"></a>
01 · Executive Overview
Hospital Performance at a Glance

Purpose: Provide a high-level summary of hospital activity and financial performance.

Dashboard elements documented for this view:
- Total Patients
- Total Encounters
- Total Revenue
- Average Hospital Bill
- Monthly Admissions
- Admission Type Analysis
Validation note: The Monthly Revenue vs Patient Encounters chart is documented under Dashboard 03 in the current dashboard description. Confirm its placement in Tableau before changing the dashboard contents in this README.

<a id="d02"></a>
02 · Patient & Clinical Insights
Patient Demographics & Clinical Performance
Visualization	What it shows	Question it supports
Patient Age Group vs Admission Type	Stacked bars of encounters per age group, split by Elective / Emergency / Urgent	Which age groups use which admission routes?
Average Length of Stay by Department	Horizontal bars: Oncology 7.184, Neurology 6.091, Ortho 5.217, Cardiology 5.164, General Medicine 3.825, Gynaecology 3.369, Paediatrics 2.797, Dermatology 1.408	Which departments have the longest average stays?
Department Admission Mix Heatmap	Encounters by department and admission year (2023–2025); General Medicine is documented as rising from 880 to 1,213 to 1,438	How is activity distributed and changing by department?
Department-wise Satisfaction vs Billing	Scatter plot of average hospital bill against average patient satisfaction (axis shown from 0 to 4)	Is there a visible relationship between billing and satisfaction?


Filters documented: Admission Type, Total Encounters, Age Group, Departments.

<sub>Length-of-stay units are not labelled in the dashboard documentation.</sub>

<a id="d03"></a>
03 · Revenue & Financial Operations
Financial Performance & Department Billing
Visualization	What it shows	Question it supports
Department-wise Hospital Encounters	Department bars; visible labels include General Medicine 3,530, Ortho 2,158, Neurology 1,513, Oncology 1,326	Which departments carry the most encounter volume?
Monthly Revenue vs Patient Encounter	Revenue columns and encounters line on a second axis, by month	Does revenue move with encounter volume?
Department-wise Revenue Contribution	Treemap showing revenue contribution by department	Which departments contribute the most revenue?
Hospital Payment Analysis Status	Stacked bars of encounters per department, split by payment status	How are encounters distributed across payment statuses?


Filters documented: Departments (including Unknown) and a Total Revenue colour scale shown from 8.97M to 111M.

<a id="d04"></a>
04 · Patient Admission & Trends
Monthly Admissions · Seasonal Patterns · Patient Flow
Visualization	What it shows	Question it supports
Monthly Admission Volume Trend	Stacked area chart of encounters by month and admission type	Is monthly volume stable, rising, or seasonal?
Monthly Admission Trends by Year & Admission Type	Year-based area views for 2023, 2024, and 2025	How do patterns differ year to year?
Monthly Patient Encounters vs Average Length of Stay	Two lines over month number (1–12) using dual axes	Do busier months coincide with longer stays?


Filters documented: Admission Type, Month of Admission, Age Group.

<a id="story"></a>
08 · Tableau Story
A separate Tableau Story is not confirmed in the current repository documentation. The four dashboards are documented as being connected through on-dashboard navigation buttons.

If a Tableau Story is included in a later workbook version, add its story-point sequence and screenshots here.

<a id="value"></a>
09 · Business Value and Analytical Use Cases
What the dashboards display	What management could investigate further	What the data alone cannot establish
Encounters by department, admission type, age group, and month	Staffing and bed planning around busy periods	Causes of seasonal change
Average length of stay by department	Why some departments have longer average stays	Clinical quality or patient outcomes
Revenue and bills by department	Which departments contribute more revenue	Profitability, because operating costs are not shown
Payment status by department	Where payments are outstanding	Reasons for non-payment
Satisfaction versus bill	Whether higher-bill departments show different satisfaction levels	Causation


<a id="learning"></a>
10 · Challenges and Learning Outcomes
This project provides practical experience in:
- Designing four related dashboards with a shared header, KPI banner, and navigation.
- Selecting chart types suited to comparisons, composition, and time-series questions.
- Combining dual-axis, heatmap, treemap, and year-based area views.
- Organizing multiple operational and financial questions into a guided dashboard experience.
- Documenting analytical observations while distinguishing visible evidence from assumptions.
<a id="skills"></a>
11 · Skills Demonstrated
- Tableau dashboard design
- Data visualization and visual analytics
- KPI presentation
- Calculated-field development (formulas to be documented from the workbook)
- Interactive filtering and dashboard navigation
- Dual-axis and time-series analysis
- Heatmap, treemap, scatter plot, and stacked chart design
- Data storytelling and healthcare operations analysis
<a id="limits"></a>
12 · Limitations and Future Enhancements
Current documented limitations
- Currency and measurement units (revenue, bills, length of stay) are not labelled.
- Month order in the Dashboard 03 revenue chart is not calendar order.
- Dashboard 04's line chart is documented as using month numbers (0–13) rather than month names.
- The department label “Nuerology” appears in the dashboard documentation.
- Age groups are documented as sorting alphabetically, placing Under 18 last.
- Readmission, insurance, and medication/lab metrics are not shown in the documented dashboards and are therefore not claimed here.
- Dataset provenance, licence, row count, column count, and calculation formulas still need confirmation.
Potential next improvements
1. Add clear currency and unit labels to relevant charts and KPI cards.
2. Correct chronological and categorical sort orders.
3. Correct department spelling consistently in the source/workbook.
4. Add richer tooltips and definitions for key measures.
5. Add readmission analysis only if the data fields and methodology support it.
6. Add a Tableau Public link if the workbook is published.
<a id="explore"></a>
13 · How to Explore the Project
The repository contains the source dataset, packaged Tableau workbook, and dashboard screenshot PDF.
File	Purpose
[Healthcare_Hospital_Raw_Dataset.xlsx](Healthcare_Hospital_Raw_Dataset.xlsx)	Excel source dataset
[Hospital Performance & Healthcare Analytics Dashboard.twbx](Hospital%20Performance%20%26%20Healthcare%20Analytics%20Dashboard.twbx)	Packaged Tableau workbook
[dashboard-screenshots.pdf](dashboard-screenshots.pdf)	Consolidated dashboard screenshots


To explore locally:
1. Clone or download this repository.
2. Open the .twbx packaged workbook in Tableau Desktop or a compatible Tableau application.
3. If Tableau requests a data connection, locate the included Excel dataset and reconnect it.
4. Open the Executive Overview dashboard first.
5. Use the dashboard navigation and filters to explore the other dashboard views.
git clone https://github.com/vinushinde2525-sys/Tableau_Dashboard_Hospital_Analytics.git
<a id="author"></a>
14 · Author
Vinayak Shinde
- GitHub
- LinkedIn
- Portfolio
<div align="center"><img src="assets/animations/footer-wave.svg" width="100%" alt="Animated teal and blue footer wave"/>From hospital records to clearer operational insights.
Built with Tableau · Documented with GitHub
</div>