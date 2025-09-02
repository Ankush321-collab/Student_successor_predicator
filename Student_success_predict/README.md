# Student Success Prediction Model

This machine learning project predicts student academic success (Pass/Fail) based on various behavioral and academic factors.

## Overview

The project uses Logistic Regression to predict whether a student will pass or fail based on the following features:
- Study Hours
- Attendance
- Sleep Hours
- Past Score
- Internet Access

## Dataset

The project uses a dataset (`student_data.csv`) containing student information including:
- Study hours
- Attendance records
- Sleep patterns
- Previous academic performance
- Internet accessibility
- Final outcome (Pass/Fail)

## Technologies Used

- Python 3.x
- pandas: Data manipulation and analysis
- scikit-learn: Machine learning implementation
  - StandardScaler: Feature scaling
  - LabelEncoder: Categorical data encoding
  - LogisticRegression: Classification model
- matplotlib & seaborn: Data visualization

## Model Performance

The model's performance is evaluated using:
- Classification Report: Detailed accuracy metrics
- Confusion Matrix: Visual representation of prediction results

![Confusion Matrix](confusion_matrix.png)

The confusion matrix shows:
- True Negatives (Correctly predicted failures)
- False Positives (Incorrectly predicted passes)
- False Negatives (Incorrectly predicted failures)
- True Positives (Correctly predicted passes)

## Usage

1. Ensure you have all required libraries installed
2. Run the Jupyter notebook `succesor.ipynb`
3. Input student data when prompted:
   - Study hours
   - Attendance percentage
   - Past academic score
   - Sleep hours

The model will predict whether the student is likely to pass or fail.

## Features

1. **Data Preprocessing**
   - Handling missing values
   - Feature scaling using StandardScaler
   - Encoding categorical variables

2. **Model Training**
   - Train-test split (80-20)
   - Logistic Regression model fitting

3. **Interactive Predictions**
   - Real-time prediction based on user input
   - Error handling for invalid inputs

## Results

The model demonstrates good predictive performance as shown in the confusion matrix visualization. It can effectively distinguish between students likely to pass or fail based on their behavioral and academic patterns.

![alt text](image.png)
