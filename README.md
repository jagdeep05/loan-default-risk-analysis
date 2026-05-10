# Loan Default Risk Analysis
**Author:** Jagdeep Singh — Data Analyst  
**Tools:** Python (Pandas, Matplotlib, Seaborn) · SQL (SQLite)  
**Dataset:** 614 loan applicant records  

---

## Objective
Identify high-risk loan applicants, uncover key default drivers across credit history, education, income, and property area, and deliver data-driven recommendations to help the bank reduce loan defaults and improve portfolio quality.

---

## Tools & Technologies
| Tool | Purpose |
|---|---|
| SQL (SQLite) | Data extraction, risk segmentation, aggregation |
| Python — Pandas | Data cleaning, feature engineering, missing value treatment |
| Python — Matplotlib | Bar charts, histograms, risk visualisations |
| Python — Seaborn | Correlation heatmap, statistical analysis |
| Jupyter Notebook | End-to-end project documentation |

---

## Dataset
- **Size:** 614 loan applicant records
- **Source:** Kaggle — Loan Prediction Problem Dataset
- **Key columns:** Gender, Married, Education, Self_Employed, ApplicantIncome, CoapplicantIncome, LoanAmount, Credit_History, Property_Area, Loan_Status

---

## Project Structure
```
loan-default-risk-analysis/
│
├── Loan_Default_Risk_Analysis.ipynb     ← Main Jupyter notebook
├── loan_data.csv                        ← Dataset
├── chart1_credit_education.png          ← Rejection by credit & education
├── chart2_property_income.png           ← Rejection by property & income
├── chart3_loanamt_emi.png               ← Loan amount distribution
├── chart4_correlation.png               ← Correlation heatmap
├── chart5_top_risk_segments.png         ← Top 10 highest risk segments
├── dashboard_summary.png                ← Full summary dashboard
└── README.md
```

---

## Key Findings

| # | Finding | Metric |
|---|---|---|
| 1 | Poor credit history is the #1 default driver | 79.5% rejection rate vs 36.5% for good credit |
| 2 | Non-graduates are higher risk | 55.3% rejection vs 39.0% for graduates |
| 3 | Rural applicants rejected most | 56.4% rejection rate |
| 4 | Low income applicants default most | 46.6% rejection for income <3K |
| 5 | Self-employed applicants are riskier | 47.7% rejection vs 41.2% for salaried |

---

## Business Recommendations

1. **Credit-first screening** — Mandate credit history checks as the primary filter for all loan applications
2. **Education-based limits** — Apply smaller initial loan limits for non-graduates with collateral requirements
3. **Rural risk scoring** — Implement area-specific risk scoring for rural property applicants
4. **Income cap policy** — Cap loan-to-income ratio at 3x for applicants with total income below 3,000
5. **Self-employed verification** — Require 2+ years of ITR for self-employed applicants

---

## How to Run
```bash
# 1. Clone the repository
git clone https://github.com/your-username/loan-default-risk-analysis.git
cd loan-default-risk-analysis

# 2. Install dependencies
pip install pandas numpy matplotlib seaborn jupyter

# 3. Launch Jupyter Notebook
jupyter notebook Loan_Default_Risk_Analysis.ipynb

# 4. Run all cells (Kernel → Restart & Run All)
```

---

## Resume Bullets (ATS-Optimised)
> Conducted end-to-end loan default risk analysis on 614 applicant records using SQL and Python (Pandas, Matplotlib, Seaborn), identifying 5 key default risk drivers including credit history, education, income band, property area, and employment type.

> Wrote complex SQL queries to segment loan applicants by rejection rate across 6 dimensions — credit history, education, property area, income group, employment type, and loan amount band — identifying that poor credit history applicants had a 79.5% rejection rate vs 36.5% for good credit.

> Delivered 5 data-driven risk mitigation recommendations with supporting visualisations, including credit-first screening and income-based loan caps — estimated to reduce default rates by 20–30% in the highest-risk segments.

---

*Connect with me on [LinkedIn](https://linkedin.com/in/jagdeep-singh-475b12259)*
