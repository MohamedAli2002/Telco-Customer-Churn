# Telco Customer Churn Prediction

This is a Machine Learning based project to predict Customer churning in a Telco Company based on some features which are [ "customerID", 'gender', 'SeniorCitizen', 'Partner', 'Dependents', 'tenure', 'PhoneService', 'MultipleLines', 'InternetService', 'OnlineSecurity', 'OnlineBackup', 'DeviceProtection', 'TechSupport', 'StreamingTV', 'StreamingMovies', 'Contract', 'PaperlessBilling', 'PaymentMethod', 'MonthlyCharges', 'TotalCharges']. By applying Classification Models like ( Random Forest and Logistic Regression ).


## Requirements

- Python 3.12 or later


## Install the required packages

```bash
$ pip install -r requirements.txt
```


## Dataset Description

- The Dataset is Telco-Customer-Churn.csv [ which contains 7043 rows with 21 Columns ].


## Data Preprocessing

- Dropping **customerID** column.
- Filling Nan values in **TotalCharges** column with the **median**.
- Converting categorical features into **binary** vectors using **OneHotEncoder**
- Converting the dependent variable to numeric format using **LabelEncoder**

## Classification Models

- After performing EDA, we noticed that The dataset contains a mix of continuous and categorical features, which makes these models suitable

- **Logistic Regression** provides a strong baseline and helps evaluate linear relationships between features and churn probability.

- **Random Forest** is a non-linear ensemble model that can effectively handle mixed feature types and capture complex interactions among variables.

Therefore, we selected **Random Forest** and **Logistic Regression**, which are more suitable for handling this case.

## Cross-Validation

- We used **k-flod cross-validation** to ensure that the model generalizes well to unseen data and to reduce the risk of overfitting.


## Evaluation

|           | Random Forest   | Logistic Regression     |
| :-------  | :------:        | -------:                |
| Accuracy  | 0.78            | 0.80                    |
| Precision | 0.60            | 0.64                    |
| Recall    | 0.47            | 0.52                    |
| F1 Score  | 0.53            | 0.57                    |
| ROC-AUC   | 0.80            | 0.82                    |


## Conclusion
After seeing the Results we can say **Logistic Regression** model is slightly better than **Random Forest Classifier** model. In the Future we will try using **LightGBM**.