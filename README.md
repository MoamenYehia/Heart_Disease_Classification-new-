# Heart_Disease_Classification-new-
A simple machine learning classification problem (Heart Disease ) for Education purposes 


# Heart Disease Prediction Using Machine Learning

A comprehensive machine learning project focused on predicting heart disease with emphasis on medical safety and minimizing false negatives.

## 🎯 Project Overview

This project develops and compares machine learning models for heart disease prediction, with specific attention to medical implications where missing a positive case (false negative) is more critical than unnecessary testing (false positive).

**Key Achievement:** 99% recall rate with only 1 missed case out of 105 heart disease patients.

## 📊 Dataset

- **Source:** Kaggle Heart Disease Dataset  Link : https://www.kaggle.com/datasets/johnsmith88/heart-disease-dataset
- **Size:** 1025 samples with 13 features
- **Target:** Binary classification (heart disease present/absent)
- **Features:** Mix of numerical, binary, and ordinal categorical variables

### Feature Description
- Age, sex, chest pain type
- Resting blood pressure, serum cholesterol
- Fasting blood sugar, resting ECG results  
- Maximum heart rate, exercise induced angina
- ST depression (oldpeak), slope of peak exercise ST segment
- Number of major vessels, thalassemia type

## 🔍 Methodology

### 1. Exploratory Data Analysis
- Correlation matrix analysis for multicollinearity detection
- Feature relationship visualization
- Medical domain expertise applied to feature interpretation

### 2. Data Preprocessing
- **Mixed Data Type Handling:** ColumnTransformer with different strategies
- **Numerical Features:** StandardScaler for age, blood pressure, cholesterol, etc.
- **Categorical Features:** Preserved ordinal relationships (passthrough)
- **Rationale:** Medical categorical variables (0,1,2,3) represent meaningful progressions

### 3. Model Development
- **Baseline:** Logistic Regression
- **Advanced:** Random Forest with overfitting prevention
- **Threshold Tuning:** Optimized for medical safety (minimize false negatives)

### 4. Model Evaluation
- Confusion matrix analysis with medical context
- Recall optimization (99% achieved)
- Precision-recall trade-off analysis

## 🏆 Results

| Model | Accuracy | Recall | Precision | False Negatives |
|-------|----------|--------|-----------|----------------|
| Logistic Regression (default) | 81% | 92.4% | 76% | 8 cases |
| Logistic Regression (threshold=0.35) | 82% | 97.1% | 74% | 3 cases |
| **Random Forest (optimized)** | **83%** | **99%** | **76%** | **1 case** |

## 🧠 Key Technical Decisions

### Preprocessing Strategy
- **StandardScaler** for numerical features only
- **Preserved ordinal encoding** for medical categorical variables
- **Medical reasoning:** Chest pain levels (0→3) represent meaningful severity progression

### Threshold Optimization
- Reduced classification threshold from 0.5 to 0.35
- **Medical priority:** Catching disease cases more important than reducing false positives
- **Result:** 62% reduction in missed cases (8→3 false negatives)

### Overfitting Prevention
- Identified perfect accuracy as overfitting indicator
- **Solution:** Reduced Random Forest complexity (n_estimators=10, max_depth=5)
- **Outcome:** Better generalization with realistic performance metrics

## 🛠️ Technologies Used
- **Python 3.12**
- **scikit-learn** (preprocessing, models, evaluation)
- **pandas** (data manipulation)
- **numpy** (numerical operations)
- **matplotlib/seaborn** (visualization)

