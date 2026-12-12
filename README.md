<div align="center"><img src="assets/animated-wave-header.svg" width="100%" alt="Animated Hospital Analytics wave header"/>🏥 Hospital Analytics | Tableau Dashboard
Turning hospital data into clear, actionable operational and financial insights.
<p>
  <img src="https://img.shields.io/badge/BI-Tableau%20Public-1F6F78?style=for-the-badge&logo=tableau&logoColor=white" alt="Tableau Public"/>
  <img src="https://img.shields.io/badge/Data-Microsoft%20Excel-167C5A?style=for-the-badge&logo=microsoftexcel&logoColor=white" alt="Microsoft Excel"/>
  <img src="https://img.shields.io/badge/Project-End--to--End%20Analytics-24445A?style=for-the-badge" alt="End-to-end analytics"/>
</p><p>
  <a href="#project-overview">Overview</a> •
  <a href="#dashboard-experience">Dashboards</a> •
  <a href="#project-workflow">Workflow</a> •
  <a href="#key-analysis-areas">Analysis</a> •
  <a href="#repository-structure">Structure</a>
</p></div>Project overview
Hospitals generate operational and financial data across admissions, departments, patient demographics, billing, and payment activity. Looking at these records in isolation can make it difficult to understand patterns and compare performance.

Hospital Analytics is an end-to-end data visualization project built with Microsoft Excel and Tableau. It transforms a hospital dataset into a collection of interactive visual analyses and four focused dashboards. The goal is to make important trends easier to explore and communicate through a clear, management-oriented story.
Project focus: patient admissions, clinical and demographic patterns, department activity, billing performance, payment status, and monthly trends.

Dashboard experience
The project is organized into four dashboards. Each dashboard answers a different set of business questions.
<!-- Replace these paths with the exact screenshot filenames in your repository. -->
<table>
  <tr>
    <td width="50%" align="center">
      <h3>01 · Executive Overview</h3>
      <a href="screenshots/executive-overview.png">
        <img src="screenshots/executive-overview.png" alt="Executive Overview dashboard screenshot" width="100%"/>
      </a>
      <sub>Hospital performance at a glance — patient and encounter KPIs, monthly admissions, admission type, and revenue trends.</sub>
    </td>
    <td width="50%" align="center">
      <h3>02 · Patient & Clinical Insights</h3>
      <a href="screenshots/patient-clinical-insights.png">
        <img src="screenshots/patient-clinical-insights.png" alt="Patient and Clinical Insights dashboard screenshot" width="100%"/>
      </a>
      <sub>Patient demographics, average length of stay, satisfaction versus billing, and department admission mix.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <h3>03 · Revenue & Financial Operations</h3>
      <a href="screenshots/revenue-financial-operations.png">
        <img src="screenshots/revenue-financial-operations.png" alt="Revenue and Financial Operations dashboard screenshot" width="100%"/>
      </a>
      <sub>Department-level encounters and billing distribution, including payment-status analysis.</sub>
    </td>
    <td width="50%" align="center">
      <h3>04 · Patient Admission & Trends</h3>
      <a href="screenshots/patient-admission-trends.png">
        <img src="screenshots/patient-admission-trends.png" alt="Patient Admission and Trends dashboard screenshot" width="100%"/>
      </a>
      <sub>Monthly admission patterns, discrete year/month comparisons, and encounters versus average stay.</sub>
    </td>
  </tr>
</table>Animated dashboard concept
<img src="assets/dashboard-preview.gif" width="100%" alt="Illustrative animated dashboard preview"/><sub>This animation is a visual illustration for the README. It is not a screenshot and does not display actual hospital records or measured results. The four dashboard screenshots above should be used for the real project visuals.</sub>
Project workflow
The project followed a practical analytics workflow, from understanding the source data to communicating findings.
```mermaid
flowchart LR
    A["Raw hospital dataset<br/>Microsoft Excel"] --> B["Data understanding<br/>Field types & quality checks"]
    B --> C["Data preparation<br/>Date, category & field cleanup"]
    C --> D["Calculated fields<br/>KPIs & analytical measures"]
    D --> E["Worksheet development<br/>Trends, comparisons & distributions"]
    E --> F["Four Tableau dashboards"]
    F --> G["Tableau Story<br/>Guided presentation"]
```
1. Understand the source data
Started with the Raw_Hospital_Data Excel source and reviewed the available patient, encounter, admission, department, date, satisfaction, billing, insurance, and payment fields.
2. Prepare fields for analysis
Reviewed field roles and data types, treated dates and financial measures appropriately, and standardized department naming variations using Tableau grouping/cleanup. Identifier fields were retained as identifiers rather than treated as numeric measures.
3. Build analytical calculations
Created calculated measures for the questions being explored, such as patient and encounter counts, revenue and average bill, length of stay, and readmission-related analysis. The exact calculations in the published workbook are the source of truth.
4. Develop worksheets
Built focused visualizations including monthly trends, admission-type distribution, department comparisons, age-group analysis, length-of-stay comparisons, billing analysis, payment status, and monthly encounter trends.
5. Assemble dashboards and a story
Grouped related worksheets into four dashboards and arranged them into a Tableau Story so viewers can move from an executive summary to patient, financial, and admission-trend analysis.
Key analysis areas
Dashboard	Questions explored	Visual analysis
Executive Overview	What does the overall activity and financial picture look like?	KPI cards, monthly admissions, admission-type donut, revenue and encounter trend
Patient & Clinical Insights	What patient and clinical patterns appear in the data?	Age groups, average length of stay, satisfaction vs. average bill, department heatmap
Revenue & Financial Operations	How are encounters and billing distributed?	Department encounters, billing treemap, payment status
Patient Admission & Trends	How do admissions and encounters change over time?	Monthly area charts, year/month comparison, encounters vs. average stay


Tools & technologies
<p>
  <img src="https://img.shields.io/badge/Tableau-Visualization-1F6F78?style=flat-square&logo=tableau&logoColor=white"/>
  <img src="https://img.shields.io/badge/Microsoft%20Excel-Data%20Source-167C5A?style=flat-square&logo=microsoftexcel&logoColor=white"/>
  <img src="https://img.shields.io/badge/Data%20Analytics-Workflow-24445A?style=flat-square"/>
</p>- Microsoft Excel — source dataset and initial data review.
- Tableau Public / Tableau — calculated fields, worksheets, dashboards, and Story.
- Data visualization — KPI cards, trend charts, distribution charts, heatmap, treemap, and dual-axis analysis.
Repository structure
The structure below is a suggested layout for the README assets. Keep your existing workbook and source files in their current locations; adjust the paths here to match the repository.
Hospital_Analytics_Tableau_Dashboard/
│
├── README.md
├── assets/
│   ├── animated-wave-header.svg
│   └── dashboard-preview.gif
│
├── screenshots/
│   ├── executive-overview.png
│   ├── patient-clinical-insights.png
│   ├── revenue-financial-operations.png
│   └── patient-admission-trends.png
│
├── data/
│   └── [your Excel source file, if included]
│
└── tableau/
    └── [your Tableau workbook, if included]
How to explore the project
1. Open the Tableau workbook included in this repository, if available.
2. If the workbook uses a local Excel source, update the data connection to the location of the source file.
3. Open the Executive Overview dashboard first.
4. Use the dashboard navigation to explore Patient & Clinical Insights, Revenue & Financial Operations, and Patient Admission & Trends.
5. Follow the Tableau Story for a guided presentation of the analysis.
Important notes
- This project is intended for learning, portfolio demonstration, and data-visualization practice.
- Do not interpret the dataset as live hospital information.
- Readmission-related calculations should be interpreted according to the fields and time logic actually implemented in the workbook; they should not automatically be described as a clinically defined 30-day readmission rate.
- Only add numerical findings after verifying them in the workbook and applying the relevant filters.
- Do not publish identifiable or confidential patient information. Use appropriately anonymized or permitted data.
What this project demonstrates
- Reviewing and preparing a structured dataset for analysis.
- Choosing appropriate dimensions, measures, and chart types.
- Creating calculated fields for operational and financial KPIs.
- Designing multiple dashboards around distinct stakeholder questions.
- Using a Tableau Story to communicate an analytical narrative.
- Presenting a data project with clear documentation and visual evidence.
<div align="center">From raw records to meaningful hospital insights.
Built with Tableau · Documented with GitHub
</div>
