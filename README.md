Task 8: Random Forest – Breast Cancer Classification
Objective:-
Implement a Random Forest ensemble model, compare it against a Decision Tree, and analyze feature importances using the Breast Cancer dataset.

 Files:-
File                        Description
random_forest_task8.py      Main Python script
rf_analysis.png             Visualization (accuracy, ROC, feature importance, confusion matrix)
README.md                   This file

Tools & Libraries:-
Python 3
scikit-learn
pandas, numpy
matplotlib, seaborn


Dataset:-
Breast Cancer Wisconsin Dataset (built into scikit-learn)

569 samples | 30 features | 2 classes: Malignant / Benign


 What I Did:-
Step 1 – Load & Explore Data
Loaded the dataset using sklearn.datasets.load_breast_cancer() and checked class distribution (357 benign, 212 malignant).
Step 2 – Train/Test Split
80/20 stratified split to preserve class balance.
Step 3 – Train Both Models

RandomForestClassifier(n_estimators=100)
DecisionTreeClassifier()

Step 4 – Evaluate & Compare
Metric                           Random Forest                                     Decision Tree
Test Accuracy                     95.61%                                            91.23% 
ROC-AUC                           0.9937                                            0.9157
5-Fold CV Accuracy                95.61%                                            91.73%
Step 5 – Feature Importance
Top features identified by Random Forest: worst perimeter, worst concave points, mean concave points.
