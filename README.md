# Credit Card Fraud Detection using Machine Learning
## Table of Contents

- Project Description
- Objective
- Dataset
- Technologies Used
- Project Workflow
- Exploratory Data Analysis
- Machine Learning Models
- Results
- Key Learnings
- Future Improvements

## Project Description

This project aims to detect fraudulent credit card transactions using machine learning techniques. The model is trained on the Kaggle Credit Card Fraud Detection dataset and focuses on handling the severe class imbalance present in the data. Multiple approaches are compared to achieve an effective balance between precision and recall. 

## Objective

- Detect fraudulent credit card transactions using machine learning.
- Handle severe class imbalance using different techniques.
- Compare multiple models and evaluation strategies.
- Select the most suitable model based on business-oriented metrics such as Precision, Recall, F1-score, and ROC-AUC.

## Dataset

The project uses the **Credit Card Fraud Detection** dataset available on Kaggle.

- Total Transactions: 284,807
- Features: 30 input features + 1 target column
- Target:
  - 0 → Genuine Transaction
  - 1 → Fraudulent Transaction

The dataset is highly imbalanced, with fraudulent transactions accounting for less than 0.2% of the total data.

> Due to GitHub's file size limits, the dataset is not included in this repository.

> Download it from Kaggle and place it inside the `data/` folder.

## Technologies Used

- Python
- Pandas
- Numpy
- matplotlib
- seaborn
- Scikit-learn
- imbalanced-learn (SMOTE)
- Jupyter Notebook

## Project Workflow

1. Loaded and explored the dataset.
2. Performed Exploratory Data Analysis (EDA).

### Class Distribution

![Class Distribution](images/class_distribution.png)

The dataset is highly imbalanced, making fraud detection a challenging classification problem.

---

3. Visualized feature relationships.

### Correlation Heatmap

![Correlation Heatmap](images/correlation_heatmap.png)

Most features are PCA-transformed and exhibit low correlation with each other.

---

4. Split the dataset into training and testing sets.

5. Applied feature scaling using StandardScaler.

6. Trained Logistic Regression.

7. Applied threshold tuning.

8. Applied class weighting.

9. Trained Random Forest.

### ROC Curve

![ROC Curve](images/roc_curve.png)

The Random Forest model achieved an ROC-AUC score of **0.9684**.

10. Applied SMOTE.

11. Compared all models.

## Exploratory Data Analysis

The following analyses were performed:

- Dataset overview
- Missing value analysis
- Class distribution
- Transaction amount distribution
- Boxplot for outlier detection
- Correlation heatmap

## Machine Learning Models

The following models and techniques were implemented:

- Logistic Regression
- Logistic Regression with Threshold Tuning
- Logistic Regression using Class Weights
- Random Forest
- Random Forest with SMOTE

## Results

| Model | Precision | Recall | F1 | ROC-AUC |
|-------|----------:|-------:|---:|--------:|
| Logistic Regression | 0.83 | 0.63 | 0.72 | 0.9605 |
| Logistic Regression (Threshold = 0.3) | 0.73 | 0.69 | 0.71 | 0.9605 |
| Logistic Regression (Balanced) | 0.06 | 0.92 | 0.11 | - |
| Random Forest | **0.94** | **0.82** | **0.87** | 0.9630 |
| Random Forest + SMOTE | 0.85 | **0.81** | 0.83 | **0.9575** |

## Key Learnings

- Handling highly imbalanced datasets.
- Understanding the trade-off between Precision and Recall.
- Threshold tuning for business-specific requirements.
- Comparing multiple machine learning models.
- Using SMOTE to address class imbalance.
- Evaluating models using ROC-AUC, Precision, Recall, and F1-score.

## Future Improvements

- Hyperparameter tuning using GridSearchCV.
- Experiment with XGBoost and LightGBM.
- Explain predictions using SHAP.
- Deploy the model using Streamlit.
- Build a real-time prediction API using FastAPI.
- Perform hyperparameter tuning using RandomizedSearchCV.

## Project Structure

Credit-Card-Fraud-Detection/
│
├── data/
│   └── .gitkeep
│
├── images/
│   ├── class_distribution.png
│   ├── correlation_heatmap.png
│   └── roc_curve.png
│
├── notebooks/
│   └── Credit_Card_Fraud_Detection_End_to_End.ipynb
│
├── requirements.txt
├── README.md
└── .gitignore

## Author

**Priyanshu**



