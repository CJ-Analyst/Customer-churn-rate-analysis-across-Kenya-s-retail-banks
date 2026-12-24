# Customer Churn Rate Analysis Across Kenya's Retail Banks

**Author:** Calvin Jared Buluma

## 1. The Problem
Retail banks operating across Kenya serve customers through physical branches and digital channels across different counties, account types, segments, and product holdings. Management needs to understand why customers stop transacting or close their relationships, and which customer groups require focused retention attention.

This project cleans a deliberately messy Kenyan retail-bank customer dataset, identifies the key drivers of churn, prepares engineered features for predictive modeling, and sets up reporting for management decision-making[cite: 1].

---

## 2. Data Source
- **File:** `kenya_bank_customer_churn_dirty.csv`[cite: 1]
- **Raw Size:** 2,640 rows × 26 columns[cite: 1]
- **Cleaned Size:** 2,498 unique customer records (after removing 40 duplicate `customer_id` rows and 102 records missing the `churn` target)[cite: 1]
- **Coverage:** Customer demographics, tenure, account type, segment, digital-channel adoption, loan and credit-card holdings, balances, transaction activity, complaints, and churn outcomes across **22 Kenyan commercial banks** and **47 counties**[cite: 1].

---

## 3. Method & Tools
**Tech Stack:**
- **Python** (`pandas`, `numpy`, `matplotlib`, `seaborn`, `re`) — data auditing, cleaning, feature engineering, descriptive statistics, and exploratory data analysis[cite: 1]
- **SQL** — relational querying and cohort aggregation *(planned/integrated in the broader workflow)*
- **Power BI** — interactive management dashboard for retention monitoring[cite: 1]
- **Flask** — lightweight deployment prototype for churn prediction[cite: 1]

**Workflow:**
1. **Data Inspection & Audit:** Identified true nulls alongside hidden placeholder strings (`-`, `N/A`, `null`, `None`, `Not applicable`), duplicate `customer_id` records, inconsistent casings/whitespace, 16 variants of Yes/No flags, and mixed date formats[cite: 1].
2. **Data Cleaning:**
   - Consolidated ~95 raw `bank_name` spellings into canonical bank names and standardized county spellings[cite: 1].
   - Mapped all binary service flags and `churn` into a uniform `Yes` / `No` scheme[cite: 1].
   - Stripped currency prefixes (`KES `) and parsed `avg_monthly_balance_kes`, `monthly_transaction_value_kes`, and `digital_transactions_pct` as numeric types[cite: 1].
   - Resolved mixed date formats across `account_open_date` and `last_transaction_date` using explicit rule-based parsing anchored to a fixed snapshot date (`2026-09-01`)[cite: 1].
   - Handled implausible values (e.g., ages outside 18–100 set to `NaN`, negative tenures corrected) and applied domain rules for missing values (`complaints_last_6mo` → `0`, zero-transaction value → `0.0`)[cite: 1].
3. **Feature Engineering:** Created date features (`account_open_year`, `days_since_last_txn`), ordered lifecycle and value bands (`tenure_group`, `balance_category`, `transaction_value_category`), and engagement metrics (`digital_channel_count`, `product_holding_count`, `avg_value_per_txn_kes`, `complaint_category`)[cite: 1].
4. **Descriptive & Univariate Analysis:** Profiled churn rates across segments, account types, tenure bands, monetary tiers, and complaint levels[cite: 1].

---

## 4. Key Findings
- **Overall Churn Rate:** **21.78%** (544 of 2,498 retained records) — roughly **1 in 5** customer relationships is being lost[cite: 1].
- **Attrition Is Not Limited to Low-Value Accounts:** Churned customers hold nearly the same average monthly balance (**KES 44,079** vs. **KES 44,693** retained) and monthly transaction value (**KES 72,025** vs. **KES 75,810** retained), meaning the bank is losing active, mid-to-high-value clients[cite: 1].
- **Highest-Risk Account Types & Segments:**
  - **Joint Accounts** have the highest churn (**23.87%**), followed by **Youth Accounts** (**22.54%**) and **Fixed Deposits** (**22.08%**)[cite: 1].
  - Excluding unrecorded segments (`Unknown` at **29.60%**), **Private Banking** (**23.40%**), **Retail** (**23.34%**), and **Diaspora** (**23.06%**) churn most frequently, while **SME** (**19.25%**) and **Personal Banking** (**19.11%**) are the most stable[cite: 1].
- **Tenure Peak:** **Established** customers (37–60 months) exhibit the highest churn rate at **26.68%**[cite: 1].
- **Complaints Do Not Drive Churn Directly:** Point-biserial correlation between `complaints_last_6mo` and `churn` is **-0.0109**, suggesting churn is driven more by pricing, rates, or silent defection than formal complaint volume[cite: 1].
- **Retention Baseline:** The most common combination among retained customers is **1 product holding + 1 digital channel** (390 customers, **19.96%** of retained accounts)[cite: 1].

### Visual Highlights

![EDA Univariate Analysis](images/univariate_analysis.png)
![Power BI Churn Dashboard](images/powerbi_dashboard.png)

---

## 5. How to Run the Notebook
   ```bash
   git clone [https://github.com/CJ-Analyst/Customer-churn-rate-analysis-across-Kenya-s-retail-banks.git](https://github.com/CJ-Analyst/Customer-churn-rate-analysis-across-Kenya-s-retail-banks.git)
   cd Customer-churn-rate-analysis-across-Kenya-s-retail-banks
