# Finance Customer & Transaction Data Analysis

## Project Overview

This project focuses on analysing customer banking and financial transaction data using Python. It explores customer demographics, account information, loan details, credit scores, transaction behaviour and financial risk patterns.

The objective is to clean and transform raw financial data, perform exploratory data analysis and identify meaningful patterns through statistical analysis and visualisation.

## Project Objectives

- Clean and preprocess financial customer data.
- Handle missing values and duplicate records.
- Analyse customer demographics and banking behaviour.
- Explore transaction types and transaction amounts.
- Analyse credit scores and loan information.
- Understand customer risk categories and default patterns.
- Identify active and inactive customers.
- Generate meaningful insights using data visualisation.

## Dataset

**Dataset file:** `finance_customer_transaction_data.csv`

The dataset includes information related to:

- Customer demographics
- Account types and account balances
- Credit scores
- Loan details and interest rates
- Monthly income and EMI
- Transaction dates and amounts
- Transaction status and payment modes
- Customer risk categories
- Customer login activity

## Tools and Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly

## Project Workflow

1. Data Loading and Inspection
2. Data Cleaning and Preprocessing
3. Duplicate Detection and Removal
4. Missing Value Treatment
5. Categorical Data Standardisation
6. DateTime Conversion
7. Feature Engineering
8. Univariate Analysis
9. Bivariate Analysis
10. Multivariate Analysis
11. Data Visualisation
12. Financial Pattern Analysis

## Feature Engineering

Created additional features to improve the analysis:

- Customer Tenure (Days)
- Days Since Last Login
- Transaction Year
- Transaction Month
- Transaction Day
- Transaction Day of Week
- Balance Category
- Credit Score Category
- EMI to Balance Ratio
- Active Customer Indicator

## Exploratory Data Analysis

### Univariate Analysis
- Distribution of transaction types
- Customer distribution by risk category
- Active versus inactive customers

### Bivariate Analysis
- Monthly Income versus Transaction Amount
- Credit Score versus Loan Amount
- Default Rate by Risk Category
- Average Transaction Amount by State

### Multivariate Analysis
- Average Loan Amount by Loan Type and Risk Category

## Key Learning Outcomes

- Financial data cleaning and preprocessing
- Missing value imputation
- Feature engineering
- Customer segmentation
- Financial risk analysis
- Exploratory Data Analysis
- Data visualisation
- Deriving insights from financial datasets

## Repository Structure

```text
Finance-Customer-Transaction-Analysis/
│
├── README.md
├── finance_project.ipynb
└── finance_customer_transaction_data.csv
```

## How to Run

1. Clone or download the repository.
2. Install the required Python libraries.
3. Open the notebook in Jupyter Notebook or JupyterLab.
4. Place the dataset in the same directory as the notebook.
5. Execute the notebook cells sequentially.

### Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn plotly jupyter
```

### Load Dataset

```python
import pandas as pd

financedf = pd.read_csv("finance_customer_transaction_data.csv")
```

## Conclusion

This project demonstrates the use of Python for financial data cleaning, feature engineering and exploratory analysis. It provides insights into customer transactions, banking behaviour, credit profiles and financial risk patterns.

**Technologies:** Python | Pandas | NumPy | Matplotlib | Seaborn | Plotly
