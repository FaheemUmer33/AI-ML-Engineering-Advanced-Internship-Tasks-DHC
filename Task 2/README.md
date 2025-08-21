# 📊 Task 2: Telco Customer Churn Prediction

This project implements an **end-to-end machine learning pipeline** to predict whether a telecom customer will **churn** (leave the service) or stay. The solution leverages the **Scikit-learn Pipeline API** for production-ready, reusable workflows, ensuring scalability and maintainability.

---

## 📁 Dataset

- **Source**: [Kaggle - Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)  
- **Path (via KaggleHub)**:  
  ```python
  import kagglehub
  path = kagglehub.dataset_download("blastchar/telco-customer-churn")
  print("Path to dataset files:", path)

Description: The dataset contains customer demographics, account information, and service usage details for a telecom company. The target variable is Churn, which indicates whether the customer discontinued the service.

🎯 Objectives
Build a reusable ML pipeline with Scikit-learn

Implement data preprocessing (scaling, encoding, missing value handling)

Train models such as Logistic Regression and Random Forest

Perform hyperparameter tuning using GridSearchCV

Export the trained pipeline with joblib for future use

Deploy the pipeline in a simple Gradio app for real-time predictions

⚙️ Tech Stack
Python

Pandas / NumPy – Data manipulation

Scikit-learn – Pipelines, models, and hyperparameter tuning

Joblib – Model export and reusability

Gradio – User-friendly interface for predictions

🚀 Implementation Steps
Load Dataset – Downloaded via KaggleHub.

Preprocessing –

Handled missing values

Encoded categorical variables using OneHotEncoder

Scaled numerical features using StandardScaler

Pipeline Construction – Combined preprocessing and models with Scikit-learn’s Pipeline.

Model Training – Evaluated Logistic Regression and Random Forest.

Hyperparameter Tuning – Used GridSearchCV to find optimal parameters.

Export Pipeline – Saved final model with joblib.

Deployment – Built an interactive Gradio app to make predictions.

📊 Results
Best Model: Random Forest Classifier

Performance Metrics: Evaluated using Accuracy, Precision, Recall, and F1-score

The pipeline provides class probabilities (likelihood of churn vs. not churn).

🖥️ Gradio App
The project includes a Gradio interface where users can input customer details (e.g., tenure, contract type, monthly charges) and receive churn predictions in real time.

Example Input:
Customer: SeniorCitizen=No, Contract=Month-to-month, InternetService=Fiber optic, MonthlyCharges=85



Output:
Prediction: Churn (Yes/No)
Probability: {Churn: 0.72, Not Churn: 0.28}


📌 Key Learnings
End-to-end ML pipeline construction

Reusability and production readiness with Scikit-learn Pipelines

Importance of hyperparameter tuning with GridSearchCV

Model deployment with Gradio for real-world usability