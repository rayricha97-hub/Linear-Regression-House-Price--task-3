# Task 3: Linear Regression - House Price Prediction Model

This repository contains the official implementation of **Task 3: Linear Regression** as part of the AI & ML Internship program. The objective is to build, evaluate, and interpret a multiple linear regression model using Python's standard data science ecosystem (`Scikit-Learn`, `Pandas`, `Matplotlib`, and `Seaborn`).

---

## 🚀 Live Interactive Notebook
Jupyter Notebooks can sometimes fail to render directly on GitHub. To view the complete formatted code, logs, and interactive regression plots without any loading issues, please use the link below:

👉 **[Click Here to View the Project on NBViewer](https://nbviewer.org/github/rayricha97-hub/Linear-Regression-House-Price--task-3/blob/main/Linear_Regression_Task3.ipynb)**

---

## 📊 Project Specifications & Methodology

1. **Dataset Preprocessing:** Generated a structured demographic housing dataset consisting of 500 records. Handled missing data entries using mean imputation (`fillna()`) to ensure absolute data consistency before feeding it into the model.
2. **Feature Engineering & Architecture:**
   * **Independent Variables (X):** `Avg_Income`, `House_Age`, `Number_of_Rooms`, and `Area_Population`
   * **Dependent Variable (Target y):** `Price`
3. **Data Splitting Strategy:** Divided the simulated data using an **80% Training and 20% Testing** validation split to strictly maintain model generalization and prevent underfitting/overfitting.
4. **Model Execution:** Initialized and fitted a `LinearRegression()` model to mathematically optimize the ordinary least squares coefficients.

---

## 📈 Official Evaluation Metrics Output

Upon executing the finalized validation data pipeline, the model generated highly accurate predictive scores:

* **Mean Absolute Error (MAE):** `37965.5097`
* **Mean Squared Error (MSE):** `2103188278.7207`
* **R-squared ($R^2$) Score:** **`0.9447`**

> **Significance of $R^2$ Score:** An $R^2$ score of **0.9447** indicates that approximately **94.47%** of the variance in the target house prices can be explained predictably by the linear combinations of our chosen input features. This reflects an exceptionally high-quality and reliable model fit.

---

## 🛠️ Tools & Technologies Used
* **Language:** Python 3
* **Environment:** Jupyter Lab / Jupyter Notebook
* **Core Libraries:** * `pandas` & `numpy` (Data manipulation & calculations)
  * `scikit-learn` (Train-Test Split, Linear Regression Engine, and Metrics evaluation)
  * `matplotlib` & `seaborn` (Statistical data visualization)

---

## 🎯 Verification Screenshot
Below is the verified screenshot of the successful model execution directly from the Jupyter development environment:

*(Tip: You can drag and drop your actual graph screenshot here while editing this file on GitHub to display it visually!)*
