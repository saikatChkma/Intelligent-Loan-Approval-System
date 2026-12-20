# CreditWise Loan System 💳

## Project Overview

CreditWise Loan System is a Machine Learning-based loan approval prediction system designed to help financial institutions make faster and more informed loan approval decisions.

The system analyzes applicants' personal, financial, and credit-related information to predict whether a loan application should be **Approved (1) or Rejected (0)**.

This project aims to reduce manual verification efforts, minimize biased decisions, and improve the efficiency of the loan approval process.

## Problem Statement

A mid-sized financial company named **SecureTrust Bank** provides personal and home loans to customers across urban and rural regions of India.

Previously, the bank relied on a manual verification process to evaluate loan applications. This process was time-consuming and sometimes inconsistent.

The bank faced two major challenges:

1. Good customers sometimes got rejected, resulting in lost business opportunities.
2. High-risk customers sometimes got approved, leading to potential financial losses.

To address these challenges, CreditWise Loan System uses Machine Learning algorithms to analyze historical loan application data and predict loan approval outcomes.

## Dataset Description

The dataset contains information about loan applicants, including personal details, financial information, employment status, and credit history.

### Features

| Column | Description |
|---|---|
| Applicant_ID | Unique applicant ID |
| Applicant_Income | Monthly income of applicant |
| Coapplicant_Income | Monthly income of co-applicant |
| Employment_Status | Salaried / Self-Employed / Business |
| Age | Applicant age |
| Marital_Status | Married / Single |
| Dependents | Number of dependents |
| Credit_Score | Credit bureau score |
| Existing_Loans | Number of existing loans |
| DTI_Ratio | Debt-to-Income ratio |
| Savings | Savings balance |
| Collateral_Value | Value of collateral provided |
| Loan_Amount | Requested loan amount |
| Loan_Term | Loan duration in months |
| Loan_Purpose | Purpose of the loan |
| Property_Area | Urban / Semi-Urban / Rural |
| Education_Level | Educational qualification |
| Gender | Male / Female |
| Employer_Category | Govt / Private / Self |

**Target Variable:** `Loan_Approved`

- `1` = Approved
- `0` = Rejected

## Technologies & Libraries

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow

### 1. Data Preprocessing
- Loaded and explored the dataset.
- Identified missing values.
- Handled missing numerical values using Mean Imputation.
- Handled missing categorical values using Most Frequent Imputation.
- Removed unnecessary Applicant ID.

### 2. Exploratory Data Analysis (EDA)
- Analyzed loan approval distribution.
- Explored categorical features.
- Analyzed applicant and co-applicant income distributions.
- Identified potential outliers using box plots.
- Visualized relationships between financial features and loan approval.

### 3. Feature Encoding
- Applied Label Encoding to categorical target and education features.
- Applied One-Hot Encoding to other categorical features.
- Used `drop='first'` to avoid redundant dummy variables.

### 4. Correlation Analysis
- Calculated feature correlations.
- Visualized the correlation matrix using a heatmap.

### 5. Model Training
- Split the dataset into training and testing sets (80:20).
- Applied StandardScaler for feature scaling.
- Trained three Machine Learning classification algorithms:
  - Logistic Regression
  - K-Nearest Neighbors (KNN)
  - Gaussian Naive Bayes

### 6. Model Evaluation

Evaluated the models using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

### 7. Feature Engineering

Created additional features to capture non-linear relationships:

- `DTI_Ratio_sq`
- `Credit_Score_sq`

After feature engineering, the models were trained and evaluated again.

## Model Performance

### Before Feature Engineering

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| Logistic Regression | 86.50% | 78.33% | 77.05% | 77.69% |
| KNN | 76.00% | 62.75% | 52.46% | 57.14% |
| Gaussian Naive Bayes | 86.50% | **80.36%** | 73.77% | 76.92% |

### After Feature Engineering

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| Logistic Regression | **87.50%** | 79.03% | **80.33%** | **79.67%** |
| KNN | 75.50% | 62.00% | 50.82% | 55.86% |
| Gaussian Naive Bayes | 86.50% | 78.33% | 77.05% | 77.69% |

### Best Model

Based on the initial model evaluation, **Gaussian Naive Bayes** achieved the highest Precision (80.36%).

After Feature Engineering, **Logistic Regression** achieved the highest Accuracy (87.50%) and F1-Score (79.67%).

## Installation & Usage

### 1. Clone the Repository

```bash
git clone <repository-url>
```

### 2. Navigate to the Project Directory

```bash
cd CreditWise-Loan-System
```

### 3. Install Required Libraries

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

### 4. Run Jupyter Notebook

```bash
jupyter notebook
```

### 5. Open the Notebook

Open `credit_wish.ipynb` and run the cells sequentially.

**Note:** Make sure `loan_approval_data.csv` is available in the project directory before running the notebook.

## Future Improvements

- Hyperparameter tuning to improve model performance.
- Implement additional classification algorithms.
- Develop an interactive web application using Streamlit.
- Build a complete loan approval prediction interface.
- Save and deploy the trained Machine Learning model.

## Author

**Saikat Chakma**

Machine Learning & Data Science Enthusiast

---

⭐ If you find this project interesting, feel free to explore the repository!