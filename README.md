# Heart Disease Classification

This project applies supervised machine learning to predict heart disease risk from patient health indicators. It focuses on preparing clinical tabular data, exploring important patterns, training multiple classification models, and comparing their performance to identify the most reliable approach.

## Project Overview

The notebook walks through a full classification workflow:

- Problem definition for heart disease prediction.
- Dataset description, including features and target variable.
- Data preparation, including missing-value checks, duplicate handling, encoding, and feature scaling.
- Exploratory data analysis using descriptive statistics and visualizations.
- Training and evaluating multiple classification algorithms.
- Comparing model results and identifying the strongest and weakest models.
- Recommendations based on model performance and interpretability.

## Dataset

The dataset contains patient-level health attributes related to heart disease diagnosis.

Key columns include:

- `age` - patient age.
- `sex` - biological sex indicator.
- `cp` - chest pain type.
- `trestbps` - resting blood pressure.
- `chol` - serum cholesterol.
- `fbs` - fasting blood sugar indicator.
- `restecg` - resting electrocardiographic results.
- `thalach` - maximum heart rate achieved.
- `exang` - exercise-induced angina indicator.
- `oldpeak` - ST depression induced by exercise.
- `slope`, `ca`, `thal` - additional cardiac test indicators.
- `target` - diagnosis label used as the prediction target.

## Models

The project compares:

- Decision Tree classifier.
- Rule-based classifier.
- Naive Bayes classifier.
- Neural network classifier using a multilayer perceptron.

The comparison uses classification metrics such as accuracy, precision, recall, and F1-score, along with confusion matrices to understand each model's strengths and weaknesses.

## Files

- `Heart_Disease_Classification.ipynb` - main notebook containing the full analysis and model comparison.
- `data/heart.csv` - heart disease dataset.
- `requirements.txt` - Python dependencies needed to run the notebook.

## Setup

Install the required packages:

```bash
pip install -r requirements.txt
```

Then open the notebook:

```bash
jupyter notebook Heart_Disease_Classification.ipynb
```

## Notes

The notebook expects the dataset at `data/heart.csv`.
