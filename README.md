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
</div>

## Table of Contents

1. [Project Overview](#overview)
2. [Business Problem and Objectives](#problem)
3. [Dataset Overview](#dataset)
4. [Project Development Journey](#journey)
5. [Data Preparation and Cleaning](#cleaning)
6. [Calculated Fields and KPIs](#kpis)
7. [Dashboard Preview Gallery](#gallery)
   - [Dashboard 01: Executive Overview](#d01)
   - [Dashboard 02: Patient & Clinical Insights](#d02)
   - [Dashboard 03: Revenue & Financial Operations](#d03)
   - [Dashboard 04: Patient Admission & Trends](#d04)
8. [Tableau Story](#story)
9. [Visual Assets](#visuals)
10. [Business Value and Analytical Use Cases](#value)
11. [Challenges and Learning Outcomes](#learning)
12. [Skills Demonstrated](#skills)
13. [Limitations and Future Enhancements](#limits)
14. [How to Explore the Project](#explore)
15. [Author](#author)

<a id="overview"></a>
## Project Overview

An interactive Tableau project that analyzes hospital operations across **patient volume, admissions, departments, length of stay, satisfaction, billing and payment status**. It consists of four linked dashboards with a shared visual identity (healthcare theme, KPI banner, navigation buttons and interactive filters).

Headline figures shown on every dashboard:

| Total Patients | Total Encounters | Total Revenue | Average Hospital Bill |
|:--:|:--:|:--:|:--:|
| **9,821** | **14,878** | **475.87M** | **31,914** |

> Currency and units are not labelled in the dashboards (see [Limitations](#limits)).

<a id="problem"></a>
## Business Problem and Objectives

Hospital managers need to know how many patients are being served, through which admission routes, in which departments, how long they stay, what they are billed, and whether bills are being paid. Spread across raw tables, these answers are hard to see. Dashboards make them quick to explore.

**Objectives**

- Summarize overall hospital activity with headline KPIs.
- Compare admission types, age groups and departments.
- Examine length of stay and its variation across departments.
- Explore billing and payment status by department.
- Track monthly and yearly admission patterns (2023 to 2025 as shown on the dashboards).

<a id="dataset"></a>
## Dataset Overview

The project uses an Excel dataset. The raw file, workbook and README were not available when this document was written, so the details below are limited to what is visible in the dashboards.

| Item | Status |
|---|---|
| Source of the data | **Not confirmed**: add source and licence |
| Row / column count | **Not confirmed** |
| Time coverage | Admission years 2023, 2024, 2025 appear in the dashboards |
| Departments | Dermatology, Neurology, Cardiology, General Medicine, Gynaecology, Oncology, Ortho, Paediatrics (plus an `Unknown` value in the filter list) |
| Admission types | Elective, Emergency, Urgent |
| Age groups | Under 18, 18-30, 31-45, 46-60, Above 60 |
| Measures visible | Patients, Encounters, Revenue, Hospital Bill, Length of Stay, Patient Satisfaction, Payment Status |

<a id="journey"></a>
## Project Development Journey

<div align="center"><img src="assets/animations/workflow.gif" alt="Workflow: Excel, Prepare, Calculate, Worksheets, Dashboards, Insights" width="100%"></div>

| Phase | What happened | Evidence level |
|---|---|---|
| 1. Business understanding | Defined operational and financial questions for hospital management (see above). | Stated |
| 2. Dataset understanding | Reviewed the Excel fields and their meaning. | Fields inferred from dashboards |
| 3. Preparation and cleaning | See [next section](#cleaning). | Partly visible |
| 4. Calculated fields and KPIs | See [KPI section](#kpis). | Partly visible |
| 5. Worksheets | Bar, stacked bar, area, line, dual-axis, heatmap, treemap and scatter charts were chosen to match each question (comparison, composition, trend, distribution). | Visible |
| 6. Dashboards | Four dashboards with KPI banner, filters and navigation buttons. | Visible |
| 7. Tableau Story | See [Tableau Story](#story). | **Not confirmed** |
| 8. Final design | Light-blue healthcare background, teal and cyan palette, serif typography, shared header with ECG/heart/stethoscope artwork, filter panel on the right. | Visible |

<a id="cleaning"></a>
## Data Preparation and Cleaning

Only what can be seen in the dashboards is listed. Other steps should be added by the author.

| Item | Observation |
|---|---|
| Department values | Department names are consistent across dashboards, and the filter in Dashboard 03 includes an `Unknown` category (unchecked there), which suggests missing departments were labelled rather than dropped. |
| Date handling | Admission date is broken into year, month and month number for the trend views. |
| Age bands | Patients are grouped into five age groups. |
| Spelling | "Nuerology" appears on Dashboards 02 and 03 and is displayed that way in the screenshots. |
| Data types, identifiers, validation | **Not verifiable. Author to confirm.** |

<a id="kpis"></a>
## Calculated Fields and KPIs

The workbook was not available, so **no Tableau formulas are reproduced here**. Formulas are never guessed.

| KPI / field | Where it appears | Formula |
|---|---|---|
| Total Patients (9,821) | KPI banner, all dashboards | *To be added from workbook* |
| Total Encounters (14,878) | KPI banner, all dashboards | *To be added* |
| Total Revenue (475.87M) | KPI banner, all dashboards | *To be added* |
| Average Hospital Bill (31,914) | KPI banner, scatter on Dashboard 02 | *To be added* |
| Average Length of Stay | Dashboards 02 and 04 | *To be added* |
| Average Patient Satisfaction | Dashboard 02 scatter | *To be added* |
| Age Group | Dashboards 02 and 04 | *To be added* |

<a id="gallery"></a>
## Dashboard Preview Gallery

Dashboards navigate between each other with on-dashboard buttons, and each has its own filters.

<a id="d01"></a>
### Dashboard 01: Executive Overview
*Hospital Performance at a Glance*

<div align="center">
<img src="assets/screenshots/01-executive-overview.png" alt="Dashboard 01: Executive Overview, with KPI banner, monthly patient admissions line chart, admission type distribution donut and monthly revenue vs patient encounters" width="100%">
<br><sub><b>Figure 1.</b> Executive Overview dashboard</sub>
</div>

| Visualization | What it shows | Question it supports |
|---|---|---|
| KPI banner | Total Encounters 14,878, Average Hospital Bill 31,914, Total Revenue 475.87M, Total Patients 9,821 | How big is the hospital's activity overall? |
| Monthly Patient Admissions | Line chart of admissions per calendar month (January to December), staying roughly between 1,000 and 1,500 on the axis | Is admission volume steady across the year? |
| Admission Type Distribution | Donut chart: Emergency 39.6%, Elective 36.3%, Urgent 24.2% | What is the mix of admission routes? |
| Monthly Revenue vs Patient Encounter | Revenue columns (axis to 40M) with an encounters line on a second axis; months run December to February | Does revenue follow patient volume month to month? |

Filters: Month of Admission (dropdown) and Admission Type (All / Elective / Emergency / Urgent). A navigation button leads to Patient & Clinical Insights.

---

<a id="d02"></a>
### Dashboard 02: Patient & Clinical Insights
*Patient Demographics & Clinical Performance*

<div align="center">
<img src="assets/screenshots/02-patient-clinical-insights.png" alt="Dashboard 02: Patient and Clinical Insights, with age group vs admission type, average length of stay by department, department admission mix heatmap and satisfaction vs billing scatter" width="100%">
<br><sub><b>Figure 2.</b> Patient and Clinical Insights dashboard</sub>
</div>

| Visualization | What it shows | Question it supports |
|---|---|---|
| Patient Age Group vs Admission Type | Stacked bars of encounters per age group, split by Elective / Emergency / Urgent | Which age groups use which admission routes? |
| Average Length of Stay by Department | Horizontal bars, highest to lowest: Oncology 7.184, Neurology 6.091, Ortho 5.217, Cardiology 5.164, General Medicine 3.825, Gynaecology 3.369, Paediatrics 2.797, Dermatology 1.408 (unit not labelled) | Which departments keep patients longest? |
| Department Admission Mix Heatmap | Encounters by department and admission year (2023 to 2025); General Medicine is darkest, rising from 880 to 1,213 to 1,438 | How is activity distributed and changing by department? |
| Department-wise Satisfaction vs Billing | Scatter of average hospital bill against average patient satisfaction (axis 0 to 4) | Is there any visible relation between billing and satisfaction? |

Filters: Admission Type, Total Encounters, Age Group, Departments.

---

<a id="d03"></a>
### Dashboard 03: Revenue & Financial Operations
*Financial Performance & Department Billing*

<div align="center">
<img src="assets/screenshots/03-revenue-financial-operations.png" alt="Dashboard 03: Revenue and Financial Operations, with department encounters, monthly revenue vs encounters, revenue contribution treemap and payment status chart" width="100%">
<br><sub><b>Figure 3.</b> Revenue and Financial Operations dashboard</sub>
</div>

| Visualization | What it shows | Question it supports |
|---|---|---|
| Department-wise Hospital Encounters | Bars per department; labelled values include General Medicine 3,530, Ortho 2,158, Neurology 1,513, Oncology 1,326 | Which departments carry the most volume? |
| Monthly Revenue vs Patient Encounter | Revenue columns with an encounters line on a second axis, by month of year | Does revenue move with patient volume? |
| Department-wise Revenue Contribution | Treemap of revenue share per department | Which departments contribute most revenue? |
| Hospital Payment Analysis Status | Stacked bars of encounters per department, split by status (status legend is not visible in the screenshot) | How are encounters distributed across payment statuses? |

Filters: Departments (including `Unknown`) and a Total Revenue colour scale from 8.97M to 111M.

---

<a id="d04"></a>
### Dashboard 04: Patient Admission & Trends
*Monthly Admissions | Seasonal Patterns | Patient Flow*

<div align="center">
<img src="assets/screenshots/04-patient-admission-trends.png" alt="Dashboard 04: Patient Admission and Trends, with monthly admission volume area chart, trends by year and admission type, and monthly encounters vs average length of stay" width="100%">
<br><sub><b>Figure 4.</b> Patient Admission and Trends dashboard</sub>
</div>

| Visualization | What it shows | Question it supports |
|---|---|---|
| Monthly Admission Volume Trend | Stacked area of encounters by month, split by admission type | Is monthly volume stable, rising or seasonal? |
| Monthly Admission Trends by Year & Admission Type | Small-multiple area charts for 2023, 2024, 2025 | How do patterns differ year to year? |
| Monthly Patient Encounters vs Average Length of Stay | Two lines over month number (1 to 12) on dual axes | Do busier months coincide with longer stays? |

Filters: Admission Type, Month of Admission, Age Group.

<a id="story"></a>

<a id="project-workflow"></a>
4. Project Workflow
<img src="assets/animations/workflow.gif" width="100%" alt="Hospital analytics project workflow">The project follows this analytics sequence:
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

<a id="limits"></a>
## Limitations and Future Enhancements

**Limitations**

- Currency and units (revenue, bills, length of stay) are not labelled.
- Month order in the revenue chart on Dashboard 03 is not calendar order.
- Dashboard 04's line chart uses month numbers (0 to 13) instead of month names.
- "Nuerology" spelling appears in department labels, and the Dashboard 01 navigation button reads "Pateint".
- The Monthly Revenue vs Patient Encounter chart appears on both Dashboards 01 and 03.
- Age groups sort alphabetically (Under 18 last).
- Readmission, insurance and medication/lab metrics are **not** shown, so they are not claimed.

**Future enhancements:** add units and tooltips, fix sort orders, add a readmission analysis if the data supports it, and publish a live Tableau Public link.

<a id="explore"></a>
## How to Explore the Project

```
assets/
  screenshots/   dashboard images
  animations/    animated SVGs (header, workflow, pipeline)
  visuals/       conceptual illustrations
```

Printable copy of the dashboards: [`assets/dashboard-screenshots.pdf`](assets/dashboard-screenshots.pdf).

Add a Tableau Public link or workbook file here once available.

<a id="author"></a>
## Author

**Vinayak Shinde**: Data Analytics | Tableau | Excel

<div align="center">

<a href="https://github.com/vinushinde2525-sys"><img src="assets/icons/github.gif" alt="GitHub profile: vinushinde2525-sys" width="240"></a>
<a href="https://www.linkedin.com/in/vinayak-shinde-930507351/"><img src="assets/icons/linkedin.gif" alt="LinkedIn profile: Vinayak Shinde" width="240"></a>
<a href="https://vinayak-portfolio-application.onrender.com/"><img src="assets/icons/portfolio.gif" alt="Portfolio website" width="240"></a>

</div>

<div align="center"><img src="assets/animations/footer-wave.svg" width="100%" alt="Animated healthcare wave footer">From hospital records to clearer operational insights.

Built with Tableau · Documented with GitHub
</div>