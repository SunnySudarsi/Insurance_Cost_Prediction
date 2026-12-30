# 🏥 Insurance Cost Prediction | Machine Learning Project

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Regression-green)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-orange?logo=scikitlearn)
![XGBoost](https://img.shields.io/badge/XGBoost-Model-red)
![Status](https://img.shields.io/badge/Project-Completed-success)

## 📌 Project Overview

**Insurance Cost Prediction** is an end-to-end Machine Learning project that predicts individual medical insurance charges based on customer demographic and lifestyle information.

The project uses historical insurance data to identify important factors affecting medical insurance costs and develops regression models to estimate insurance charges for new customers.

**Project ID:** PRCP-1021-InsCostPred  
**Domain:** Finance / Insurance  
**Project Type:** Supervised Machine Learning – Regression  
**Programming Language:** Python  
**Development Environment:** Jupyter Notebook

## 🎯 Project Objectives

- Analyse customer insurance data.
- Perform data cleaning and exploratory data analysis (EDA).
- Identify important factors influencing insurance charges.
- Perform feature engineering and data preprocessing.
- Build multiple Machine Learning regression models.
- Evaluate and compare model performance.
- Perform hyperparameter tuning.
- Select the best-performing model.
- Predict insurance costs for new customers.

## 📂 Dataset Description

The project uses the Medical Cost Personal Dataset (`insurance.csv`).

**Dataset Information:**
- Total Records: 1,338
- Total Columns: 7
- Target Variable: `charges`

### Dataset Features

| Feature | Description | Type |
|---|---|---|
| age | Age of the primary beneficiary | Numerical |
| sex | Gender of the beneficiary | Categorical |
| bmi | Body Mass Index | Numerical |
| children | Number of dependents | Numerical |
| smoker | Smoking status | Categorical |
| region | Residential region | Categorical |
| charges | Individual medical insurance charges | Target |

## 🛠️ Technologies & Libraries

**Programming**
- Python
- SQL (not used in the current implementation)

**Data Analysis**
- Pandas
- NumPy

**Data Visualization**
- Matplotlib
- Seaborn

**Machine Learning**
- Scikit-learn
- XGBoost

**Model Persistence**
- Joblib

**Development Environment**
- Jupyter Notebook
- VS Code

## 🔍 Project Workflow

The project follows an end-to-end Machine Learning workflow consisting of 18 sections.

1. Project Introduction & Business Understanding
2. Import Libraries
3. Load Dataset
4. Data Understanding
5. Data Cleaning
6. Exploratory Data Analysis
7. Feature Engineering
8. Data Preprocessing
9. Train-Test Split
10. Model Building
11. Model Evaluation
12. Model Comparison
13. Hyperparameter Tuning
14. Best Model Selection
15. Actual vs Predicted Analysis
16. New Customer Prediction
17. Challenges & Solutions
18. Final Conclusion

## 🤖 Machine Learning Algorithms

The following six regression algorithms were implemented and evaluated:

1. Linear Regression
2. Decision Tree Regressor
3. Random Forest Regressor
4. Gradient Boosting Regressor
5. XGBoost Regressor
6. Support Vector Regression (SVR)

## 📊 Model Evaluation Metrics

The models were evaluated using:

- **MAE:** Mean Absolute Error
- **MSE:** Mean Squared Error
- **RMSE:** Root Mean Squared Error
- **R² Score:** Coefficient of Determination

### Baseline Model Comparison

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Gradient Boosting | 2,535.06 | 4,271.89 | 0.901 |
| XGBoost | 2,524.35 | 4,293.50 | 0.900 |
| Random Forest | 2,555.92 | 4,643.36 | 0.883 |
| Linear Regression | 4,177.05 | 5,956.34 | 0.807 |
| Decision Tree | 2,794.84 | 6,181.54 | 0.792 |
| SVR | 9,260.28 | 14,425.34 | -0.132 |

### Final Model Selection

**Selected Model: XGBoost Regressor**

After hyperparameter tuning using cross-validation, XGBoost achieved the best cross-validation RMSE among the tuned candidates.

| Evaluation Metric | Result |
|---|---:|
| MAE | $2,476.58 |
| MSE | 17,821,550 (approx.) |
| RMSE | $4,221.56 |
| R² Score | 0.903 |
| Best CV RMSE | $4,603.37 |

The final results are based on an 80:20 train-test split with `random_state=42`, after removing one exact duplicate record.

## 📈 Key Project Highlights

- Complete exploratory data analysis.
- Numerical and categorical feature preprocessing.
- One-hot encoding for categorical variables.
- Scikit-learn Pipeline and ColumnTransformer.
- Comparison of six regression algorithms.
- Hyperparameter tuning using RandomizedSearchCV.
- Cross-validation for model selection.
- Actual vs predicted visualization.
- Residual analysis.
- New customer insurance cost prediction.
- Saved trained model using Joblib.

## ⚙️ Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/Insurance-Cost-Prediction.git
```

### 2. Navigate to the project directory

```bash
cd Insurance-Cost-Prediction
```

### 3. Install required libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost joblib jupyter
```

Alternatively:

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 5. Run the project

Open:

`Insurance_Cost_Prediction.ipynb`

Run all cells sequentially to reproduce the analysis, model training, evaluation and predictions.

## 🔮 New Customer Prediction

The final trained pipeline can predict insurance charges for new customers using the following input features:

```python
customer = {
    "age": 35,
    "sex": "male",
    "bmi": 28.5,
    "children": 2,
    "smoker": "no",
    "region": "southeast"
}
```

Example:

```python
predicted_charges = predict_insurance_charges(**customer)

print("Predicted Insurance Charges:", predicted_charges)
```

The prediction is generated using the trained preprocessing and XGBoost pipeline.

## 📁 Project Structure

```text
Insurance-Cost-Prediction/
│
├── Insurance_Cost_Prediction.ipynb
├── insurance.csv
├── insurance_cost_prediction_pipeline.joblib
├── baseline_model_comparison.csv
├── tuned_model_cv_comparison.csv
├── requirements.txt
└── README.md
```

## ⚠️ Challenges & Solutions

| Challenge | Solution |
|---|---|
| Duplicate records | Identified and removed exact duplicates |
| Categorical variables | Applied One-Hot Encoding |
| Different numerical scales | Applied StandardScaler |
| Model performance differences | Compared multiple regression algorithms |
| Overfitting risk | Used cross-validation and hyperparameter tuning |
| Prediction errors | Analysed residuals and actual vs predicted values |

## 🚀 Future Enhancements

- Develop a web application using Flask or Streamlit.
- Deploy the trained model using AWS.
- Create a REST API for insurance cost predictions.
- Integrate a database to store customer information.
- Implement model monitoring and performance tracking.
- Evaluate the model on additional and more representative insurance datasets.

## ⚖️ Limitations

This project is a Machine Learning prototype developed for educational purposes. Predictions are based on the available historical dataset and should not be treated as actual insurance quotations.

Production use would require further validation, representative data, fairness assessment, regulatory review and business approval.

## 👨‍💻 Author

**Haribabu**

Machine Learning | Python | Data Analysis | Data Engineering

## ⭐ Acknowledgement

This project was completed as part of the DataMites Capstone Project.

**Project ID:** PRCP-1021 – Insurance Cost Prediction

---

⭐ If you find this project useful, consider giving the repository a star!
