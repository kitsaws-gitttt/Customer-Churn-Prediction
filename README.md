# Customer Churn Prediction using Logistic Regression

Name : Swastik Sharma

Registration Number : 23BCY10012

Application Number : IN26011866

Batch Code : 1A

Registered Email ID : swastiksharma9000@gmail.com

College Email ID : swastik.23bcy10012@vitbhopal.ac.in

---

## Objective

The goal of this project is to build a Logistic Regression model that can predict whether a telecommunications customer is likely to churn. By analyzing customer demographics and service usage details, the model helps identify customers who may leave the company, allowing businesses to take proactive steps to improve customer retention.

---

## Dataset

This project uses the **Telco Customer Churn** dataset available on Kaggle.

**Dataset Link:**
https://www.kaggle.com/datasets/blastchar/telco-customer-churn

> **Note:** The dataset is not included in this repository. Please download it directly from the Kaggle link above.

---

## Libraries Used

The following Python libraries were used to complete this project:

* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

---

## Methodology

The project was completed using the following steps:

1. Loaded the dataset using Pandas.
2. Explored the data to understand its structure and features.
3. Identified numerical and categorical variables.
4. Checked for missing values and handled them appropriately.
5. Encoded categorical features using `LabelEncoder`.
6. Split the dataset into 80% training data and 20% testing data.
7. Standardized the feature values to improve model performance.
8. Trained a Logistic Regression model on the training data.
9. Predicted customer churn on the test data.
10. Evaluated the model using Accuracy, Precision, Recall, F1-Score, and a Confusion Matrix.

---

## Results

The Logistic Regression model achieved an overall **accuracy of approximately 82%**. It performed well in identifying customers who are likely to stay with the company and provided reasonable predictions for customers who may churn. The model's performance was evaluated using Accuracy, Precision, Recall, F1-Score, and a Confusion Matrix to gain a complete understanding of its effectiveness.

---

## Conclusion

This project demonstrates that Logistic Regression is an effective baseline model for predicting customer churn. Customer characteristics such as tenure, monthly charges, contract type, and payment method were found to have a noticeable influence on whether a customer stays or leaves. While the model produced good overall results, it was better at identifying customers who did not churn than those who did. Since Logistic Regression assumes a linear relationship between the input features and the target variable, it may not capture more complex customer behavior. Exploring more advanced machine learning models could further improve prediction performance.
