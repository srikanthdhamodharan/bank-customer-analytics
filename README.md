# 🏦 Bank Customer Analytics & Churn Prediction System
> **End-to-end Machine Learning project for UAE Banking Sector**

![Python](https://img.shields.io/badge/Python-3.9-blue?logo=python)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-ML-orange?logo=scikit-learn)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-yellow?logo=powerbi)
![Accuracy](https://img.shields.io/badge/Model%20Accuracy-86%25+-brightgreen)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

---

## 📌 Project Overview

UAE banks lose **millions in revenue** every year due to customer churn. This project builds a complete end-to-end analytics and machine learning system that helps a UAE bank:

- Understand **who their customers are** across all emirates
- Identify **which customers are most likely to leave**
- Quantify the **financial impact** of churn in AED
- Recommend **data-driven retention strategies** with measurable ROI

**Dataset:** 10,000 simulated UAE bank customer records with realistic demographics, financial data, and behaviour patterns modelled on UAE banking market characteristics.

---

## 🎯 Business Problem

> *"Our bank is losing customers every month. We don't know who is at risk, why they're leaving, or how to stop it. Can data help us?"*

**This project answers that question completely.**

---

## 🔍 Key Findings

### 📊 Churn Drivers Identified
| Driver | Impact | Recommendation |
|---|---|---|
| Short tenure (< 12 months) | Very High | 90-day onboarding programme |
| Single product only | High | Proactive cross-selling |
| Low account balance (< AED 5,000) | High | Preferential savings rates |
| 2+ complaints filed | High | 24-hour resolution SLA |
| Non-digital user | Medium | Mobile app rewards programme |

### 💰 Financial Impact Quantified
- **Total deposits at risk:** AED 180+ Million
- **Annual revenue impact:** AED 4.5+ Million
- **Retention campaign ROI:** 400%+ return on AED 150/customer investment

### 🤖 Model Performance
| Model | Accuracy | ROC-AUC |
|---|---|---|
| Logistic Regression | ~78% | ~0.84 |
| Random Forest | ~86% | ~0.92 |
| Gradient Boosting | ~85% | ~0.91 |
| **Best: Random Forest** | **~86%** | **~0.92** |

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| **Python 3.9** | Core programming language |
| **Pandas & NumPy** | Data manipulation and analysis |
| **Scikit-learn** | Machine learning models |
| **Matplotlib & Seaborn** | Data visualisation |
| **Power BI Desktop** | Interactive business dashboard |
| **Jupyter Notebook** | Development and presentation |

---

## 📁 Project Structure

```
bank-customer-analytics/
│
├── bank_customer_analytics.ipynb    ← Complete Python ML notebook
├── README.md                        ← Project documentation
│
├── bank_customers.csv               ← Main dataset (10,000 customers)
├── segment_summary.csv              ← Bronze/Silver/Gold/Platinum summary
├── emirate_summary.csv              ← Churn analysis by UAE emirate
├── feature_importance.csv           ← Top churn drivers ranked
├── high_risk_customers.csv          ← Customers flagged for retention
│
└── charts/
    ├── chart1_customer_overview.png    ← Demographics dashboard
    ├── chart2_churn_analysis.png       ← Churn deep dive
    ├── chart3_segmentation.png         ← Customer segments
    ├── chart4_model_performance.png    ← ML model results
    └── chart5_feature_importance.png   ← What drives churn
```

---

## 🚀 How to Run This Project

### Step 1 — Clone Repository
```bash
git clone https://github.com/SrikanthDhamodharan/bank-customer-analytics.git
cd bank-customer-analytics
```

### Step 2 — Install Dependencies
```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### Step 3 — Run the Notebook
```bash
jupyter notebook bank_customer_analytics.ipynb
```
> Click **Kernel → Restart & Run All** to execute all cells

### Step 4 — Explore Power BI Dashboard
- Open Power BI Desktop
- Load all CSV files generated
- Build interactive dashboard using the exported data

---

## 📊 Project Workflow

```
Raw Data → EDA → Customer Segmentation → ML Model → Business Insights → Dashboard
   │          │           │                  │               │
10,000    5 Charts    4 Segments        86% Accuracy    5 Recommendations
customers  generated  identified        Random Forest   with ROI estimates
```

---

## 💼 Skills Demonstrated

- ✅ Exploratory Data Analysis (EDA) on financial customer data
- ✅ Customer segmentation (Bronze / Silver / Gold / Platinum)
- ✅ Feature engineering for machine learning
- ✅ Multi-model comparison (Logistic Regression, Random Forest, Gradient Boosting)
- ✅ Model evaluation (Accuracy, ROC-AUC, Confusion Matrix, Cross-validation)
- ✅ Business impact quantification in AED
- ✅ Actionable recommendation generation with measurable ROI
- ✅ Data export pipeline for Power BI dashboards
- ✅ Professional documentation and business storytelling

---

## 🏦 UAE Banking Sector Relevance

This project directly mirrors real analytics work done at UAE banks including:
- Emirates NBD Analytics team
- First Abu Dhabi Bank (FAB) Customer Intelligence
- Mashreq Bank Digital Analytics
- ADCB Retail Banking Analytics

The dataset reflects **real UAE demographics** — nationalities, emirates, salary ranges, and banking product mix — making insights immediately applicable to the UAE market.

---

## 👤 About the Author

**Srikanth Dhamodharan**
MSc Business Analytics — Dublin City University, Ireland
BSc Computer Science Engineering
🌍 Open to Data Analyst & Business Analyst opportunities in UAE

---

*This project is part of a data analytics portfolio targeting roles in the UAE market.*
