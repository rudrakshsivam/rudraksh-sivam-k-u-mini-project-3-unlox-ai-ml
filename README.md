# Diabetes Prediction using Logistic Regression

## Project Overview

This project uses Logistic Regression to predict diabetes outcomes using
the Pima Indians Diabetes Database from Kaggle.

## Objective

Predict the diabetes outcome: - `0` = No diabetes - `1` = Diabetes

## Dataset

-   **Dataset:** Pima Indians Diabetes Database
-   **Source:** Kaggle
-   **File:** `diabetes.csv`
-   **Size:** 768 rows and 9 columns

## Technologies Used

-   Python
-   Pandas
-   NumPy
-   Matplotlib
-   Seaborn
-   Scikit-learn
-   Google Colab / Jupyter Notebook

## Features Used

-   Pregnancies
-   Glucose
-   BloodPressure
-   SkinThickness
-   Insulin
-   BMI
-   DiabetesPedigreeFunction
-   Age

## Workflow

1.  Load and inspect the dataset.
2.  Replace invalid zero values with missing values where appropriate.
3.  Split the data into training and testing sets using an 80:20 split.
4.  Fill missing values using median imputation.
5.  Scale the features using `StandardScaler`.
6.  Train a Logistic Regression model with balanced class weights.
7.  Evaluate the model using classification metrics and a confusion
    matrix.
8.  Examine the model coefficients.

## Model Performance

The model achieved the following results on the test split:

  Metric                Score
  ----------- ---------------
  Accuracy      0.734 (73.4%)
  Precision     0.603 (60.3%)
  Recall        0.704 (70.4%)
  F1-score      0.650 (65.0%)
  ROC-AUC       0.813 (81.3%)

### Confusion Matrix

               Predicted 0   Predicted 1
  ---------- ------------- -------------
  Actual 0         TN = 75       FP = 25
  Actual 1         FN = 16       TP = 38

## Key Findings

-   The model achieved a ROC-AUC of 0.813.
-   It detected 70.4% of the positive cases in the test split.
-   Glucose and BMI had the strongest positive model coefficients.
-   Recall is important in this screening-style classification task
    because false negatives represent missed positive cases.

## How to Run

1.  Open the project notebook (`.ipynb`) in Google Colab or Jupyter
    Notebook.
2.  Upload `diabetes.csv` to the notebook environment, or update the
    dataset path if needed.
3.  Run the notebook cells in order to reproduce the preprocessing,
    training, evaluation, and visualizations.

## Repository Files

-   `Diabetes_Logistic_Regression.ipynb` --- project notebook
-   `diabetes.csv` --- dataset used in the project
-   `Diabetes_Logistic_Regression_Report.pdf` --- project report
-   `README.md` --- project description and results

## Limitation and Disclaimer

This is a small historical dataset representing a specific population.
This project is intended for learning machine learning classification
concepts only. It is **not intended for real medical diagnosis**.
