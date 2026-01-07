# End-to-End Data Analysis & Predictive Modeling

## Overview
This project demonstrates an end-to-end data analysis and machine learning
workflow using Python. The objective is to analyze customer data and build
predictive models to identify customer churn.

The project focuses on practical data cleaning, exploratory analysis,
feature engineering, and model evaluation techniques commonly used in
real-world data science tasks.

## Dataset
The dataset contains customer-related information such as tenure, contract
type, payment method, and service usage. The target variable is customer
churn (Yes/No).

## Workflow
- Data loading and inspection
- Data cleaning and preprocessing
- Exploratory Data Analysis (EDA)
- Feature encoding and scaling
- Model training and evaluation

## Models Used
- Logistic Regression (baseline model)
- Random Forest Classifier (improved performance)

## Results
The Random Forest model achieved better performance compared to Logistic
Regression by capturing non-linear relationships in the data. The analysis
also highlights key factors influencing customer churn.

## Tools & Technologies
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

## How to Run
1. Clone the repository
2. Create and activate a virtual environment
   ```bash
   python -m venv venv
   venv\Scripts\activate
3. Install dependencies
   ```bash
   pip install -r requirements.txt
4. Open and run the notebook
   ```bash
   notebooks/customer_churn_analysis.ipynb
