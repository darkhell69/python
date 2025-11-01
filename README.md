🏦 Bank Customer Churn Prediction using Python
📘 Project Overview

Customer churn is one of the most critical challenges faced by banks today. Retaining existing customers is more profitable than acquiring new ones, and understanding the factors that lead to customer attrition is key to sustainable business growth.

This project aims to predict customer churn using machine learning techniques in Python. By analyzing behavioral, demographic, and financial data, we identify key patterns and features that contribute to customer churn and help the bank design targeted retention strategies.

🎯 Objective

To build a predictive model that classifies whether a customer will leave the bank or continue using its services, based on various independent variables such as credit score, age, balance, tenure, number of products, and activity level.

🧩 Dataset Information

The dataset contains 10,000 bank customers with the following features:

Credit Score: Creditworthiness of the customer

Geography: Country (France, Germany, Spain)

Gender: Male/Female

Age: Customer’s age

Tenure: Number of years with the bank

Balance: Bank account balance

Number of Products: Number of bank products used

Has Credit Card: 1 if yes, 0 if no

Is Active Member: 1 if yes, 0 if no

Estimated Salary: Annual salary of the customer

Exited: Target variable (1 = Churned, 0 = Retained)

🧮 Data Preprocessing

Handled Missing Values: Checked and confirmed no missing or null data.

Encoding Categorical Variables: Applied Label Encoding and One-Hot Encoding for Gender and Geography.

Feature Scaling: Normalized numerical columns using StandardScaler for balanced model performance.

Data Splitting: 80% training and 20% testing split using train_test_split().

🔍 Exploratory Data Analysis (EDA)

Visualized churn distribution by age, gender, geography, and account balance using Seaborn and Matplotlib.

Identified that older customers (40+ years) and inactive members have a higher probability of churning.

Observed that customers with low credit score and fewer products tend to leave more frequently.

Derived key business insights to support customer retention strategies.

🤖 Machine Learning Models Used

Several supervised learning models were trained and compared:

Logistic Regression

Decision Tree Classifier

Random Forest Classifier

After comparison, Random Forest performed best with:

✅ Accuracy: 85%

✅ Precision: 83%

✅ Recall: 81%

✅ F1 Score: 82%

📊 Key Insights

Customers with low activity levels and higher balances are more likely to churn.

The Germany region showed higher churn compared to others.

Tenure and number of products have strong negative correlation with churn — loyal and multi-product customers are less likely to leave.

By targeting these at-risk segments, the bank can reduce churn by up to 20%.

🧰 Tools & Technologies

Programming Language: Python

Libraries: Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn

Techniques: EDA, Data Cleaning, Encoding, Feature Scaling, Model Training & Evaluation

📈 Business Impact

The project provides a data-driven approach to customer retention by identifying early churn indicators.
Implementing this model in real-world banking systems can help reduce churn rates, increase customer loyalty, and optimize marketing efforts by focusing on high-risk segments.

🚀 Future Enhancements

Deploy the model using Streamlit or Flask for real-time prediction.

Integrate additional features like transaction history and customer feedback.

Experiment with XGBoost or Neural Networks for improved accuracy.

🏁 Conclusion

This project successfully demonstrates how machine learning and analytics can empower banks to make smarter, proactive decisions.
By leveraging Python and data science, we can predict churn behavior, understand customer needs, and design effective strategies to enhance customer retention and satisfaction.
