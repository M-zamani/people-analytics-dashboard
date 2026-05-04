# People Analytics Dashboard — Workforce Attrition & DEI Metrics

![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-PostgreSQL-336791?logo=postgresql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

> End-to-end people analytics pipeline: exploratory data analysis, attrition segmentation, and a Power BI HR dashboard with DEI benchmarking aligned to SHRM reporting standards.

---

## Project Overview

People analytics is one of the fastest-growing analytics disciplines across Finance, Healthcare, Government, and Tech in Canada and the USA. This project uses the IBM HR Analytics Employee Attrition dataset to build a complete analytics workflow from raw data to a boardroom-ready dashboard.

---

## Key Findings

| Insight | Detail |
|---|---|
| Overall attrition rate | 16.1% |
| Highest-risk tenure band | 2-4 years (2.3x the attrition rate of 10+ year employees) |
| Top attrition predictor | Overtime (38% attrition vs. 10% for non-overtime) |
| Gender pay gap identified | ~8% in Sales and R&D |
| Departments with highest attrition | Sales (20.6%), HR (19.0%), R&D (13.8%) |

---

## Tools & Technologies

| Layer | Tool |
|---|---|
| Exploratory data analysis | Python (pandas, matplotlib, seaborn) |
| Statistical testing | Python (SciPy — chi-square, t-tests) |
| Data segmentation | SQL (GROUP BY, CASE, window functions) |
| Dashboard | Power BI (DAX measures, bookmarks, conditional formatting) |

---

## Methodology

### 1. EDA (`01_eda.ipynb`)
- Distribution analysis of all 35 features
- Attrition rate by department, tenure, age, gender, overtime, salary band
- Key visual: attrition rate heatmap — tenure x department

### 2. Statistical Testing (`02_statistical_tests.ipynb`)
- Chi-square tests on categorical attrition drivers
- T-tests on monthly income by gender per department

### 3. SQL Segmentation

```sql
SELECT
  department,
  CASE
    WHEN years_at_company < 2  THEN '0-1 years'
    WHEN years_at_company < 5  THEN '2-4 years'
    WHEN years_at_company < 10 THEN '5-9 years'
    ELSE '10+ years'
  END AS tenure_band,
  COUNT(*) AS total_employees,
  SUM(CASE WHEN attrition = 'Yes' THEN 1 ELSE 0 END) AS attritions,
  ROUND(
    100.0 * SUM(CASE WHEN attrition = 'Yes' THEN 1 ELSE 0 END) / COUNT(*), 1
  ) AS attrition_rate_pct
FROM hr_employees
GROUP BY 1, 2
ORDER BY 1, attrition_rate_pct DESC;
```

### 4. Power BI Dashboard (SHRM-aligned)
- Page 1: Executive Summary — attrition KPI, headcount waterfall
- Page 2: Attrition Deep-Dive — tenure matrix, department comparison
- Page 3: DEI Metrics — gender representation, pay equity, promotion rates
- Page 4: Retention Policy Brief — stakeholder narrative

---

## Dataset

- **Source:** [IBM HR Analytics — Kaggle](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset)
- **Rows:** 1,470 employees, 35 features
- **Note:** Fully fictional dataset created by IBM data scientists

---

## How to Run

```bash
git clone https://github.com/M-zamani/people-analytics-dashboard.git
cd people-analytics-dashboard
pip install -r requirements.txt
jupyter notebook notebooks/01_eda.ipynb
```

---

## Skills Demonstrated

- EDA with Python (matplotlib, seaborn)
- Statistical hypothesis testing (chi-square, t-tests)
- SQL segmentation for HR data
- DEI metrics and SHRM-aligned workforce reporting
- Power BI DAX and conditional formatting

---

## Author

**Mahmoud Zamani**
[LinkedIn](https://linkedin.com/in/yourprofile) · [GitHub](https://github.com/M-zamani)