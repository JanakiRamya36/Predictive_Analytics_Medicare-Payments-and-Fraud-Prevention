# Leveraging Predictive Analytics for Medicare Payments & Fraud Detection

Healthcare data is messy, complex, and honestly—full of patterns that aren’t obvious at first glance. I wanted to go beyond dashboards and actually **understand what drives Medicare payments** and whether we can **spot suspicious patterns that hint at fraud**.

This project is my attempt to combine both:
- Predict *how much Medicare pays*
- Identify *what doesn’t look right*

---

## Project Overview
I worked with the **Medicare Physician & Other Practitioners dataset** from CMS, which contains 9.6 M records covering:
- Provider-level information  
- Service/procedure details  
- Payment and charge data  
- Patient-related attributes  

---

## Objectives:

1. **Can we accurately predict Medicare payment amounts?**
2. **Can unusual billing patterns signal potential fraud?**

---

## Data Preparation
Before modeling, I spent time cleaning and shaping the data:
- Removed identifier-like columns that don’t add predictive value  
- Encoded categorical variables  
- Checked for **multicollinearity** (this turned out to be important later)  
- Reduced feature space using feature selection techniques  

---

## ML Models to predict payment amounts 
I didn’t rely on just one model. I compared:

- Linear Regression  
- Ridge Regression  
- XGBoost  

And evaluated them using:
- MSE  
- R²  
- Cross-validation  


### Linear Regression
- Completely unstable  
- Negative R² (huge red flag)  
→ Not suitable for this dataset  

### Ridge Regression
- Almost perfect performance (R² ~ 0.999)  
- But… *too perfect* → likely overfitting  

### XGBoost (best balance)
- Strong performance (R² = 0.88)  
- More realistic generalization  
- Held up even after feature reduction  

---

## Fraud Detection Approach
Since labeled fraud data is limited, I approached this as an **anomaly detection problem** using **Isolation Forest** model. Then I validated patterns visually.

### Patterns I found:
- Extremely **high submitted charges + low Medicare payments** → potential overbilling  
- Fraud-like cases showed **higher variability and more extreme values**  
- Distribution plots (KDE, box plots) supported these anomalies  

This was one of the most interesting parts of the project—seeing how data itself reveals suspicious behavior.

---

## Key Insights
- Procedure codes and cost-related variables are **major drivers of Medicare payments**  
- Reducing features didn’t hurt performance much, **quality > quantity**  
- Some models can look perfect but actually be misleading (overfitting)  
- Fraud signals often show up as **statistical outliers, not clear labels**

---

## Tech Stack
- Python (Pandas, NumPy)
- Scikit-learn
- SQLite (for data extraction)
- Matplotlib & Seaborn

---

## 🙋‍♀️ About Me
I’m a healthcare data analyst who enjoys working at the intersection of:
- Data
- Real-world impact
- And asking “does this actually make sense?”  

This project reflects how I approach problems—not just building models, but **questioning results and digging deeper**.


