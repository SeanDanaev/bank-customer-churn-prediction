# 📉 Bank Customer Churn Prediction

Predicting which bank customers are likely to leave using five machine learning
classification algorithms — with actionable business recommendations based on model output.

**Dataset:** [Churn Modelling — Kaggle](https://www.kaggle.com/datasets/shubh0799/churn-modelling)  
10,000 customers × 14 features

---

## 📌 Project Overview

Customer churn is one of the most costly challenges in retail banking. This project
builds and compares five classification models to identify customers at risk of leaving,
then translates the model's key findings into concrete retention strategies a bank
can act on.

---

## 🔧 Tools & Libraries

- **Python** — Pandas, NumPy
- **Visualization** — Matplotlib, Seaborn
- **Modeling** — Scikit-learn (Logistic Regression, SVM, Decision Tree, Random Forest),
  XGBoost
- **Evaluation** — Accuracy, Precision, Recall, F1-Score, Confusion Matrix

---

## 📊 Workflow

1. **Data Analysis & Cleaning** — null value handling, noise removal, one-hot encoding
   of categorical features
2. **Train/Test Split** — 80/20 split
3. **Modeling** — five algorithms trained and evaluated
4. **Evaluation** — full metric comparison across all models
5. **Business Insights** — retention recommendations derived from XGBoost feature
   importance

---

## 📈 Results

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---|---|---|---|
| Logistic Regression | 79.45% | 0.481 | 0.125 | 0.199 |
| Support Vector Classifier | 85.50% | 0.788 | 0.393 | 0.525 |
| Decision Tree | 78.45% | 0.473 | 0.511 | 0.491 |
| Random Forest | 86.15% | 0.780 | 0.445 | 0.567 |
| **XGBoost** | **84.50%** | **0.666** | **0.479** | **0.557** |

---

## 💡 Key Takeaways

**Model Selection:**
Due to class imbalance in the target column (churned vs. retained customers), accuracy
alone is a misleading metric. XGBoost was selected as the best overall model based on
its superior balance of Recall and F1-Score — meaning it is the most effective at
actually identifying customers who are at risk of leaving, which is the core business
objective. Random Forest produced comparable results and is a strong alternative.

**Business Recommendations (based on XGBoost feature importance):**

Churn is primarily driven by product usage, membership activity, age, geography,
account balance, and financial status. Based on these findings:

- 📦 **Product engagement** — proactively recommend a wider range of products and
  services to customers using only one product
- 💤 **Inactive members** — launch targeted re-engagement campaigns for customers
  flagged as inactive
- 👴 **Older customers** — offer age-specific benefits, priority service, or loyalty
  bonuses to retain higher-risk older segments
- 🇩🇪 **Germany branch** — address service or satisfaction issues specifically at
  German branches, which show the highest projected churn rate among the three
  geographies
- 💰 **High-balance customers** — provide premium services or VIP access to customers
  with large account balances to reinforce loyalty before churn occurs

---

## 🗂️ Dataset Features

| Column | Description |
|---|---|
| `Exited` | Target: 1 = churned, 0 = retained |
| `Age` | Customer age |
| `Geography` | Country (France, Germany, Spain) |
| `Balance` | Account balance |
| `NumOfProducts` | Number of bank products in use |
| `IsActiveMember` | Whether the customer is active |
| `CreditScore` | Credit score |
| `EstimatedSalary` | Estimated annual salary |
| `Tenure` | Years as a customer |
| `HasCrCard` | Whether the customer holds a credit card |

---

## 🚀 How to Run

1. Clone this repository
2. Download the dataset from Kaggle and place `Churn_Modelling.csv` in the project folder
3. Open `customer_churn.ipynb` in Jupyter or Google Colab
4. Run all cells in order
