# 🏦 CreditWise: Loan Approval Prediction System

## 📋 Project Overview
**CreditWise** is a Supervised Machine Learning system designed to automate the loan eligibility process. By analyzing applicant financial data (Income, Credit Score, Debt-to-Income Ratio), the system predicts whether a loan should be **Approved** or **Rejected**.

This project prioritizes **Feature Engineering** to create a robust system where multiple algorithms perform consistently well, rather than relying on a single "lucky" model.

## 🔍 Key Insights (The "Why")
Extensive EDA revealed distinct patterns that guided the feature engineering process:
* **Debt-to-Income (DTI) Ratio:** The strongest predictor. Applicants with lower DTI ratios had significantly higher approval rates.
* **Credit Score:** A clear separation in median scores exists between Approved vs. Rejected classes.
* **Social Stability:** Married applicants accounted for **62.1%** of total approvals.

## 🛠️ Technical Approach

### 1. Feature Engineering
I didn't just use raw data. I transformed features to capture non-linear risk factors:
* **Squared Features:** Created `DTI_Ratio_sq` and `Credit_Score_sq` to penalize high-risk applicants exponentially.
* **Scaling:** Applied `StandardScaler` to ensure all features contributed equally.

### 2. Model Benchmarking (Final Results)
After Feature Engineering, **Logistic Regression** saw a massive boost in performance, proving the engineered features captured the true "physics" of the data.

| Algorithm | Accuracy | Recall | Key Observation |
| :--- | :--- | :--- | :--- |
| **Logistic Regression** | **86.5%** | **77.0%** | **The Stability Winner.** Feature engineering helped it capture the decision boundary perfectly. |
| **Gaussian Naive Bayes** | **86.0%** | **70.4%** | Remains highly accurate with high precision (81%), acting as a strong secondary validator. |
| K-Nearest Neighbors (KNN) | 82.0% | 68.0% | Struggled with the dimensionality of the data. |


## 🚀 How to Run
1.  **Clone the repo:**
    ```bash
    git clone [https://github.com/yourusername/CreditWise.git](https://github.com/yourusername/CreditWise.git)
    ```
2.  **Install requirements:**
    ```bash
    pip install pandas numpy scikit-learn matplotlib seaborn
    ```
3.  **Run the Notebook:**
    Open `CreditWise_Analysis.ipynb` to see the code and predictions.

---
*Created by Dweep Shishodia*
