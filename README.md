Decision Tree Classification – Social Network Ads

This project demonstrates a Decision Tree Classification model applied to the Social_Network_Ads dataset.
The goal is to predict whether a user will purchase a product based on their Age and Estimated Salary.

🚀 Features

Data preprocessing

Train/test split

Feature scaling

Model training using DecisionTreeClassifier

Evaluation with accuracy, precision, recall, F1-score

Confusion matrix visualization

Saving the trained model with joblib

📂 Dataset

The dataset used:
data/Social_Network_Ads.csv
Contains features:

Age

EstimatedSalary

Purchased (target)

🧠 Model

The classifier used:

DecisionTreeClassifier(criterion="entropy", random_state=42)


Evaluation metrics and confusion matrix are also included to assess performance.

💾 Saving the Model

The trained model is saved to:

models/svm_classifier.pkl