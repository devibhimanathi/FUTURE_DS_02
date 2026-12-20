# Telco Customer Retention & Churn Analysis

> **Project goal:** Help a subscription business understand why customers leave, which segments are at risk, and what actions can improve retention.

![Retention and churn dashboard](dashboard_screenshot.png)

*Interactive dashboard (`dashboard_powerbi_style.html`): clickable filters update every chart and KPI.*

**Future Interns | Data Science & Analytics | Task 2 (2026)** · Tools: Python, Excel, Power BI, HTML/Chart.js

---

## Business problem
A telecom subscription business has lost over a quarter of its customers. Product and retention teams want answers to four questions:
1. Why are customers leaving?
2. Which customer segments are most likely to churn?
3. How long do customers typically stay?
4. What actions can improve retention?

## Key results (7,043 customers)
| Metric | Result |
|---|---|
| Overall churn rate | **26.5%** (1,869 customers) |
| Monthly revenue lost to churn | **$139K, 30.5% of MRR** |
| Share of churners on month-to-month contracts | **89%** |
| Share of churn occurring in the first 12 months | **55%** |
| Churn in first 6 months of tenure | **53%** |
| Month-to-month vs annual contract churn | **42.7% vs 11.3%** (two-year: 2.8%) |
| Fiber optic vs DSL churn | **41.9% vs 19.0%** |
| Electronic check vs autopay churn | **45.3% vs 15-17%** |
| Highest-risk group (month-to-month + fiber + e-check) | **60% churn** (1,307 customers) |
| Churn with vs without tech support (internet users) | **15% vs 42%** |
| Predictive model (gradient boosting) test AUC | **0.84** |

## Dashboard
Filtering the dashboard to month-to-month customers shows how concentrated the problem is:

![Filtered to month-to-month](dashboard_filtered_month_to_month.png)

Customer retention curve (Kaplan-Meier): only 40% of month-to-month customers remain after 48 months, versus 99.6% on two-year plans.

![Retention curve](retention_curve.png)

## Insights and recommendations
1. **Rebuild the first 90 days.** Over half of new customers leave within 6 months. Add check-ins at day 7, 30 and 90, and trigger outreach on early support or billing issues.
2. **Convert month-to-month customers to annual plans** (43% vs 11% churn) with a discount or free add-on at months 3-6.
3. **Bundle tech support and online security**, especially for fiber customers (15% vs 42% churn). This is an association, so validate it with an A/B test.
4. **Investigate fiber service quality and pricing.** 42% churn suggests a value or reliability problem.
5. **Encourage autopay.** Electronic check customers churn at 45%.
6. **Use a churn-risk score** from the model to give retention teams a monthly list of at-risk customers.

Full write-up: [REPORT.md](REPORT.md)

## Method
1. **Cleaning:** converted `TotalCharges` to numeric (11 blank values are new customers with tenure 0, set to 0), encoded churn, created tenure bands, charge bands and an add-on count.
2. **Segmentation:** churn rate and lift versus the 26.5% average across 18 customer dimensions.
3. **Retention and lifetime:** Kaplan-Meier survival curves by contract and internet service. Tenure is used as the time axis because the dataset has no signup dates.
4. **Drivers:** logistic regression (odds ratios) and gradient boosting (permutation importance) on a stratified 75/25 train/test split.
5. **Dashboards:** an interactive HTML dashboard plus Power BI-ready tables and DAX measures.

## Repository structure
```
├── README.md
├── REPORT.md                        Business report and recommendations
├── churn_analysis.py                Cleaning, analysis, modeling, Excel export
├── telco_retention_workbook.xlsx    Segment tables, retention curves, drivers
├── telco_churn_clean.csv            Cleaned dataset
├── dashboard_powerbi_style.html     Interactive dashboard with filters
├── dashboard.html                   Overview dashboard
├── *.png                            Dashboard screenshots and retention curve
├── powerbi/                         Power BI tables, DAX, theme, build guide
└── data/                            Original Kaggle dataset
```

## How to run
```bash
pip install pandas numpy scikit-learn openpyxl
python churn_analysis.py        # expects data/WA_Fn-UseC_-Telco-Customer-Churn.csv
```
Open `dashboard_powerbi_style.html` in any browser to explore the dashboard.

## Limitations
- The dataset is a single snapshot with no calendar dates, so cohorts are defined by tenure and contract rather than signup month.
- There is no churn-reason field. Reasons are inferred from segment differences, not stated by customers.
- Segment differences are associations. Pricing and support effects need experiments to confirm causality.
- Retention estimates beyond about 60 months for month-to-month customers rest on few customers and are noisy.

## Acknowledgements
- Dataset: [Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) (IBM sample data, via Kaggle).
- Internship task: Future Interns, Data Science & Analytics, Task 2 (2026).
- AI tools were used to assist with code and dashboard drafting; analysis and conclusions were reviewed by me.
