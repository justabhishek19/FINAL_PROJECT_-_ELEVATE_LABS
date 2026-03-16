📊 Customer Churn Analysis and Prediction

A machine learning project that analyse and predicts whether a telecom customer is likely to churn (leave the service) based on their demographic information, service usage, and billing data etc.

Customer churn prediction is crucial for telecom companies because retaining existing customers is significantly cheaper than acquiring new ones. By identifying customers who are likely to churn, companies can take proactive steps to improve retention.

---

🚀 Project Objective

The goal of this project is to:

- Analyze telecom customer data
- Identify patterns and factors that lead to customer churn
- Build machine learning models to predict churn
- Evaluate model performance and determine the best model

---

📂 Dataset

The project uses the Telco Customer Churn dataset.

The dataset contains customer-level information such as:

- Customer demographics
- Internet services subscribed
- Phone services
- Contract type
- Payment method
- Monthly charges
- Total charges
- Customer tenure
- Churn status

Target Variable

"Churn"

- Yes → Customer left the company
- No → Customer stayed with the company

---

🧹 Data Cleaning & Preprocessing

Several issues were identified and resolved during preprocessing:

- Converted "TotalCharges" from string to numeric
- Handled missing values in "TotalCharges"
- Converted "SeniorCitizen" into categorical format
- Removed "customerID" as it does not contribute to prediction
- Encoded categorical variables using One-Hot Encoding
- Encoded target variable using Label Encoding

The dataset was then split into training and testing sets.

---

📊 Exploratory Data Analysis (EDA)

Exploratory Data Analysis was performed to understand customer behavior and churn patterns.

Key Insights

- Customers with short tenure are more likely to churn.
- Customers with higher monthly charges tend to churn more.
- Month-to-month contract customers have the highest churn rate.
- Customers using fiber optic internet services show higher churn.
- Customers paying through electronic check have higher churn probability.

These insights highlight important customer segments that require attention for retention strategies.

---

⚙️ Feature Engineering

The following preprocessing steps were applied before training models:

- One-hot encoding of categorical variables
- Label encoding for the target variable
- Handling class imbalance in the dataset
- Train-test split for model evaluation

---

🤖 Machine Learning Models Used

The following machine learning models were trained and evaluated:

- Decision Tree Classifier
- Random Forest Classifier
- XGBoost Random Forest

---

📈 Model Evaluation

Models were evaluated using:

- Accuracy Score
- Confusion Matrix
- Classification Report

Among the models tested, Random Forest achieved the best overall performance for predicting customer churn.

---

📌 Key Features Influencing Churn

Based on the analysis and model results, the most influential factors affecting churn include:

- Customer Tenure
- Contract Type
- Payment Method
- Monthly Charges

Understanding these factors can help telecom companies design targeted retention strategies.

---

🛠 Technologies Used

Programming Language

- Python

Libraries

- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost 

---
🎯 Conclusion

Customer churn prediction can be effectively addressed using machine learning models. By analyzing customer behavior patterns such as tenure, contract type, and payment method, businesses can identify high-risk customers and implement proactive retention strategies.
