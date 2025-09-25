# LUNG-CANCER-PREDICTION-
Lung Cancer Prediction project using the dataset from Kaggle

## PROJECT OVERVIEW 
This project focuses on predicting lung cancer using patient data, analyzing how age and lifestyle behaviors influence cancer risk, and providing actionable insights for prevention and healthcare planning.

## OBJECTIVE 

Key goals:

1. Identify key factors influencing lung cancer risk.
2. Predict the likelihood of lung cancer based on patient data.
3. Visualize cancer rates by age groups and behaviors.

## DATA UNDERSTANDING 

Dataset review: Loaded the CSV in Python to inspect columns and types.

import pandas as pd

data = pd.read_csv("/mnt/data/cancer patient data sets.csv")
print(data.info())
print(data.head())

Typical columns: Age, Gender, Smoking, Alcohol, DustExposure, LungCancer (target).

Data checks: missing values, duplicates, categorical vs numerical features.

## METHODOLOGY 

Steps:

1. Data cleaning
2. Encode categorical variables 
3. Exploratory Data Analysis (EDA) – visualize age distribution, behaviors vs lung cancer rates.
4. Model selection – Logistic Regression, Random Forest, or XGBoost for prediction.
5. Evaluate model performance (accuracy, confusion matrix, ROC curve).

## PYTHON AND POWER BI IMPLEMENTATION 

1. Data Preparation
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import LabelEncoder
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import accuracy_score, confusion_matrix

2. Encode categorical columns
label_encoders = {}
for col in ['Gender', 'Smoking', 'Alcohol', 'DustExposure']:
    le = LabelEncoder()
    data[col] = le.fit_transform(data[col])
    label_encoders[col] = le

3. Features and target
X = data.drop('LungCancer', axis=1)
y = data['LungCancer']

4. Split data
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

5. Model Training

model = RandomForestClassifier()
model.fit(X_train, y_train)

6. Predictions
y_pred = model.predict(X_test)

7. Evaluate
print("Accuracy:", accuracy_score(y_test, y_pred))
print("Confusion Matrix:\n", confusion_matrix(y_test, y_pred))

## DASHBOARD (Power BI)
https://github.com/Joshua-atsorglo/LUNG-CANCER-PREDICTION-/blob/main/file_00000000a70461f480c552c10d0951fa.png

1. Load dataset in Power BI Desktop (cancer patient data sets.csv).

### Create visuals:
Bar Chart: Rate of lung cancer by Age groups.
Stacked Column Chart: Lung cancer cases vs behaviors (Smoking, Alcohol, DustExposure).
Slicer: Add filters for Gender or Age group.

###Data transformation:
Group ages (e.g., 20-30, 31-40) using Power BI’s “Group By” feature.

## INSIGHT 

Patients aged 50-60 with a history of smoking and alcohol consumption have the highest lung cancer incidence.

## RECOMMENDATIONS & CONCLUSIONS 

##Recommendations:

1. Public health campaigns targeting high-risk age groups.

2. Screening programs for patients with risky behaviors.

3. Lifestyle modification awareness.

###Conclusion:

This project demonstrates how age and lifestyle behaviors influence lung cancer risk. Predictive models and dashboards provide insights for preventive healthcare and informed decision-making.
