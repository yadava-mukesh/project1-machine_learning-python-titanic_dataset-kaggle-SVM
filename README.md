Titanic Survival Prediction 🛳️
📌 Project Overview

This project focuses on predicting passenger survival on the Titanic dataset (Kaggle) using Machine Learning classification models. The goal is to build strong baseline models, apply proper preprocessing, and improve performance through hyperparameter tuning.

📊 Dataset

Source: Kaggle Titanic Dataset

Rows: 891

Target Variable: Survived (0 = No, 1 = Yes)

🔧 Data Preprocessing

Handled missing values (Age, Embarked)

Encoded categorical variables (Sex, Embarked)

Feature scaling using StandardScaler

Train–test split with cross-validation

🤖 Models Implemented
1️⃣ Logistic Regression (Baseline)

Train Accuracy: ~80%

Cross-Validation Accuracy: ~80%

Test Accuracy: ~77%

2️⃣ Support Vector Machine (SVM)

Applied feature scaling

Tuned hyperparameters (C, gamma, kernel) using GridSearchCV

Train Accuracy: ~84%

Cross-Validation Accuracy: ~82%

Test Accuracy: ~81%

📈 Evaluation Metrics

Accuracy Score

Cross-Validation

Confusion Matrix

Classification Report

🛠️ Tech Stack

Python

Pandas, NumPy

Matplotlib, Seaborn

Scikit-learn

📌 Key Learnings

Importance of feature scaling for distance-based models

How cross-validation prevents overfitting

Impact of hyperparameter tuning on model performance

Building strong baselines before complex models

🚀 Next Steps

Feature engineering (FamilySize, Title extraction)

Try tree-based models (Random Forest, Gradient Boosting)

Improve recall for survived passengers

📬 Contact

Feel free to connect with me on LinkedIn to discuss analytics, ML projects, or learning journeys.
