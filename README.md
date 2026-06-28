# NovaGen Health Risk Prediction

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)
![scikit-learn](https://img.shields.io/badge/scikit-learn-ML-green)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458)

**Tags:** supervised-learning, classification, ensemble-learning, healthcare, scikit-learn, jupyter

## Author

- Name: Mohd. Afzal
- Degree: B.Tech CSE
- Specialization: AI & Machine Learning

## Project Overview

This project is part of the Supervised Machine Learning Assignment 5 and focuses on building a predictive model to classify individuals as either healthy or unhealthy based on health-related indicators. The goal is to support biomedical research decisions such as participant selection for studies and risk-based population stratification.

The dataset contains health records from 9,800 individuals and includes both numerical and categorical features such as age, BMI, blood pressure, cholesterol, glucose level, sleep, exercise, stress, smoking, alcohol use, diet, mental health, physical activity, medical history, allergies, and blood group.

## Objective

Develop a supervised classification model that predicts the target label:

- Healthy
- Unhealthy

The model is evaluated primarily using recall, since failing to detect an unhealthy individual can have serious consequences in clinical and research settings.

## Dataset

File: novagen_dataset.csv

### Features Included
- Age
- BMI
- Blood_Pressure
- Cholesterol
- Glucose_Level
- Heart_Rate
- Sleep_Hours
- Exercise_Hours
- Water_Intake
- Stress_Level
- Smoking
- Alcohol
- Diet
- MentalHealth
- PhysicalActivity
- MedicalHistory
- Allergies
- Diet_Type__Vegan
- Diet_Type__Vegetarian
- Blood_Group_AB
- Blood_Group_B
- Blood_Group_O
- Target

## Tech Stack

- Python
- Jupyter Notebook
- pandas
- NumPy
- scikit-learn

## Project Workflow

1. Load and inspect the dataset
2. Split the dataset into training and testing sets
3. Standardize numerical features
4. Train multiple classification models
5. Compare performance using accuracy and recall
6. Select the best-performing model for deployment-style use

## Models Implemented

The notebook compares the following classifiers:

- Logistic Regression
- K-Nearest Neighbors (KNN)
- Random Forest Classifier
- Gradient Boosting Classifier
- Voting Classifier (ensemble)

## Results Summary

Based on the notebook results:

- Logistic Regression: strong baseline performance
- KNN: improved recall
- Random Forest: best overall performance based on recall
- Gradient Boosting: strong ensemble performance
- Voting Classifier: competitive ensemble approach

The best-performing model for this assignment is the Random Forest Classifier, which achieved the highest recall and strong overall accuracy.

## Setup Instructions

### 1. Clone or open the project folder

### 2. Install required packages

```bash
pip install pandas numpy scikit-learn jupyter
```

### 3. Run the notebook

```bash
jupyter notebook novagen.ipynb
```

## Project Files

- novagen.ipynb - main notebook containing data loading, preprocessing, model training, and evaluation
- novagen_dataset.csv - dataset used for model training and testing
- README.md - project documentation

## Notes

This project demonstrates the use of supervised learning and ensemble methods for binary classification in a healthcare context. It highlights how model selection should prioritize recall when the cost of false negatives is high.
