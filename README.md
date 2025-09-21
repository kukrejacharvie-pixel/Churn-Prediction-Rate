## 		**CHURN PREDICTION PROJECT**





##### ***What This Project Is About***



This project focuses on predicting which customers might leave a telecom company, known as customer churn. By predicting churn, the company can take action to keep valuable customers and reduce losses.



##### ***About the Data***



The dataset contains information about thousands of telecom customers, including their personal details, services they use, billing information, and whether they have churned (canceled their service). It has 21 columns and over 7,000 rows.



##### ***How I Approached the Problem***



Data Cleaning: Checked for missing or inconsistent data and fixed issues like missing total charges by using business logic.



Exploratory Analysis: Explored customer patterns, such as how tenure and monthly charges relate to churn rates, using graphs and summary statistics.



Feature Preparation: Transformed categorical information into numerical form and scaled features to prepare for modeling.



Model Training: Built two prediction models—Logistic Regression and XGBoost—and evaluated their performance.



Evaluation: Compared model results using standard metrics, focusing on how well they identify customers likely to churn.



Insights: Interpreted findings with business context to guide potential retention strategies.



##### ***Key Findings***



The models achieved around 80% accuracy, with XGBoost performing slightly better in capturing customers who might leave. These models can help telecom businesses proactively address churn by targeting at-risk customers.



##### ***How to Use This Project***



Download or clone the repository.



Open the notebook file (Churn\_Prediction.ipynb) using Jupyter Notebook or Google Colab.



Make sure you have the Telco Customer Churn dataset ready to upload when prompted.



Run the notebook step-by-step to see the full data processing and modeling workflow.



##### ***Tools Used***



This project relies on popular Python libraries such as pandas, numpy, scikit-learn, xgboost, seaborn, and matplotlib.

