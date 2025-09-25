# **Fraud Detection Project**

## **📌 Overview**
This project focuses on detecting fraudulent banking transactions using **machine learning**.  
The dataset contains **6.3 million transactions**, and the goal is to accurately identify fraudulent activities while minimizing false positives.

By combining **data exploration**, **feature engineering**, and **predictive modeling**, this project demonstrates how machine learning can help financial institutions **prevent fraud** and **reduce financial losses**.

---

## **📂 Dataset**
The dataset includes various features that describe each transaction:

| **Column**         | **Description** |
|--------------------|-----------------|
| `step`             | Time step of the transaction (in hours). |
| `type`             | Type of transaction (`CASH-IN`, `CASH-OUT`, `DEBIT`, `PAYMENT`, `TRANSFER`). |
| `amount`           | Amount of money transferred. |
| `nameOrig`         | Identifier of the origin account. |
| `oldbalanceOrg`    | Initial balance of the origin account. |
| `newbalanceOrig`   | Final balance of the origin account. |
| `nameDest`         | Identifier of the destination account. |
| `oldbalanceDest`   | Initial balance of the destination account. |
| `newbalanceDest`   | Final balance of the destination account. |
| `isFraud`          | **Target variable** (1 = Fraudulent, 0 = Legitimate). |
| `isFlaggedFraud`   | Transactions automatically flagged for review. |

---

## **🚀 Project Workflow**
The project is divided into the following steps:

1. **Data Understanding & Cleaning**
   - Loaded and inspected the dataset.
   - Verified there are no missing values.
   - Handled class imbalance.

2. **Exploratory Data Analysis (EDA)**
   - Visualized transaction types and fraud distribution.
   - Identified key patterns in `TRANSFER` and `CASH_OUT`.

3. **Feature Engineering**
   - Created new variables like:
     - `balanceDifforg = oldbalanceOrg - newbalanceOrig`
     - `balanceDiffDest = newbalanceDest - oldbalanceDest`
   - Encoded categorical variables with `OneHotEncoder`.

4. **Model Training**
   - Built a pipeline with:
     - `StandardScaler` for numerical features.
     - `OneHotEncoder` for categorical features.
     - **Logistic Regression** with class balancing.

5. **Evaluation**
   - Used metrics like **precision**, **recall**, **F1-score**, and **ROC-AUC**.
   - Focused on maximizing **recall for fraud detection**.

6. **Model Saving**
   - Exported the trained model using `joblib` for future deployment.

---

## **📊 Model Performance**
| Metric     | Legitimate (0) | Fraud (1) |
|------------|----------------|-----------|
| **Precision**  | **1.00**       | **0.02** |
| **Recall**     | **0.95**       | **0.94** |
| **F1-score**   | **0.97**       | **0.04** |

- **Accuracy:** 94.6%  
- The model catches most frauds (**high recall**), but many false positives occur (**low precision**).

> 💡 *Next step: Improve precision using advanced models like XGBoost or LightGBM.*

---

## **🛠️ Tech Stack**
- **Python**
- **Pandas**, **NumPy**
- **Matplotlib**, **Seaborn** (Visualization)
- **Scikit-learn** (Machine Learning)
- **Joblib** (Model saving)
- **Streamlit**(Deploiement)
