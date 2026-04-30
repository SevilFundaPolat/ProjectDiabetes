🔍 DiaPredict – Interpretable Machine Learning for Diabetes Risk Prediction

DiaPredict is a data science project focused on predicting diabetes risk using synthetic tabular healthcare data, with a strong emphasis on model interpretability and clinically relevant evaluation.

🚀 Project Overview

Exploratory data analysis and feature engineering on health indicators

Class imbalance handled via weighted learning

Model hyperparameters optimized using RandomizedSearchCV

Evaluation focused on ROC-AUC, PR-AUC, and Recall, prioritizing healthcare impact

📈 Model Performance

ROC-AUC: 0.72

PR-AUC: 0.81

Recall: Improved to 81% by adjusting the decision threshold to 0.4, explicitly reducing false negatives

🧠 Interpretability with SHAP

Physical activity level identified as the strongest driver of diabetes risk

Family history of diabetes and age also showed significant influence

SHAP provided both global feature importance and directional explanations, increasing transparency and trust

🔐 All analyses were conducted on a synthetic dataset to preserve data privacy while capturing clinically meaningful patterns.

This project demonstrates how machine learning can be applied responsibly in healthcare by balancing performance, interpretability, and real-world decision impact.