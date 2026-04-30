# 🧠 DiaPredict – Interpretable Diabetes Risk Prediction

An end-to-end machine learning project for predicting diabetes risk from structured healthcare data, with a strong emphasis on **interpretability, robustness, and clinical relevance**.

---

## 🚀 Problem Statement

Early identification of individuals at risk of diabetes is essential for preventing long-term complications and improving health outcomes.

This project aims to develop a predictive model that not only achieves strong performance but also provides **transparent and clinically meaningful insights** to support decision-making.

---

## 📊 Dataset

* Synthetic healthcare dataset (privacy-preserving)
* Includes demographic, lifestyle, and clinical features
* Designed to reflect realistic patterns in patient data

---

## ⚙️ Methodology

* Exploratory Data Analysis (EDA)
* Clinically-informed feature engineering
* Handling class imbalance via cost-sensitive learning
* Hyperparameter optimization using **RandomizedSearchCV**

---

## 🤖 Models

* Logistic Regression (baseline)
* XGBoost (best performing model)
* Ensemble approaches for performance improvement

---

## 📈 Results

| Metric  | Score |
| ------- | ----- |
| ROC-AUC | 0.72  |
| PR-AUC  | 0.81  |
| Recall  | 0.81  |

> The model was optimized to prioritize recall, reducing false negatives and improving identification of high-risk individuals.

---

## 🔍 Interpretability (SHAP)

Model interpretability was analyzed using SHAP:

* Physical activity identified as the strongest predictor
* Family history and age showed significant impact
* Both global and local explanations were evaluated

---

## 🧠 Key Insights

This project highlights how machine learning can be applied responsibly in healthcare by balancing:

* Predictive performance
* Model interpretability
* Real-world clinical impact

---

## 📁 Project Structure

```
ProjectDiabetes/
│
├── notebooks/   # Model development and experiments
├── data/        # Dataset files
├── models/      # Trained models
└── README.md
```

---

## 📌 Future Work

* Integration with real-world clinical datasets
* Deployment as an interactive web application
* Development of an explainability dashboard

---

## 👤 Author

**Dr.Sevil Funda Polat**
