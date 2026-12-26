# ecommerce-linear-regression
End-to-end Linear Regression project in Python predicting e-commerce customer yearly spending using Scikit-learn, EDA, and residual analysis.
# 🛒 E-Commerce Customer Spending Prediction

A Machine Learning project using **Linear Regression** in Python to predict customers' yearly spending (`Yearly Amount Spent`) and help an e-commerce clothing company decide whether to focus its efforts on its **mobile app** or **website**.

##  Dataset
- **Source:** [Ecommerce Customers Dataset on Kaggle](https://www.kaggle.com/datasets/kolawale/focusing-on-mobile-app-or-website)
- **Size:** 500 customer records
- **Key Features:**
  - `Avg. Session Length`: Average session duration with an in-store stylist (minutes)
  - `Time on App`: Average time spent on the mobile app (minutes)
  - `Time on Website`: Average time spent on the website (minutes)
  - `Length of Membership`: How long the customer has been a member (years)
- **Target Variable:** `Yearly Amount Spent` (USD)

##  Tech Stack
- **Python**
- **Pandas** (Data manipulation)
- **Matplotlib & Seaborn** (Exploratory Data Analysis & Visualization)
- **Scikit-learn** (Train/Test split, Linear Regression model, Evaluation metrics)
- **SciPy** (Residuals normality check / QQ Plot)

##  Workflow
1. **Exploratory Data Analysis (EDA):** Visualized correlations using `jointplot`, `pairplot`, and `lmplot`.
2. **Train-Test Split:** Split the dataset into **70% training** and **30% testing** (`random_state=42`).
3. **Model Training:** Fitted a `LinearRegression` model using `scikit-learn`.
4. **Model Evaluation:** Evaluated predictions using `MAE`, `MSE`, `RMSE`, and `R² Score`, plus residual analysis (distribution & QQ plot).
5. **Testing New Data:** Predicted yearly spending for a hypothetical new customer.

##  Results
| Metric | Value |
| :--- | :--- |
| **MAE** | `$8.43` |
| **MSE** | `103.92` |
| **RMSE** | `$10.19` |
| **R² Score** | `~0.98` (98%) |

## 💡 Key Business Insights
- **Length of Membership** is by far the strongest driver of yearly spending.
- **Time on App** has a significantly stronger impact on spending than **Time on Website**.
- **Recommendation:** The company should prioritize improving customer retention/membership programs and investing further in the **mobile app** (or investigating why the website underperforms).

##  How to Run
```bash
git clone https://github.com/aamenasrashed/ecommerce-linear-regression.git
cd ecommerce-linear-regression
pip install pandas numpy matplotlib seaborn scikit-learn scipy
jupyter notebook
```
