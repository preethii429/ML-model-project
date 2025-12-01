README – NSL-KDD Intrusion Detection (Gaussian Naive Bayes)
Overview

This project builds a machine-learning pipeline to classify network traffic using the NSL-KDD dataset. It includes data loading, preprocessing, training a Gaussian Naive Bayes model, and evaluating its performance.

Steps Performed

Install required libraries (scikit-learn, pandas, matplotlib).

Upload and load the NSL-KDD CSV file.

Encode categorical features and scale numerical values.

Split the dataset into training and testing sets.

Train a Gaussian Naive Bayes classifier.

Evaluate the model using:

Accuracy score

Confusion matrix

Class distribution bar chart

ROC curve & AUC score

Model Notes

Labels are encoded using LabelEncoder.

StandardScaler is applied to features.

ROC curve is generated for class 0 in a binary manner.

Accuracy may be low due to dataset complexity; alternative models can improve performance.

Output

The script prints:

Head and structure of the dataset

Model accuracy

Confusion matrix visualization

Class distribution plot

ROC curve and AUC value
