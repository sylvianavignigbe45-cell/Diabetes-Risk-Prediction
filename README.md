# Diabetes Risk Prediction with Machine Learning

## 📌 Project Overview

This project applies Machine Learning to Biomedical Engineering for predicting diabetes risk based on clinical and lifestyle-related features.

Two Machine Learning models, Logistic Regression and Random Forest, are trained and compared to classify patients into two categories: lower predicted risk and higher predicted risk.

The project was developed and tested using Google Colab.

## 🎯 Project Objectives

- Create and explore a clinical dataset
- Analyze diabetes-related features
- Handle missing values
- Remove duplicate observations
- Analyze diabetes class distribution
- Explore relationships between clinical variables
- Visualize glucose, BMI, and age distributions
- Select relevant clinical features
- Standardize numerical features
- Build a Logistic Regression model
- Build a Random Forest model
- Predict diabetes risk
- Evaluate model performance
- Generate confusion matrices
- Analyze ROC curves
- Identify important clinical features
- Compare Machine Learning models
- Analyze predicted risk probabilities
- Export prediction results

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Logistic Regression
- Random Forest
- StandardScaler
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion Matrix
- ROC Curve
- Google Colab

## 🧬 Dataset

The project uses a synthetic clinical dataset created for educational purposes.

The dataset contains features related to diabetes risk, including:

- Age
- BMI
- Glucose
- Blood Pressure
- Insulin
- Family History
- Physical Activity
- Smoking
- Cholesterol
- Heart Rate

The target variable is:

`Diabetes`

Where:

- `0` = No diabetes
- `1` = Diabetes

## 🤖 Machine Learning Models

The project uses two classification algorithms.

### Logistic Regression

Logistic Regression is used as a baseline classification model for predicting diabetes risk from clinical features.

### Random Forest

Random Forest combines multiple decision trees to perform classification and identify which clinical features contribute most to the model's predictions.

## 🔄 Machine Learning Pipeline

Clinical Dataset
        ↓
Data Loading
        ↓
Data Exploration
        ↓
Missing Value Analysis
        ↓
Data Cleaning
        ↓
Feature Analysis
        ↓
Data Visualization
        ↓
Train/Test Split
        ↓
Feature Scaling
        ↓
Logistic Regression
        ↓
Random Forest
        ↓
Risk Prediction
        ↓
Model Evaluation
        ↓
Feature Importance
        ↓
Risk Probability Analysis
        ↓
Export Results

## 📊 Model Evaluation

The models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion Matrix
- ROC Curve

These metrics help evaluate the classification performance of the Machine Learning models.

## 🔍 Clinical Feature Analysis

The project analyzes relationships between diabetes risk and clinical features such as:

- Glucose level
- BMI
- Age
- Blood pressure
- Insulin
- Cholesterol
- Heart rate
- Family history
- Physical activity
- Smoking

The Random Forest model is also used to determine feature importance.

## 📈 Visualizations

The project includes:

- Diabetes class distribution
- Glucose distribution
- BMI comparison
- Age comparison
- Clinical correlation heatmap
- Glucose vs BMI visualization
- Age vs Glucose visualization
- Confusion matrices
- ROC curves
- Feature importance
- Model performance comparison

## 💾 Generated Files

The notebook generates:

- `diabetes_clinical_dataset.csv`
- `diabetes_model_comparison.csv`
- `diabetes_feature_importance.csv`
- `diabetes_predictions.csv`

These files contain the clinical dataset, model performance results, feature importance, and prediction results.

## 📂 Project Structure

Diabetes-Risk-Prediction/
│
├── Diabetes_Risk_Prediction.ipynb
├── README.md
└── requirements.txt

## ▶️ How to Run the Project

1. Open `Diabetes_Risk_Prediction.ipynb` in Google Colab.
2. Run the notebook from beginning to end.
3. The synthetic clinical dataset will be generated automatically.
4. Missing values will be handled.
5. The data will be explored and visualized.
6. The dataset will be divided into training and testing sets.
7. Numerical features will be standardized.
8. Logistic Regression and Random Forest models will be trained.
9. Diabetes risk predictions will be generated.
10. Evaluation metrics and visualizations will be displayed.
11. Prediction and analysis results will be exported.

## 🎓 Learning Outcomes

Through this project, I practiced:

- Biomedical Data Analysis
- Clinical Data Analysis
- Machine Learning Classification
- Logistic Regression
- Random Forest
- Feature Scaling
- Data Preprocessing
- Missing Value Handling
- Classification Metrics
- Confusion Matrix Analysis
- ROC-AUC Analysis
- Feature Importance
- Risk Prediction
- Data Visualization
- AI Applications in Biomedical Engineering

## ⚠️ Medical Disclaimer

This project is intended for educational and portfolio purposes only.

The dataset used in this project is synthetic and does not represent real patient data.

This system is not a medical diagnostic tool and should not be used to diagnose, treat, or make clinical decisions about patients.

## 👩🏽‍💻 Author

**Sylviana VIGNIGBE**

B.Tech Computer Science & Engineering  
Specialization: Artificial Intelligence & Machine Learning

## 📚 Project Purpose

This project was created as part of my learning journey in Biomedical Engineering, Data Science, Machine Learning, Artificial Intelligence, and Clinical Data Analysis.
