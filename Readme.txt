# 🧠 DiaPredict – Interpretable Diabetes Risk Prediction

A machine learning project focused on predicting diabetes risk using healthcare data, with a strong emphasis on **model interpretability and real-world clinical relevance**.

---

## 🚀 Problem Statement

Early detection of diabetes is critical for preventing long-term complications.
This project aims to build a predictive model that not only performs well but is also **interpretable and clinically meaningful**.

---

## 📊 Dataset

* Synthetic healthcare dataset (privacy-preserving)
* Includes demographic and lifestyle features
* Train/test split applied

---

## ⚙️ Approach

* Exploratory Data Analysis (EDA)
* Feature engineering on health indicators
* Handling class imbalance using weighted learning
* Model tuning with **RandomizedSearchCV**

---

## 🤖 Models

* Logistic Regression
* XGBoost (best performing model)
* Ensemble approaches

---

## 📈 Results

| Metric  | Score |
| ------- | ----- |
| ROC-AUC | 0.72  |
| PR-AUC  | 0.81  |
| Recall  | 0.81  |

> Recall was prioritized to reduce false negatives in a healthcare context.

---

## 🔍 Interpretability (SHAP)

* Physical activity → strongest predictor
* Family history & age → significant factors
* SHAP used for:

  * Global feature importance
  * Local explanation of predictions

---

## 🧠 Key Insight

This project demonstrates how machine learning can be applied responsibly in healthcare by balancing:

* Performance
* Interpretability
* Clinical impact

---

## 📁 Project Structure

```
ProjectDiabetes/
│
├── notebooks/
├── data/
├── models/
└── README.md
```

---

## 📌 Future Improvements

* Real-world dataset integration
* Deployment as a web app
* Model explainability dashboard

---

## 👤 Author

Sevil Funda Polat
