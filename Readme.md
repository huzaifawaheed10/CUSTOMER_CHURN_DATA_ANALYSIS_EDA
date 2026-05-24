## CUSTOMER CHURN DATA ANALYSIS - EDA
---
## PROJECT OVERVIEW:
This project performs a full **Exploratory Data Analysis (EDA)** on the Telco Customer Churn dataset. The goal is to uncover meaningful patterns and insights about why customers leave a telecom company, analyzing factors like contract type, internet service, payment method, and tenure — using Python's data analysis and visualization libraries.

![Telco Customer Churn EDA](./customer-churn.webp)

---

## OBJECTIVES:
- Understand the structure and quality of the dataset
- Clean and preprocess raw data for analysis
- Explore churn patterns across different contract types and internet services
- Analyze the relationship between tenure and customer loyalty
- Identify key variables that drive customer churn

---

## DATASET:
THE DATASET CONTAINS 7,043 ROWS AND 21 COLUMNS
- `customerID` — Unique customer identifier
- `tenure` — Number of months the customer has stayed with the company
- `Contract` — Contract type (Month-to-month, One year, Two year)
- `InternetService` — Type of internet service (DSL, Fiber optic, No)
- `PaymentMethod` — Payment method used by the customer
- `MonthlyCharges` — Monthly charges in USD
- `TotalCharges` — Total charges over the customer lifetime
- `SeniorCitizen` — Whether the customer is a senior citizen (1 = Yes, 0 = No)
- `Churn` — Whether the customer churned (Yes / No) ← **Target Variable**

---

## Project Workflow:

```
1. Import Libraries
       ↓
2. Load Dataset
       ↓
3. Initial Exploration
       ↓
4. Data Cleaning
       ↓
5. Exploratory Data Analysis & Visualization
```

---

##  Step 1 — Initial Exploration

Performed an initial inspection of the dataset to understand its structure:

```python
df.shape      # (7043, 21)
df.head()     # First 5 rows
df.tail()     # Last 5 rows
df.info()     # Data types & non-null counts
df.describe() # Statistical summary
```

### Key Findings:
- Dataset contains **7,043 customers** with **21 features**
- Mix of numerical (float64, int64) and categorical (object) columns
- Overall churn rate: **26.5%** (1,869 customers churned)
- Average monthly charges: **$64.76**
- Tenure range: **1 to 72 months**
- `TotalCharges` stored as string — required cleaning

---

## 🧹 Step 2 — Data Cleaning

### Missing Values:
- **No null values** detected using `df.isnull().sum()`
- However, `TotalCharges` had **11 blank string values** `' '` (not nulls)

### Actions Taken:
- Fixed `TotalCharges` blank strings and converted to float:
```python
df['TotalCharges'] = df['TotalCharges'].str.strip().replace('', '0').astype('float')
```
- Verified zero duplicate records
- Dataset remains **7,043 rows** after cleaning 

---

## Step 3 — Exploratory Data Analysis:

### 3.1 Univariate Analysis
Analyzed distributions of key numerical and categorical columns:
- **Tenure** — bimodal distribution: many new customers and many long-term customers
- **MonthlyCharges** — right-skewed, most customers pay between $18–$118/month
- **Contract** — majority on month-to-month contracts (highest risk group)
- **PaymentMethod** — electronic check is the most common payment method

### 3.2 Contract vs Churn
Analyzed churn counts and tenure by contract type:
- **Month-to-month** customers have the lowest average tenure (~18 months) and highest churn
- **Two-year** contract customers average ~57 months tenure — most loyal group
- Longer contracts = stronger retention

### 3.3 Internet Service Churn Rate
Calculated churn rate per internet service type:
- **Fiber optic** has the highest churn rate at **~42%**
- **DSL** is moderate at ~19%
- **No internet service** has the lowest churn at ~7%

### 3.4 Payment Method vs Churn
Analyzed churn counts across all payment methods:
- **Electronic check** users churn the most (~1,050 churned customers)
- **Automatic payments** (bank transfer & credit card) have the lowest churn
- Customers on auto-pay are more retained — less likely to actively cancel

### 3.5 Senior Citizens Churn
Compared churn rate between senior and non-senior customers:
- **Senior citizens** churn at ~**42%**
- **Non-seniors** churn at ~**24%**
- Seniors churn at nearly double the rate

### 3.6 Tenure Loyalty Analysis
Binned tenure into groups to find the loyalty threshold:
```python
df['tenure_group'] = pd.cut(df['tenure'],
                             bins=[0, 12, 24, 36, 48, 60, 72],
                             labels=['0-12', '13-24', '25-36', '37-48', '49-60', '61-72'])
```

| Tenure Group | Churn Rate | Status |
|---|---|---|
| 0–12 months | ~50–60% | 🔴 High Risk |
| 13–24 months | ~35% | 🟡 At Risk |
| 25–36 months | ~25% | 🟡 Moderate |
| 37+ months | <20% | 🟢 Loyal |

### 3.7 Correlation Heatmap
Computed correlation between numerical features:
- `TotalCharges` & `tenure` → **strong correlation (0.83)**
- `TotalCharges` & `MonthlyCharges` → **moderate correlation (0.65)**
- `SeniorCitizen` → weak correlation with all features

---

## Key Insights:

| # | Insight |
|---|---------|
| 1 | **Month-to-month customers** churn the most — no lock-in means easy exit |
| 2 | **Fiber optic** internet users churn at ~42% despite being the premium service |
| 3 | **Electronic check** payment is linked to the highest churn count |
| 4 | **Automatic payment** users are far more retained than manual payers |
| 5 | **Senior citizens** churn at nearly double the rate of non-seniors |
| 6 | Churn is highest in the **first 12 months** of a customer's lifecycle |
| 7 | Customers who cross **36 months** tenure show significantly lower churn (<20%) |
| 8 | `TotalCharges` is highly correlated with `tenure` (0.83) — multicollinearity risk |

---

##  Business Recommendation:

> *"Target retention efforts on new customers (0–12 months tenure) who are on month-to-month contracts, using fiber optic internet, and paying via electronic check — this is the highest-risk customer segment."*

---

## How to Run:

1. Clone the repository:
```bash
git clone https://github.com/huzaifawaheed10/CUSTOMER_CHURN_DATA_ANALYSIS_EDA
```

2. Install required libraries:
```bash
pip install pandas numpy matplotlib seaborn
```

3. Open the notebook:
```bash
jupyter notebook Customer_Churn_Eda.ipynb
```

4. Run all cells from top to bottom 

---

## Contact:
For any queries, feel free to reach out at:

GitHub: https://github.com/huzaifawaheed10/CUSTOMER_CHURN_DATA_ANALYSIS_EDA

LinkedIn: www.linkedin.com/in/malak-huzaifa-waheed-5654a2384

---

## ⭐ If you found this project helpful, please give it a star!