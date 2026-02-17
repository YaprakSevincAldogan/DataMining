# Diabetes Classification

A data mining project with machine learning that compares SVM and KNN on the Pima Indians Diabetes dataset, with and without missing value imputation.

## What we did

Some columns (Glucose, BloodPressure, SkinThickness, Insulin, BMI) had biologically invalid zero values. We replaced them with NaN and filled them using column means, then trained both models on the original and cleaned versions to see how it affected accuracy.

## Dataset

Pima Indians Diabetes Database — 768 rows, 8 features, binary target (0: no diabetes, 1: diabetes)

https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database

## How to run
```bash
pip3 install -r requirements.txt
python main.py
```

Make sure diabetes.csv is in the same folder as main.py.

## Results

On the original data, SVM got ~76% and KNN got ~74% accuracy. After filling missing values with column means, both models improved slightly.

