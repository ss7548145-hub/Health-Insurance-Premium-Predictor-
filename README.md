# Smart Health Insurance Predictor

## 📌 Project Overview

**Smart Health Insurance Predictor** is a Machine Learning-based regression project designed to predict the **annual health insurance premium amount** of a policyholder based on various personal, financial, lifestyle, and health-related factors.

The project includes data cleaning, exploratory data analysis, feature engineering, feature selection, and machine learning model training to build an effective insurance premium prediction system.

## 🎯 Objective

The main objective of this project is to estimate the annual insurance premium using factors such as:

* Age
* Gender
* Income
* Number of Dependants
* Region
* Marital Status
* BMI Category
* Smoking Status
* Employment Status
* Medical History
* Insurance Plan
* Income Level

## 🛠️ Technologies & Libraries Used

* **Python**
* **NumPy** – Numerical computations
* **Pandas** – Data manipulation and analysis
* **Matplotlib** – Data visualization
* **Seaborn** – Statistical visualization
* **Scikit-learn** – Machine Learning and model evaluation
* **XGBoost** – Gradient boosting regression
* **Statsmodels** – Variance Inflation Factor (VIF) analysis

## 🔍 Project Workflow

1. **Data Loading**

   * Imported the insurance dataset using Pandas.

2. **Data Cleaning**

   * Handled missing values.
   * Removed duplicate records.
   * Detected and treated outliers.

3. **Exploratory Data Analysis**

   * Analyzed numerical and categorical features.
   * Created box plots, histograms, scatter plots, bar charts, and heatmaps.

4. **Feature Engineering**

   * Created a health-related risk score from medical history.
   * Encoded categorical variables.
   * Applied feature scaling.

5. **Feature Selection**

   * Used correlation analysis and **VIF (Variance Inflation Factor)** to identify multicollinearity.
   * Removed unnecessary features.

6. **Model Training**

   * Trained a **Linear Regression** model.
   * Trained an **XGBoost Regression** model.
   * Used `RandomizedSearchCV` for hyperparameter tuning.

7. **Model Evaluation**

   * Evaluated the models using:

     * R² Score
     * Mean Squared Error (MSE)
     * Root Mean Squared Error (RMSE)
     * Prediction residual analysis

## 🤖 Machine Learning Models

### Linear Regression

Used as a baseline regression model for predicting annual insurance premiums.

### XGBoost Regression

An advanced boosting-based regression model used to improve prediction performance and capture complex relationships between the input features and insurance premiums.

## 📊 Key Outcome

The project demonstrates how machine learning can be applied to **health insurance premium prediction** by combining demographic, financial, lifestyle, and health-related information.

## 🚀 Future Improvements

* Develop a user-friendly web interface for premium prediction.
* Deploy the model using **Flask, Streamlit, or FastAPI**.
* Experiment with additional machine learning algorithms.
* Improve prediction accuracy through advanced feature engineering.
* Add real-time prediction capabilities.

## 👩‍💻 Author

**Pragya Singh**

B.Tech IT Student | Machine Learning & Software Development Enthusiast
