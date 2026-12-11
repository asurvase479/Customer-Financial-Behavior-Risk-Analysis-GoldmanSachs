# 🏦 Customer Financial Behavior & Risk Analysis (Goldman Sachs)

## Project Overview
This project analyzes customer financial behavior and identifies potential risk indicators using Python. The analysis covers transaction patterns, customer segmentation, account activity, anomaly detection and financial risk assessment to support data-driven decision-making.

## Objectives
- Analyze customer transaction behavior across account types, products, regions and firms.
- Compare credit and debit transaction trends over time.
- Identify top, bottom and dormant accounts.
- Segment customers by activity, balance and transaction volume.
- Detect high-risk and suspicious accounts using statistical methods.
- Test whether balances differ by transaction volume and activity segment.
- Provide actionable business recommendations.

## Dataset Information
The dataset (`goldman_sachs.csv`) contains **800 transactions across 194 accounts** (2023–2024), with no missing values and no duplicate rows.

| Column | Description |
|---|---|
| TransactionID, CustomerID, AccountID | Identifiers |
| AccountType | Credit, Current, Savings, Loan |
| TransactionType | Deposit, Withdrawal, Payment, Transfer |
| Product | Home Loan, Credit Card, Mutual Fund, Personal Loan, Savings Account |
| Firm, Manager, Region | Firm A–E, Manager 1–4, and five regions (Central, East, North, South, West) |
| TransactionDate | Date of the transaction (`dd-mm-yyyy`) |
| TransactionAmount | Transaction value |
| AccountBalance | Balance after the transaction |
| RiskScore | Risk score provided in the data |
| CreditRating | Credit rating (305–849) |
| TenureMonths | Customer tenure in months |

## Tools & Technologies
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- SciPy (`zscore`, `ttest_ind`, `f_oneway`)
- Jupyter Notebook

## Analysis Performed

### 1. Data Cleaning & Preprocessing
- Stripped non-numeric characters from financial fields and converted them to numeric types.
- Converted `TransactionDate` to datetime (day-first format).
- Standardized `AccountType` and `TransactionType` (trimmed whitespace, title case).
- Checked for missing values and duplicates (none found).

### 2. Descriptive Transaction Analysis
- Monthly and yearly credit, debit and net transaction summaries (Deposits are credits; Withdrawals, Payments and Transfers are debits).
- Credit vs. debit trend charts.
- Top and bottom 10 accounts by net inflow.
- Dormant vs. active flagging based on gaps between consecutive transactions.

### 3. Customer Profile Building
- Activity levels based on transaction count: **High (≥10), Medium (5–9), Low (<5)**.
- Four segments based on median balance and median transaction volume: Premium Active, Frequent Transactor, Wealthy Inactive and Basic Customer.
- Profiles for high-net-inflow accounts (top quartile), high-frequency low-balance accounts and accounts with negative or near-zero balances.

### 4. Financial Risk Identification
- **Large withdrawals:** outgoing transactions above the 90th percentile (≈ 89.4K).
- **Overdrafts:** accounts with a negative balance.
- **Balance volatility:** coefficient of variation (CV) per account, with the top quartile flagged as high volatility.
- **Anomaly detection:** IQR and Z-score methods on transaction amounts.
- **Composite risk score:** one point per flag (large withdrawal, overdraft, volatility, anomaly). Accounts with 2+ flags are suspicious; 3+ flags are High Risk.

### 5. Exploratory Data Analysis
- Transaction type and account type distributions.
- Transaction amount by region and by product.
- Transaction amount vs. account balance scatter plot.
- Outlier box plot, risk score histogram and correlation heatmap.

### 6. Hypothesis Testing
- **Welch's t-test** (one-tailed): do high-volume accounts have higher average balances than low-volume accounts?
- **One-way ANOVA:** does average balance differ across High, Medium and Low activity groups?

## Key Findings
- **24 suspicious accounts** (12.4% of 194) had two or more risk flags: 5 High Risk and 19 Medium Risk.
- **49 high-volatility accounts** (25%) were flagged using the top-quartile CV.
- **15 overdraft accounts** and **51 accounts with large withdrawals** were identified.
- **Debits exceeded credits in every month**, producing a continuous net outflow.
  - 2023: credits ≈ 7.25M vs. debits ≈ 21.1M.
  - 2024: credits ≈ 3.23M vs. debits ≈ 9.68M.
- **593 of 800 transactions (74%)** followed a gap long enough to be flagged "Dormant" under the notebook's rule.
- **Low-activity accounts were the largest group** (121 accounts), followed by Medium (70) and High (3).
- **Premium Active** was the largest customer segment (61 accounts), with an average balance of ≈ 83K. **Wealthy Inactive** accounts hold the highest average balance (≈ 94K).
- **Anomalies:** the IQR method found one anomalous transaction (a negative amount of ≈ -30.7K); the Z-score method found none.
- **Weak relationships:** financial fields are almost uncorrelated, and neither hypothesis test was significant (t-test p ≈ 0.37, ANOVA p ≈ 0.94).
- **West** had the highest total transaction amount by region, **Home Loan** the highest by product.

## Business Recommendations
- Monitor High and Medium Risk accounts with automated alerts and direct customer outreach.
- Set controls and review triggers for frequent large withdrawals and overdrafts.
- Re-engage low-activity and dormant customers with targeted campaigns, prioritizing high-balance inactive accounts.
- Use segmentation for personalized offers (e.g., wealth products for Wealthy Inactive, rewards for Frequent Transactors).
- Track outflow trends, volatility and overdraft indicators regularly using periodic dashboards.
- Combine risk level, volatility, balance, credit rating and activity into a layered risk assessment.

## Limitations
- The "Dormant" flag uses a gap of **2 days** (`GapDays >= 2`) rather than two months, so it over-flags. Switching to `>= 60` would match the stated rule.
- Activity thresholds differ between Task 3 (fixed counts of 5 and 10) and Task 6 (quartiles).
- The data contains values outside expected ranges (negative transaction amounts; risk scores below 0 and above 1), and the risk score column is not used in the composite score.
- The dataset looks synthetic and covers only 800 transactions, so findings are illustrative.

## Project Outcome
The project delivers a complete framework for customer financial behavior and risk analysis. Its insights can help financial institutions improve customer engagement, detect risks early and support strategic decisions.

## Repository Structure
```
customer-financial-behavior-risk-analysis/
│
├── data/
│   └── goldman_sachs.csv
├── notebooks/
│   └── Financial_risk_analysis_Goldman_Sachs.ipynb
├── reports/
├── images/
├── README.md
├── requirements.txt
└── .gitignore
```

## Author
**Aishwarya Survase**

Aspiring Data Analyst | Python | SQL | Excel | Power BI
