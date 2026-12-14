# Customer Churn Prediction & Retention ROI Analysis

[← Back to Main Portfolio](../README.md)

## 1. Executive Summary
While the drivers of customer churn are widely studied, knowing *who* might leave is only half the business problem. This project evaluates **whether targeted retention intervention is financially viable**. By preparing customer account data, benchmarking standard classification models, and pairing the winning model's predictions with a cost-benefit framework, this analysis identifies when retention outreach generates a net positive return on investment (ROI).

* **Headline Result:** **[Insert your key takeaway, e.g., "Targeting the top 15% highest-risk customers with a \$50 retention offer yields an estimated net profit of \$X, whereas blanket outreach loses money."]**

---

## 2. Dataset & Preparation
* **Source:** **[Insert dataset name & link, e.g., Telco Customer Churn Dataset]**
* **Scope:** **[X]** customer records across **[Y]** demographic, service usage, and billing features.
* **Data Cleaning & Feature Engineering:**
  * Handled missing values and standardized data types (e.g., converting tenure and charge columns).
  * Encoded categorical variables and scaled numerical features for distance- and gradient-based models.
  * Addressed class imbalance using **[e.g., class weights / SMOTE / stratified splitting]**.

---

## 3. Model Benchmarking
To identify the most reliable predictor of churn, several commonly used classification algorithms were trained and evaluated using **[e.g., 5-fold stratified cross-validation]**:

| Model | ROC-AUC | PR-AUC | Precision | Recall | F1-Score | Notes |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Logistic Regression** *(Baseline)* | `0.XX` | `0.XX` | `0.XX` | `0.XX` | `0.XX` | Interpretable baseline |
| **Random Forest** | `0.XX` | `0.XX` | `0.XX` | `0.XX` | `0.XX` | Captures non-linear interactions |
| **XGBoost / LightGBM** *(Selected)* | **`0.XX`** | **`0.XX`** | **`0.XX`** | **`0.XX`** | **`0.XX`** | Best overall precision-recall balance |

* **Why [Winning Model] Was Chosen:** **[Briefly explain why this model won—e.g., highest PR-AUC and well-calibrated probability estimates needed for financial expected-value calculations.]**

---

## 4. Financial Viability & Intervention Analysis
Using the predicted churn probabilities from **[Winning Model]**, I modeled the financial trade-offs of intervening with at-risk customers:

* **Key Financial Assumptions:**
  * **Customer Lifetime Value (CLV):** `$[X]` average revenue retained per saved customer.
  * **Intervention Cost (\(C_{offer}\)):** `$[Y]` per targeted customer (discount/incentive + outreach cost).
  * **Intervention Success Rate (γ):** `[Z]%` probability that an at-risk customer stays if targeted.
* **Decision Rule:** Intervene only when the expected value of outreach exceeds the cost of inaction.
* **Strategic Findings:**
  1. **[Finding 1: e.g., Optimal probability threshold for intervention is P(Churn) > 0.65.]**
  2. **[Finding 2: e.g., False positives below this threshold erode profit margins due to unnecessary discounting.]**
  3. **[Finding 3: e.g., Top features driving churn (contract type, tenure, monthly charges) suggest non-monetary onboarding interventions could further boost ROI.]**

---

## 5. Project Structure & Reproduction

```text
customer-churn-roi/
├── data/               # Dataset files or download script
├── notebooks/
│   ├── 01_eda_and_prep.ipynb
│   ├── 02_model_comparison.ipynb
│   └── 03_financial_roi_analysis.ipynb
├── src/                # Reusable preprocessing and ROI calculation functions
└── README.md
```

### How to Run
1. Clone the repository and navigate to this project folder:
   ```bash
   git clone https://github.com
   cd YOUR-REPO-NAME/customer-churn-roi
   ```
2. Install dependencies and launch Jupyter:
   ```bash
   pip install -r ../base-requirements.txt
   jupyter notebook
   ```
