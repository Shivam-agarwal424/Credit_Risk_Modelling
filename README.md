# 💳 Credit Risk Modeling

An end-to-end machine learning project to classify customers into different credit risk categories using statistical analysis, model optimization, and explainability techniques.

---

## 📌 Problem Statement

The objective of this project is to build a **multi-class classification model** that predicts the credit risk level of customers based on their financial and educational attributes.

---

## 📂 Project Workflow

### 1. Data Loading
- Dataset loaded using `pandas.read_csv()`
- Initial checks performed for structure, missing values, and data types

---

### 2. Data Preprocessing
- Removed columns with high NULL values
- Cleaned dataset to ensure consistency and usability for modeling

---

### 3. Feature Selection

#### 🔹 Categorical Features
- Applied **Chi-Square Test**
- Selected features having strong relationship with target variable

#### 🔹 Numerical Features
- Used **Variance Inflation Factor (VIF)**
- Removed features with high multicollinearity

---

### 4. Statistical Analysis
- Applied **One-Way ANOVA**
- Verified whether feature groups have significant impact on target variable

---

### 5. Feature Engineering
- Converted categorical variables using:
  - `pd.get_dummies()` (One-Hot Encoding)
- Encoded target variable using:
  - `LabelEncoder()`

---

### 6. Model Training & Optimization

#### Models Used:
- Random Forest
- Decision Tree
- XGBoost

#### Optimization:
- Used **Optuna** for hyperparameter tuning
- Applied **Stratified K-Fold Cross Validation** to maintain class balance

#### Evaluation Metric:
- Initially used `roc_auc`
- Updated to `roc_auc_ovr` due to **multi-class target variable**

---

### 7. Model Explainability
- Used **SHAP (SHapley Additive Explanations)**
- Interpreted feature importance and model predictions

---

## 📊 Key Features of the Project

- Combines **statistical methods + machine learning**
- Handles **multi-class classification problem**
- Uses **Optuna for efficient hyperparameter tuning**
- Ensures **model interpretability using SHAP**
- Applies proper **feature selection techniques**

---

## 🛠️ Tech Stack

- **Language:** Python  
- **Libraries:**
  - pandas, numpy
  - scikit-learn
  - statsmodels
  - xgboost
  - optuna
  - shap

---

## 🚀 How to Run

```bash
# Clone the repository
git clone https://github.com/Shivam-agarwal424/credit-risk-model.git

# Navigate to project folder
cd credit-risk-model

# Install dependencies
pip install -r requirements.txt

# Run the notebook / script
