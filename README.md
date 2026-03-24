# 📊 Customer Churn Prediction & Retention Strategy Analysis

## 📌 Project Overview

This project analyzes customer churn behavior in a telecom company and builds a machine learning model to predict churn. The goal is to identify high-risk customers and provide actionable strategies to improve retention.

---

## 🎯 Objectives

* Identify key factors driving customer churn
* Build a predictive model to detect churn-prone customers
* Optimize model performance using threshold tuning
* Provide business recommendations to reduce churn

---

## 📂 Dataset

* Telecom customer dataset (includes demographics, services, billing, and contract details)
* Target variable: **Churn (Yes/No)**

---

## 🔍 Key Insights

* **Contract Type:** Month-to-month customers have the highest churn rate
* **Customer Tenure:** New customers are more likely to churn
* **Pricing Impact:** Higher monthly charges increase churn probability
* **Payment Behavior:** Electronic check users show higher churn
* **High-Value Customers:** Fiber optic and streaming users have higher churn risk

---

## 🤖 Model Development

### Models Used:

* Logistic Regression (Final Model)
* Decision Tree
* Random Forest

### Why Logistic Regression?

* Comparable performance to complex models
* Better interpretability
* Efficient and scalable

---

## ⚙️ Model Performance

### Default Threshold (0.5)

* Precision: 0.51
* Recall: 0.78

### Optimized Threshold (0.6)

* Precision: 0.57
* Recall: 0.72
* F1-score: 0.64

👉 Improved balance between detecting churn and reducing false positives

---

## 📈 Key Churn Drivers

* Month-to-month contracts
* High monthly charges
* Electronic check payment method
* Fiber optic internet users

---

## 🛡️ Retention Factors

* Long-term contracts (1–2 years)
* Higher customer tenure
* Lower average spending

---

## 💡 Business Recommendations

1. **Promote Long-Term Contracts**
   Offer incentives to shift customers from month-to-month plans

2. **Improve Early Customer Engagement**
   Focus on onboarding and first-year experience

3. **Optimize Pricing Strategy**
   Provide better value for high-paying customers

4. **Encourage Auto-Pay Adoption**
   Reduce churn linked to manual payment methods

5. **Target High-Risk Customers Proactively**
   Use the model to identify and retain at-risk customers

---

## 🧠 Conclusion

Churn is primarily driven by low commitment, high cost, and payment friction.
By combining predictive modeling with business strategies, companies can significantly reduce customer churn and improve retention.

---

## 🛠️ Tools & Technologies

* Python
* Pandas, NumPy
* Scikit-learn
* Matplotlib, Seaborn

---

## 🚀 Future Improvements

- Perform hyperparameter tuning to further optimize model performance  
- Experiment with advanced models like XGBoost or LightGBM  
- Deploy the model using Streamlit for real-time predictions  
- Incorporate additional features to improve prediction accuracy  
