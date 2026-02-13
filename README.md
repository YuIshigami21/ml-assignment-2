# ML Assignment 2 - Classification Models Deployment

## Problem Statement

This project implements multiple classification models to detect breast cancer and classify them as accurately as possible.

## Dataset Description

The Breast Cancer Wisconsin dataset contains 569 samples and 30 numerical features.

## Models Used

* Logistic Regression
* Decision Tree
* KNN
* Naive Bayes
* Random Forest
* XGBoost

## Evaluation Metrics

* Accuracy
* AUC Score
* Precision
* Recall
* F1 Score
* MCC

## Observations

* Logistic Regression performs well due to linear separability.
* Decision Trees may overfit.
* KNN works well with scaling generally.
* Random Forest improves stability.
* XGBoost provides the best performance.

## Streamlit App Features

* Upload CSV test data
* Select model
* View evaluation metrics
* Confusion matrix display

## Model Performance Comparison

|ML Model|Accuracy|AUC|Precision|Recall|F1 Score|MCC|
|-|-|-|-|-|-|-|
|Logistic Regression|0.982|0.995|0.986|0.986|0.986|0.962|
|Decision Tree|0.903|0.904|0.942|0.903|0.922|0.796|
|KNN|0.956|0.979|0.959|0.972|0.966|0.905|
|Naive Bayes|0.930|0.987|0.944|0.944|0.944|0.849|
|Random Forest|0.956|0.992|0.958|0.972|0.966|0.905|
|XGBoost|0.956|0.990|0.947|0.986|0.966|0.906|

## 

Model Observations

|Model|Observation|
|-|-|
|Logistic Regression|Achieved the highest overall performance, shows strong linear separability in the dataset.|
|Decision Tree|Lower accuracy due to overfitting and sensitive to data variations.|
|KNN|Performed well, showing good neighborhood-based classification.|
|Naive Bayes|Delivered decent performance but limited by independence assumptions.|
|Random Forest|Improved stability and accuracy over Decision Tree by reducing overfitting.|
|XGBoost|Achieved excellent performance with strong recall and balanced predictions.|



