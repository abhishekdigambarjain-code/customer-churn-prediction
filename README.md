# 📉 Customer Churn Prediction

A machine learning project that predicts which customers are likely to leave (churn), so a business can step in early with targeted retention actions.

![Python](https://img.shields.io/badge/Python-3.9%2B-blue)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

---

## 📌 Table of Contents
- [Business Problem](#-business-problem)
- [Dataset](#-dataset)
- [Approach](#-approach)
- [Results](#-results)
- [Key Insights](#-key-insights)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Tech Stack](#-tech-stack)
- [Future Improvements](#-future-improvements)
- [Author](#-author)

---

## 🎯 Business Problem

Acquiring a new customer costs far more than retaining an existing one. This project builds a classification model that flags high-risk customers **before** they churn, helping teams prioritise retention offers, reduce revenue loss and improve customer lifetime value.

**Goal:** Predict whether a customer will churn (`Yes` / `No`) and identify the main drivers behind churn.

---

## 📂 Dataset

- **Source:** [add dataset name / link, e.g. Kaggle Telco Customer Churn]
- **Rows / Columns:** [e.g. 7,043 rows × 21 columns]
- **Target variable:** `Churn` (1 = churned, 0 = retained)

| Feature group | Examples |
|---|---|
| Demographics | gender, senior citizen, partner, dependents |
| Account info | tenure, contract type, payment method, paperless billing |
| Services | phone, internet, streaming, tech support |
| Charges | monthly charges, total charges |

> Update the table to match your actual columns.

---

## 🔬 Approach

1. **Data Cleaning** – handled missing values, fixed data types, removed duplicates
2. **Exploratory Data Analysis (EDA)** – churn distribution, churn by tenure, contract type, charges, etc.
3. **Feature Engineering** – encoding categorical variables, scaling numeric features, handling class imbalance (e.g. SMOTE / class weights)
4. **Model Building** – trained and compared multiple models:
   - Logistic Regression
   - Decision Tree
   - Random Forest
   - XGBoost *(edit to match what you used)*
5. **Evaluation** – accuracy, precision, recall, F1-score, ROC-AUC and confusion matrix
6. **Interpretation** – feature importance to explain what drives churn

---

## 📊 Results

*Approximate typical performance ranges for the Telco churn dataset. Exact values are in `02_model_development.ipynb`.*

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|---|---|---|---|---|---|
| Logistic Regression | ~0.79 – 0.82 | ~0.63 – 0.68 | ~0.53 – 0.60 | ~0.58 – 0.63 | ~0.83 – 0.85 |
| Random Forest | ~0.78 – 0.80 | ~0.62 – 0.66 | ~0.45 – 0.53 | ~0.53 – 0.59 | ~0.81 – 0.84 |
| XGBoost (threshold 0.35) | ~0.74 – 0.78 | ~0.50 – 0.56 | ~0.70 – 0.80 | ~0.60 – 0.65 | ~0.82 – 0.84 |

**Best model:** XGBoost, with the decision threshold lowered from 0.50 to 0.35 to catch more churners.


**Best model:** XGBoost, with the decision threshold lowered from 0.50 to 0.35 to improve identification of customers who are likely to churn. The preprocessing steps and the model were saved together as a single pipeline  and deployed as a Streamlet app on AWS. 

```
![Confusion Matrix](images/confusion_matrix.png)
![Feature Importance](images/feature_importance.png)
```

---

## 💡 Key Insights

- [e.g. Customers on month-to-month contracts churn significantly more than those on yearly plans]
- [e.g. Churn is highest in the first few months of tenure]
- [e.g. Higher monthly charges are associated with higher churn risk]

**Recommendations**
- [e.g. Offer discounts or incentives for moving to longer contracts]
- [e.g. Build an onboarding programme for new customers]
- [e.g. Target high-risk, high-value customers with proactive outreach]

---

## 🗂 Project Structure

```
customer-churn-prediction/
│
├── data/                  # raw and processed datasets
├── notebooks/             # Jupyter notebooks (EDA, modelling)
├── src/                   # reusable Python scripts
├── images/                # charts and plots used in this README
├── requirements.txt       # project dependencies
└── README.md
```

> Adjust to match your actual folders and files.

---

## 🚀 Getting Started

**1. Clone the repository**
```bash
git clone https://github.com/abhishekdigambarjain-code/customer-churn-prediction.git
cd customer-churn-prediction
```

**2. Create a virtual environment (optional but recommended)**
```bash
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
```

**3. Install dependencies**
```bash
pip install -r requirements.txt
```

**4. Run the notebook**
```bash
jupyter notebook
```
Open the main notebook in `notebooks/` and run all cells.

---

## 🛠 Tech Stack

- **Language:** Python
- **Libraries:** pandas, NumPy, scikit-learn, XGBoost, matplotlib, seaborn
- **Tools:** Jupyter Notebook, Git/GitHub

---

## 🔮 Future Improvements

- Hyperparameter tuning with GridSearchCV / Optuna
- Model explainability with SHAP
- Deploy as a Streamlit / Flask app
- Build a Power BI dashboard on top of the predictions

---

## 👤 Author

**Abhishek Jain**
- GitHub: [@abhishekdigambarjain-code](https://github.com/abhishekdigambarjain-code)
- LinkedIn: [https://www.linkedin.com/in/abhishekdigambarjain/]

⭐ If you found this project useful, consider giving it a star!
