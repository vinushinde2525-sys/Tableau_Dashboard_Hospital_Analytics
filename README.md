<div align="center">

<img src="assets/animations/header.svg" alt="Hospital Analytics: Turning Healthcare Data into Actionable Insights" width="100%">

# Hospital Analytics: Tableau Dashboard Project

**Turning Healthcare Data into Actionable Insights**

![Tableau](https://img.shields.io/badge/Tableau-287F83?style=flat-square&logo=tableau&logoColor=white)
![Microsoft Excel](https://img.shields.io/badge/Microsoft_Excel-173B4D?style=flat-square&logo=microsoftexcel&logoColor=white)
![Data Analytics](https://img.shields.io/badge/Data_Analytics-102A43?style=flat-square)
![Data Visualization](https://img.shields.io/badge/Data_Visualization-72B8C1?style=flat-square)
![GitHub](https://img.shields.io/badge/GitHub-102A43?style=flat-square&logo=github&logoColor=white)

</div>

---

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

---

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

<div align="center"><img src="assets/animations/pipeline.svg" alt="Workflow: Excel dataset, data preparation, Tableau calculations, worksheets, dashboards, insights" width="100%"></div>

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

> **Screenshot not yet added.** Save it as `assets/screenshots/01-executive-overview.png` and place the image tag below.
>
> <!-- <img src="assets/screenshots/01-executive-overview.png" alt="Dashboard 01: Executive Overview" width="100%"> -->

Planned content (to be validated against the screenshot): Total Patients, Total Encounters, Total Revenue, Average Hospital Bill, Monthly Admissions, Admission Type Analysis and Monthly Revenue vs Patient Encounters. Note that a *Monthly Revenue vs Patient Encounter* chart currently appears on Dashboard 03.

---

<a id="d02"></a>
### Dashboard 02: Patient & Clinical Insights
*Patient Demographics & Clinical Performance*

<div align="center">
<img src="assets/screenshots/02-patient-clinical-insights.png" alt="Dashboard 02: Patient and Clinical Insights, with age group vs admission type, average length of stay by department, department admission mix heatmap and satisfaction vs billing scatter" width="100%">
<br><sub><b>Figure 1.</b> Patient and Clinical Insights dashboard</sub>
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
<br><sub><b>Figure 2.</b> Revenue and Financial Operations dashboard</sub>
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
<br><sub><b>Figure 3.</b> Patient Admission and Trends dashboard</sub>
</div>

| Visualization | What it shows | Question it supports |
|---|---|---|
| Monthly Admission Volume Trend | Stacked area of encounters by month, split by admission type | Is monthly volume stable, rising or seasonal? |
| Monthly Admission Trends by Year & Admission Type | Small-multiple area charts for 2023, 2024, 2025 | How do patterns differ year to year? |
| Monthly Patient Encounters vs Average Length of Stay | Two lines over month number (1 to 12) on dual axes | Do busier months coincide with longer stays? |

Filters: Admission Type, Month of Admission, Age Group.

<a id="story"></a>
## Tableau Story

**Not confirmed.** No Story screenshot or workbook was available. The dashboards are connected by navigation buttons, which is visible in the screenshots. If a Tableau Story exists, add its caption sequence and a link here.

<a id="visuals"></a>
## Visual Assets

<div align="center">
<img src="assets/visuals/dashboard-layers.svg" alt="Isometric layer diagram of the four dashboards" width="80%">
<br><sub>Conceptual illustration of the four-dashboard structure. It contains no hospital data.</sub>
</div>

GitHub cannot run Three.js or JavaScript, so the visuals are animated SVGs (header, pipeline, layers). They load quickly and scale cleanly. Heavy 3D GIFs were deliberately not generated.

<a id="value"></a>
## Business Value and Analytical Use Cases

| What the dashboards display | What management could investigate further | Not supported by this data alone |
|---|---|---|
| Encounters by department, admission type, age group and month | Staffing and bed planning around busy periods | Causes of seasonal change |
| Average length of stay by department | Why oncology and neurology stays are longer | Clinical quality or outcomes |
| Revenue and bills by department | Which departments drive revenue | Profitability (costs are not shown) |
| Payment status by department | Where payments are outstanding | Reasons for non-payment |
| Satisfaction vs bill | Whether high-cost departments rate lower | Causation |

<a id="learning"></a>
## Challenges and Learning Outcomes

- Designing four coherent dashboards with a shared header, KPI banner and navigation.
- Choosing chart types suited to comparison, composition and time-series questions.
- Combining dual-axis, heatmap, treemap and small-multiple views.
- *Author to add specific challenges encountered.*

<a id="skills"></a>
## Skills Demonstrated

Tableau dashboard design, interactive filtering and navigation, KPI presentation, calculated fields, dual-axis and small-multiple charts, data storytelling, and healthcare operations analysis.

<a id="limits"></a>
## Limitations and Future Enhancements

**Limitations**

- Currency and units (revenue, bills, length of stay) are not labelled.
- Month order in the revenue chart on Dashboard 03 is not calendar order.
- Dashboard 04's line chart uses month numbers (0 to 13) instead of month names.
- "Nuerology" spelling appears in department labels.
- Age groups sort alphabetically (Under 18 last).
- Readmission, insurance and medication/lab metrics are **not** shown, so they are not claimed.

**Future enhancements:** add units and tooltips, fix sort orders, add a readmission analysis if the data supports it, and publish a live Tableau Public link.

<a id="explore"></a>
## How to Explore the Project

```
assets/
  screenshots/   dashboard images
  animations/    animated SVGs (header, pipeline)
  visuals/       conceptual illustrations
```

Add a Tableau Public link or workbook file here once available.

<a id="author"></a>
## Author

**[Your Name]** · [LinkedIn](#) · [GitHub](#) · [Email](#)
#   T a b l e a u _ D a s h b o a r d _ H o s p i t a l _ A n a l y t i c s 
 
 