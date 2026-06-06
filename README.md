# 👥 HR Attrition Analytics Dashboard | Power BI

> **Analyzing employee attrition patterns across 1,470 employees using Power BI and DAX — identifying high-risk segments, satisfaction drivers, and retention opportunities from the IBM HR Analytics dataset.**


## 📌 Project Overview

Employee attrition is a critical cost and continuity challenge for organizations. This project presents a multi-page interactive **HR Attrition Analytics Dashboard** built in Power BI, analyzing workforce turnover across departments, job roles, overtime status, age groups, and satisfaction levels using the IBM HR Analytics dataset (Kaggle).

The dashboard is designed for HR professionals and business leaders who need to move from gut-feel retention decisions to data-backed workforce strategy.

---

## 🎯 Business Objective

The dashboard is built to answer five critical HR questions:

- What is the overall attrition rate and how does it compare to retention?
- Which departments and job roles carry the highest attrition risk?
- How does overtime, salary, and promotion delay drive employee exits?
- Which employee segments — by age, marital status, and travel frequency — are most vulnerable?
- What satisfaction and environment factors predict turnover?

---

## 📂 Dataset Overview

| Attribute | Details |
|---|---|
| **Source** | IBM HR Analytics Employee Attrition & Performance — [Kaggle](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset) |
| **File** | `HR_Analytics_Data.csv` |
| **Records** | 1,470 employees |
| **Columns** | 35 features |
| **Target Variable** | `Attrition` (Yes / No) |

### Key Columns

| Column | Description |
|---|---|
| `Attrition` | Whether the employee left (Yes/No) |
| `Department` | Sales / Research & Development / Human Resources |
| `JobRole` | 9 distinct roles (Sales Executive, Research Scientist, etc.) |
| `MonthlyIncome` | Monthly salary (₹1,009 – ₹19,999) |
| `OverTime` | Whether the employee works overtime (Yes/No) |
| `JobSatisfaction` | Satisfaction score (1 = Low, 4 = High) |
| `EnvironmentSatisfaction` | Workplace environment rating (1–4) |
| `WorkLifeBalance` | Work-life balance rating (1–4) |
| `YearsAtCompany` | Total tenure in years |
| `YearsSinceLastPromotion` | Years elapsed since last promotion |
| `YearsWithCurrManager` | Tenure under current manager |
| `BusinessTravel` | Non-Travel / Travel_Rarely / Travel_Frequently |
| `MaritalStatus` | Single / Married / Divorced |
| `EducationField` | Life Sciences / Medical / Marketing / Technical / HR / Other |
| `Age` | Employee age (18–60) |
| `PerformanceRating` | Performance rating (1–4) |

---

## 🛠️ Tools Used

| Tool | Purpose |
|---|---|
| **Power BI Desktop** | Dashboard design, data modeling, multi-page report layout |
| **Power Query (M)** | Data cleaning, column transformation, type standardization |
| **DAX** | Attrition rate, retention rate, high-risk employee %, new hire attrition %, custom KPI measures |
| **IBM HR Dataset (CSV)** | Source data |

---

## 📊 Dashboard Features

### Dashboard Title: *HR Attrition Analytics Dashboard*
*Source: IBM HR Analytics Dataset, Kaggle*

---

### Page 1 — Main Analytics Dashboard

**KPI Cards (Header Row)**

| Metric | Value |
|---|---|
| Total Employees | **1,470** |
| Attrition Rate | **16.12%** |
| Avg Monthly Salary | **₹6,503** |
| Overtime % | **28.30%** |
| Avg Years in Job | **4.23** |
| Avg Job Satisfaction | **2.73** |

**Visual 1 — Job Role Distribution** *(Bar Chart)*
Count of employees per job role, with Sales Executive (326) and Research Scientist (292) as the top two roles.

**Visual 2 — Educational Background** *(Pie Chart)*
Distribution of employees across education fields: Life Sciences (606), Medical (464), Marketing, Technical Degree, HR, and Other.

**Visual 3 — Attrition Rate by Department** *(Bar Chart)*
Department-level attrition rates with exact labels:
- Sales: **20.63%**
- Human Resources: **19.05%**
- Research & Development: **13.84%**

**Visual 4 — Attrition Rate by Overtime** *(Horizontal Bar Chart)*
- Overtime = Yes: **30.53%**
- Overtime = No: **10.44%**

**Visual 5 — Job & Environment Satisfaction Matrix** *(Cross-tab Table)*
Attrition rates broken down by Job Level (1–4) and Job Satisfaction (1–4), showing that Level 1 employees with the lowest satisfaction have the highest attrition (38%).

**Slicers (Left Panel)**
Monthly Income range slider · Salary Hike % · Job Level · Experience · Last Promotion · Educational Level · Clear All Slicers button

**Key Insights Panel** *(Built directly in dashboard)*
- Sales and R&D have the highest attrition, above HR (gap ~5–6%)
- Employees with overtime have attrition rate as high as ~30%
- Low salary combined with overtime results in the highest attrition (~58%)
- Role mismatch (technical employees in Sales/HR) drives >20% attrition in those groups
- Higher job levels and salary hikes correlate with increased overtime and attrition, indicating workload pressure at senior levels

**Suggestions Panel** *(Built directly in dashboard)*
- Implement structured promotion and clear career growth paths
- Reduce overtime dependency through better workload and resource balancing
- Strengthen role-to-skill matching in hiring and internal transfers

---

### Page 2 — KPI Metrics Page

**Full KPI grid with 21 measures:**

| KPI | Value |
|---|---|
| Total Employees | 1,470 |
| Total Attrition | 237 |
| Active Employees | 1,233 |
| Attrition Rate | 16.12% |
| Retention Rate | 83.88% |
| Overtime Employees | 416 |
| New Hire Attrition | 75 |
| Attrition Overtime Count | 127 |
| Attrition Overtime % | 30.53% |
| Average Monthly Salary | ₹6,503 |
| Average Tenure (Years) | 7.01 |
| Avg Job Satisfaction | 2.73 |
| Avg Years Since Promotion | 2.19 |
| Overtime % | 28.30% |
| New Hire Attrition % | 5.10% |
| High Risk Employees | 107 |
| High Risk Employee % | 7.28% |
| High Performer Attrition | 37 |
| Avg Years with Manager | 4.12 |
| Avg Year in Job | 4.23 |
| Attrition Promotion Delay | 42 |
| Avg Age | 37 |
| Max Age | 60 |

---

## 📈 Key Metrics / KPIs

| KPI | Value |
|---|---|
| **Overall Attrition Rate** | 16.12% |
| **Retention Rate** | 83.88% |
| **Total Employees** | 1,470 |
| **Employees Who Left** | 237 |
| **Active Employees** | 1,233 |
| **Overtime Attrition Rate** | 30.53% |
| **Non-Overtime Attrition Rate** | 10.44% |
| **High Risk Employees** | 107 (7.28%) |
| **High Performer Attrition** | 37 |
| **New Hire Attrition** | 75 (5.10%) |
| **Attrition with Promotion Delay** | 42 |
| **Highest Attrition — Department** | Sales (20.63%) |
| **Highest Attrition — Job Role** | Sales Representative (39.76%) |
| **Highest Attrition — Age Group** | 18–25 years (35.77%) |

---

## 🔍 Analysis Performed

### 1. Departmental Attrition Analysis
Compared attrition rates across all three departments — Sales (20.63%), HR (19.05%), and R&D (13.84%) — to identify where retention risk is concentrated.

### 2. Job Role Risk Ranking
Ranked all 9 job roles by attrition rate: Sales Representatives (39.76%) and Laboratory Technicians (23.94%) emerged as the highest-risk roles.

### 3. Overtime Impact on Attrition
Measured the attrition gap between overtime and non-overtime employees — a 20-point difference (30.53% vs. 10.44%), flagged as a primary organizational risk.

### 4. Age Group Vulnerability Analysis
Segmented employees into five age bands. The 18–25 group showed the highest attrition at 35.77%, nearly double the 26–35 group (19.14%).

### 5. Satisfaction Matrix Analysis
Built a cross-tabulation of Job Level × Job Satisfaction to show how attrition concentrates among Level 1 employees with the lowest satisfaction scores (38%).

### 6. Education Field Attrition
Analyzed attrition by education background: HR (25.93%) and Technical Degree (24.24%) graduates leave at higher rates than Life Sciences or Medical graduates.

### 7. Marital Status Analysis
Single employees show the highest attrition (25.53%), more than double that of divorced employees (10.09%).

### 8. Business Travel Impact
Frequent travelers exit at 24.91% — more than 3× the non-traveling employee rate (8.00%).

### 9. High-Risk & High-Performer Segmentation
Built custom DAX measures to identify 107 high-risk employees (7.28%) and track the 37 high performers who left — a critical metric for talent retention planning.

### 10. Promotion Delay Tracking
Identified 42 attrition cases linked to promotion delays, surfacing career stagnation as a measurable driver of voluntary exits.

---

## 💡 Business Insights

> *All insights are strictly derived from the dataset and dashboard visuals. No assumptions have been made.*

**📌 Overtime is the single strongest attrition signal.**
Employees working overtime leave at 30.53% — nearly 3× the rate of non-overtime employees (10.44%). With 416 employees (28.3%) on overtime, this represents an active organizational risk.

**📌 Sales department carries disproportionate attrition burden.**
At 20.63%, Sales attrition is 6.79 percentage points above R&D — and Sales Representatives specifically exit at 39.76%, the highest rate of any job role in the dataset.

**📌 Young employees (18–25) are the most at-risk cohort.**
The 18–25 age group shows a 35.77% attrition rate — nearly double the next highest group — pointing to onboarding quality, career clarity, and early engagement as key intervention areas.

**📌 Role-skill mismatch amplifies attrition in technical staff.**
Technical employees placed in Sales or HR roles drive >20% attrition in those groups, suggesting that misaligned hiring is a structural contributor to turnover.

**📌 Low salary combined with overtime is the highest-risk profile.**
The combination of low monthly income and overtime status results in attrition of approximately 58% — a compounding effect that neither factor produces alone.

**📌 Single employees leave at more than twice the rate of divorced employees.**
Single employees: 25.53% attrition vs. divorced: 10.09% — indicating that life-stage and social anchoring factors influence retention decisions beyond job-related variables.

**📌 Frequent business travel triples attrition risk.**
Travel_Frequently employees leave at 24.91% vs. 8.00% for non-travelers — a 16.91 percentage point gap that signals travel burden as an underweighted retention factor.

**📌 High performers are not immune to attrition.**
37 high-performing employees left — a talent loss that carries compounding costs beyond headcount replacement, including knowledge drain and productivity decline.

---

## 🧠 Skills Demonstrated

```
Data Analysis         → Segmentation and pattern analysis across 35 variables, 1,470 records
DAX / Measures        → 21 custom KPIs including high-risk %, new hire attrition %, promotion delay count
Power Query           → Data type standardization, column transformations, null handling
Data Modeling         → Clean relational structure enabling cross-filter interactivity
Visual Storytelling   → Two-page dashboard: executive summary + detailed KPI grid
HR Analytics          → Attrition risk modelling, retention analysis, workforce segmentation
Business Intelligence → Decision-oriented layout designed for HR and leadership stakeholders
Reporting             → Insight and Suggestions panels embedded directly within the dashboard
```

---

## 🚀 Project Outcome

This dashboard provides HR teams and business leaders with a centralized, evidence-based view of workforce attrition across all major organizational dimensions. By quantifying the overtime attrition gap (30.53% vs. 10.44%), identifying Sales Representatives as the highest-risk role (39.76%), and surfacing the 18–25 age cohort as the most vulnerable segment (35.77%), the dashboard transforms attrition from a reactive problem into a measurable, manageable one.

The KPI Metrics page — with 21 custom DAX measures including high-risk employee %, new hire attrition %, and promotion delay count — demonstrates the depth of analytical thinking beyond surface-level charts, making this dashboard applicable to real HR planning and retention strategy.

---

## 📁 Repository Structure

```
hr-attrition-analytics-powerbi/
│
├── 📊 HR_Analytics_Report.pbix              # Power BI dashboard file
├── 📄 HR_Analytics_Data.csv                 # Source dataset (1,470 records, 35 columns)
├── 📸 screenshots/
│   ├── Hr_Attrition_Dashboard.png           # Page 1 — Main Analytics Dashboard
│   └── KPI_Metrics.png                      # Page 2 — KPI Metrics Grid
└── 📝 README.md
```

> 💡 **To view the dashboard:** Download `HR_Analytics_Report.pbix` and open with [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free).

---

## 👩‍💼 About Me

**Kajal Tiwari**
MBA (Business Analytics & HR) | Fresher Data & HR Analyst

I am a final-year MBA student specializing in Business Analytics and Human Resource Management, building a portfolio at the intersection of people data and business intelligence. My focus is on translating raw data into decisions — using SQL, Power BI, and Excel to solve real HR and business problems.

📌 **Technical Skills:** Power BI · SQL (SSMS) · Excel · DAX · Power Query · Data Visualization  
📌 **Domain Skills:** HR Analytics · Workforce Planning · Attrition Analysis · Talent Retention · MIS · Reporting



*This project is part of my Data & HR Analytics portfolio. Dataset source: IBM HR Analytics — Kaggle. Used for educational and portfolio purposes only.*
⭐ If you found this project useful, feel free to explore the dashboard and repository.
