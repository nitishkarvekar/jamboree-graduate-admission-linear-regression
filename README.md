# Jamboree Graduate Admission Prediction Analysis

## Project Overview
This project presents an Exploratory Data Analysis (EDA), multicollinearity check, and linear regression modeling study of graduate admission probability for **Jamboree Education**. Using a dataset of **500 applicant records** across **7 predictor variables** (`GRE Score`, `TOEFL Score`, `University Rating`, `SOP`, `LOR`, `CGPA`, and `Research`) and the target variable `Chance of Admit`, the analysis evaluates how academic scores, research experience, and recommendation strength influence admission likelihood, and compares an interpretable **Ordinary Least Squares (OLS)** model against **Ridge (L2)** and **Lasso (L1)** regression.

---

## Business Problem & Objectives
Jamboree has helped thousands of Indian students prepare for global graduate entrance exams such as the GRE, GMAT, and SAT, and launched a web-based admission probability estimator tailored to the Indian applicant pool. This study addresses four core objectives:
1. **Driver & Correlation Analysis:** Which academic metrics, application components, and research credentials show the strongest relationship with `Chance of Admit`?
2. **Multicollinearity & Feature Selection:** Are predictors or engineered features (`Test_Score_Composite`, `High_CGPA_Flag`) affected by multicollinearity (VIF), and should any variables be excluded?
3. **OLS Modeling & Assumptions:** How well does an OLS linear regression model explain `Chance of Admit`, and do residuals meet linearity, homoscedasticity, and normality expectations?
4. **Regularization & Counseling Guidance:** How do Ridge and Lasso compare to OLS on out-of-sample performance, and how can insights guide applicant counseling and product rollout?

---

## Dataset Summary
* **Total Records:** 500 applicant rows (`400` train / `100` test split at `test_size=0.2`, `random_state=42`)
* **Features:** 9 raw columns (`Serial No.`, `GRE Score`, `TOEFL Score`, `University Rating`, `SOP`, `LOR`, `CGPA`, `Research`, `Chance of Admit`; `Serial No.` excluded from predictors)
* **Data Integrity:** 0 missing values and 0 duplicate records
* **Key Distributions:**
  * **GRE Score:** Range `290–340` ($\mu = 316.47$, median $= 317.00$)
  * **TOEFL Score:** Range `92–120` ($\mu = 107.19$)
  * **CGPA:** Range `6.80–9.92` ($\mu = 8.58$, median $= 8.56$)
  * **Research Experience:** $56.0\%$ (`280`) with research vs. $44.0\%$ (`220`) without research
  * **University Rating:** Tier 3 is most common ($32.4\%$), followed by Tier 2 ($25.2\%$), Tier 4 ($21.0\%$), Tier 5 ($14.6\%$), and Tier 1 ($6.8\%$)

---

## Key Findings & Statistical Insights

### 1. Correlation Patterns & Outliers
* **Strongest Linear Correlations with `Chance of Admit`:** `CGPA` ($r = 0.8824$), `GRE Score` ($r = 0.8104$), and `TOEFL Score` ($r = 0.7922$) lead all predictors ($p < 0.0001$), followed by `University Rating` ($r = 0.6901$), `SOP` ($r = 0.6841$), `LOR` ($r = 0.6454$), and `Research` ($r = 0.5459$).
* **Outlier Check:** IQR screening shows `0` outliers for `GRE Score`, `TOEFL Score`, `University Rating`, `SOP`, and `CGPA`, `1` low value in `LOR` (`1.0` < `1.50`), and `2` low values in `Chance of Admit` (`0.34` < `0.35`), all retained as valid domain observations.

### 2. Multicollinearity (VIF) & Feature Engineering
* **VIF Diagnostics:** All 7 predictors have Variance Inflation Factor values well below `5.0` (`CGPA`: `4.65`, `GRE Score`: `4.49`, `TOEFL Score`: `3.66`, `SOP`: `2.79`, `University Rating`: `2.57`, `LOR`: `1.98`, `Research`: `1.52`), meaning no predictor requires removal for multicollinearity.
* **Engineered Features:** `Test_Score_Composite` introduces severe collinearity (VIF $= 1.0008 \times 10^{15}$) and `High_CGPA_Flag` adds redundant overlap (`CGPA` VIF $= 5.66$), so both were excluded in favor of the clean 7-feature set.

### 3. OLS Model Performance & Residual Diagnostics
* **Model Fit:** The 7-predictor OLS model achieves Train $R^2 = 0.8211$ (Adj. $R^2 = 0.8179$, RMSE $= 0.0594$) and Test $R^2 = 0.8188$ (Adj. $R^2 = 0.8051$, MAE $= 0.0427$, RMSE $= 0.0609$).
* **Key Coefficients:** Significant predictors are `CGPA` ($\beta = +0.1125$, $p < 0.001$), `Research` ($\beta = +0.0240$, $p = 0.001$), `LOR` ($\beta = +0.0172$, $p < 0.001$), `TOEFL Score` ($\beta = +0.0030$, $p = 0.002$), and `GRE Score` ($\beta = +0.0024$, $p < 0.001$), while `University Rating` ($\beta = +0.0026$, $p = 0.541$) and `SOP` ($\beta = +0.0018$, $p = 0.721$) are not statistically significant at $\alpha = 0.05$.
* **Diagnostics:** Residual mean is $3.92 \times 10^{-16}$, Goldfeld-Quandt supports homoscedasticity ($F = 0.9507$, $p = 0.6368$), and a mild left tail appears in normality tests (Shapiro-Wilk $W = 0.9291$, $p = 7.73 \times 10^{-13}$; Jarque-Bera $= 190.10$), remaining reliable on $n = 400$ via the Central Limit Theorem.

### 4. Regularization Comparison (Ridge & Lasso)
* **Out-of-Sample Parity:** Ridge ($\alpha = 0.001$, Test $R^2 = 0.8188$, RMSE $= 0.0609$) and Lasso ($\alpha = 0.001$, Test $R^2 = 0.8192$, Adj. $R^2 = 0.8054$, MAE $= 0.0425$, RMSE $= 0.0608$) match OLS closely, preserving OLS as a clear, interpretable baseline for student guidance.

---

## Actionable Business Recommendations
* **Academic & Profile Prioritization:** Counsel early-stage students to protect `CGPA` (+11.25 percentage points per 1.0 GPA point), help test-takers target strong `GRE` and `TOEFL` scores when grades are moderate, and encourage research experience (+2.40 percentage points) and strong `LOR`s (+1.72 percentage points per point).
* **Data Enrichment & Estimator UX:** Expand future datasets with undergraduate institution tier/grading strictness, work/internship experience, and section-wise exam scores, while presenting admission estimates as ranges/intervals across high ($>80\%$), moderate ($50\%\text{--}80\%$), and foundational ($<50\%$) advising tiers.

---

## Repository Structure
```text
├── jamboree_graduate_admission_linear_regression.ipynb  # Jupyter Notebook with EDA, VIF, OLS, diagnostics & Ridge/Lasso
├── jamboree_graduate_admission_linear_regression.pdf    # Exported PDF report of the complete analysis
├── Jamboree_Admission.csv                               # Graduate admission dataset (500 records)
└── README.md                                            # Project documentation and summary of findings
```

---

## Technologies & Libraries Used
* **Language:** Python 3
* **Data Manipulation:** `pandas`, `numpy`
* **Data Visualization:** `matplotlib`, `seaborn`
* **Statistical & ML Modeling:** `statsmodels`, `scipy.stats`, `scikit-learn` (OLS, VIF, Ridge, Lasso)
