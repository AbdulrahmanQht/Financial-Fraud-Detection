#   Financial Fraud Detection System


##  Project Overview

This project focuses on detecting fraudulent financial transactions to enhance the security of digital payment systems. The core challenge addressed is the extreme class imbalance. 
Unlike standard accuracy metrics which can be misleading in fraud detection, this project prioritizes the F2 Score. This metric weighs Recall higher than Precision, ensuring that the model minimizes "False Negatives" (real fraud cases that slip through undetected), which are far more costly to financial institutions than false alarms.


##   Key Features

###  Data Handling: 
Processed a dataset of 20,000 transactions with rigorous cleaning and feature engineering.

### Model Comparison: 
Evaluated Logistic Regression, Decision Trees, Random Forest, XGBoost, and LightGBM.

###  Advanced Tuning: 
Utilized Stratified 10-Fold Cross-Validation and Randomized Search CV to ensure model stability.

###  Feature Selection: 
Implemented Recursive Feature Elimination (RFE) to identify the most predictive variables.

##  Tech Stack

####  Language: Python

####  Data Processing: Pandas, NumPy

#### Visualization: Matplotlib, Seaborn

####  Machine Learning: Scikit-learn, XGBoost, LightGBM