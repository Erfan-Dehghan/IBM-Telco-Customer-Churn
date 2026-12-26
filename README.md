# IBM Telco Customer Churn Prediction

## Project Overview

This project focuses on predicting customer churn using the IBM Telco Customer Churn dataset.

Customer churn refers to the situation in which customers stop using a company's services. Predicting churn can help businesses identify customers who are more likely to leave and take steps to improve customer retention.

The main objective of this project is to explore customer data, perform data preprocessing, and build a machine learning model to predict customer churn.

## Dataset

The project uses the IBM Telco Customer Churn dataset.

The dataset contains customer information, including:

- Demographic information
- Services subscribed to by customers
- Account information
- Payment methods
- Customer tenure
- Churn status

The target variable is `Churn`, which indicates whether a customer has left the company (`Yes`) or stayed (`No`).

## Technologies and Libraries

- Python
- Pandas
- Scikit-learn
- Jupyter Notebook

## Project Workflow

The project follows these main steps:

1. **Data Loading:** Importing the dataset using Pandas.
2. **Data Inspection:** Examining the dataset structure, data types, and missing values.
3. **Data Preprocessing:** Handling missing values and converting data types.
4. **Feature Selection:** Separating input features from the target variable.
5. **Train-Test Split:** Dividing the dataset into training and testing sets.
6. **Feature Engineering:**
   - Standardizing numerical features using `StandardScaler`.
   - Encoding categorical features using `OneHotEncoder`.
7. **Model Training:** Training a Logistic Regression classifier.
8. **Model Evaluation:** Evaluating the model using:
   - Accuracy
   - Confusion Matrix
   - Precision
   - Recall
   - F1-score

## Machine Learning Model

This project uses **Logistic Regression**, a supervised machine learning algorithm commonly used for binary classification problems.

The model predicts whether a customer is likely to leave the company or remain a customer.

## Project Structure

```text
IBM-Telco-Customer-Churn/
│
├── data/
│   └── WA_Fn-UseC_-Telco-Customer-Churn.csv
│
├── notebooks/
│   └── analysis.ipynb
│
├── requirements.txt
└── README.md
```

## Installation and Usage

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the project directory

```bash
cd IBM-Telco-Customer-Churn
```

### 3. Install the required libraries

```bash
pip install -r requirements.txt
```

### 4. Run the Jupyter Notebook

```bash
jupyter notebook
```

Open `notebooks/analysis.ipynb` and run the notebook cells.

## Future Improvements

- Evaluate additional classification algorithms.
- Perform hyperparameter tuning.
- Improve model performance through feature engineering.
- Use cross-validation for more reliable evaluation.
- Build a complete preprocessing and modeling pipeline using Scikit-learn.

## Author

**Erfan Dehghan**

GitHub: https://github.com/Erfan-Dehghan