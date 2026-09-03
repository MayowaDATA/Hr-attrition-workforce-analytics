# HR Workforce Attrition & Retention Analytics
Human Resources & People Analytics Report

**Author:** Mayowa Adeboye  
**Role:** Data Analyst  
**Date:** September 2026  

---

## Project Background

Managing voluntary turnover and workforce retention is a critical operational priority for enterprise leadership. Unplanned attrition drives up recruitment overhead, compromises project delivery timelines, and leads to institutional knowledge drain. This project evaluates an organizational workforce dataset of **1,470 employees**[cite: 5]. The objective was to design a multi-page Power BI dashboard suite to uncover the primary drivers of employee departures across demographic profiles, compensation structures, department tiers, and workplace wellness indicators[cite: 5].

---

## Dashboard Previews

### 1. Navigation Hub
![HR Attrition Dashboard](images/hr_attrition_dashboard.png)

### 2. Workforce Demographics
![Workforce Demographics](images/workforce_demographics.png)

### 3. Turnover Analysis I: Department & Role Vulnerability
![Turnover Analysis 1](images/turnover_analysis_1.png)

### 4. Turnover Analysis II: Compensation & Career Levels
![Turnover Analysis 2](images/turnover_analysis_2.png)

### 5. Employee Wellness & Workplace Sentiment
![Employee Wellness](images/employee_wellness.png)

---

## Project Objectives

- **Data Engineering:** Ingest, clean, and categorize multi-variable HR records covering 1,470 employees[cite: 5].
- **Demographic Profiling:** Quantify attrition patterns across age cohorts, gender splits, marital status, and home-to-work commute distances[cite: 5].
- **Department & Role Diagnostics:** Pinpoint high-turnover departments, vulnerable job roles, and the impact of business travel frequency[cite: 5].
- **Compensation & Career Analysis:** Evaluate pay disparities, overtime burdens, and career level tenure in relation to staff departures[cite: 5].
- **Wellness & Sentiment Assessment:** Measure how job involvement, environmental satisfaction, work-life balance, and performance ratings correlate with resignation rates[cite: 5].

---

## Datasets

- **`HR_Attrition_Data.csv`** – Tabular HR records containing employee demographics, department details, job levels, compensation metrics, survey feedback, and attrition statuses[cite: 5].
- **`Hr Attrition.pbix`** – Complete compiled Power BI Desktop model featuring interactive drill-through pages, custom navigation, and DAX analytical measures.

---

## Data Engineering & Modeling

1. **Extraction & Transformation**
   - Cleaned demographic, survey, and compensation columns using Power Query.
   - Grouped continuous numeric variables into analytical bins: `Age (groups)`, `DistanceFromHome (groups)`, and `YearsInCurrentRole` intervals[cite: 5].
   - Categorized qualitative Likert survey scores into readable rating groups (`EnvironmentSatisfaction`, `RelationshipSatisfaction`, `JobInvolvement`)[cite: 5].

2. **Measure Formulations (DAX)**
   - **Total Headcount:** Evaluated total organizational workforce (**1,470 employees**)[cite: 5].
   - **Total Attrition:** Aggregated overall departures (**237 departures**, reflecting a **16.12% attrition rate**)[cite: 5].
   - **Active Headcount:** Computed retained staff (**1,233 active employees**)[cite: 5].
   - **Financial Averages:** Calculated baseline pay benchmarks, including **Average Monthly Income ($6.50K)** and **Average Hourly Rate ($65.89)**[cite: 5].
   - **Tenure Metrics:** Tracked company retention averages, yielding an **Average Working Years of 11.28 years**[cite: 5].

---

## Key Findings

- **Workforce Overview:** Out of 1,470 total employees, **237 departed** (16.12% turnover), leaving 1,233 active staff[cite: 5].
- **Gender Discrepancy:** Male employees accounted for **63.3% of total attrition** (150 departures) versus **36.7%** for female employees (87 departures)[cite: 5].
- **Age & Marital Dynamics:**
  - Turnover heavily concentrated within early-to-mid career groups: **31–45 years** (103 departures) and **18–30 years** (100 departures), whereas senior staff aged **46–60 years** experienced only 34 departures[cite: 5].
  - **Single employees** recorded the highest attrition count (120 total: 73 male, 47 female), significantly higher than married (84) or divorced (33) personnel[cite: 5].
- **Departmental & Role Impact:**
  - **Research & Development** suffered the highest volume loss with **133 departures (56.12%)**, followed by **Sales** with **92 departures (38.82%)**, while **Human Resources** accounted for **12 departures (5.06%)**[cite: 5].
  - Leading roles affected included **Sales Executives** (57), **Research Scientists** (47), and **Laboratory Technicians** (46 male, 16 female)[cite: 5]. Conversely, **Research Directors** (2) and **Managers** (5) had the lowest turnover[cite: 5].
- **Career Level & Pay Gaps:**
  - Attrition was overwhelmingly concentrated at **Entry Level** (143 departures, ~60.3%) and **Junior/Associate** levels (52 departures), compared to only 5 departures each at Senior and Executive tiers[cite: 5].
  - An inverse relationship was identified between monthly income and turnover: lower-earning technical and sales roles had the highest departure counts[cite: 5].
- **Overtime & Workload:** Staff required to work **OverTime** experienced higher turnover (**127 departures**) compared to those without overtime demands (**110 departures**)[cite: 5].
- **Wellness & Disengagement:** Staff with **Moderate** to **Low** job involvement made up the vast majority of departures, while **72 exiting staff** cited being "Very Dissatisfied" with their work environment[cite: 5].

---

## Recommendations

1. **Restructure Entry-Level Pathways:** Target retention programs, structured mentorship, and milestone bonuses toward staff in their first 1–3 years to stem the 60%+ turnover occurring at entry levels[cite: 5].
2. **Rebalance Workload & Overtime:** Re-evaluate overtime dependency across R&D and Sales teams; sustained overtime directly correlates with elevated departure rates[cite: 5].
3. **Review Baseline Pay Bands:** Adjust compensation scales for core operational roles (Laboratory Technicians, Research Scientists, and Sales Representatives) where low compensation correlates with high turnover velocity[cite: 5].
4. **Early Warning Sentiment Tracking:** Integrate quarterly pulse checks on employee environment satisfaction and job involvement to identify flight risks before resignations occur[cite: 5].

---

## Tools & Techniques

- **Business Intelligence:** Microsoft Power BI Desktop, DAX, Power Query
- **Data Modeling:** Star Schema, Dimensional Modeling, Relationship Management
- **Visualizations:** Donut Charts, Horizontal Bar Charts, Clustered Column Charts, Funnel Charts, Line & Clustered Charts, KPI Cards[cite: 5]
- **Documentation:** Markdown, Technical Project Reporting

---

## Project Files

- **`Hr Attrition.pbix`** – Complete multi-page interactive Power BI dashboard
- **`HR_Attrition_Data.csv`** – Standardized workforce dataset
- **`Hr_AttritionDashboard.png`** – High-resolution overview navigation page
- **`Demographics.png`** – Demographic breakdown report preview
- **`Turnover_Analysis1.png`** – Department and role turnover analysis preview
- **`Turnover_Analysis2.png`** – Career level and compensation analysis preview
- **`Employee Wellness.png`** – Employee sentiment and wellness analysis preview

---

## How to View

1. Download **`Hr Attrition.pbix`** directly from this repository.
2. Open the file in **Power BI Desktop** to navigate through the dashboard pages and interact with slicers.

---

## Contact

**Mayowa Adeboye**  
📧 Email: adeboyemayowa86@gmail.com  
🔗 LinkedIn: [linkedin.com/in/mayowaadeboye](https://linkedin.com/in/mayowaadeboye)  

## Repository Link
[View Project on GitHub](https://github.com/MayowaDATA/hr-attrition-workforce-analytics)
