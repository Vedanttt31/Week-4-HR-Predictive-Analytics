# Week 4 – HR Predictive Analytics: Employee Attrition Prediction

## Project Overview

This project focuses on predicting employee attrition using **Machine Learning** techniques and the IBM HR Analytics Employee Attrition & Performance dataset.

The objective is to identify patterns in employee data that may be associated with attrition and develop classification models that can help HR teams make data-driven decisions and improve employee retention strategies.

Two machine learning algorithms were implemented and compared:
- Logistic Regression
- Decision Tree Classifier

## Objectives

- Prepare and preprocess HR employee data for machine learning.
- Identify factors associated with employee attrition.
- Develop and train classification models.
- Evaluate model performance using multiple classification metrics.
- Compare models and select the preferred model.
- Explore practical applications of predictive analytics in HR.

## Dataset Information

**Dataset:** IBM HR Analytics Employee Attrition & Performance

| Dataset Details | Value |
|---|---:|
| Total Records | 1,470 |
| Cleaned Columns | 32 |
| Training Records | 1,176 |
| Testing Records | 294 |
| Features After Encoding | 44 |
| Target Variable | Attrition |

The target variable, `Attrition`, indicates whether an employee left the organization.

### Target Distribution

- Employees who stayed: 1,233 (83.88%)
- Employees who left: 237 (16.12%)

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

## Methodology

The project follows these steps:

1. **Data Loading:** Imported the cleaned HR dataset.
2. **Data Preprocessing:** Separated input features and the target variable and removed the employee identifier.
3. **Categorical Encoding:** Applied one-hot encoding to categorical variables.
4. **Train-Test Split:** Divided the dataset into 80% training and 20% testing data using stratified sampling.
5. **Feature Scaling:** Applied StandardScaler for Logistic Regression.
6. **Model Training:** Trained Logistic Regression and Decision Tree classifiers using balanced class weights.
7. **Model Evaluation:** Compared both models using classification metrics.
8. **Feature Importance:** Analysed important employee attributes influencing model predictions.
9. **Model Saving:** Saved the selected Logistic Regression model using Joblib.

## Model Performance Comparison

Both models were evaluated using the same testing dataset.

| Evaluation Metric | Logistic Regression | Decision Tree |
|---|---:|---:|
| Accuracy | 75.17% | 77.21% |
| Precision | 34.52% | 35.71% |
| Recall | 61.70% | 53.19% |
| F1-Score | 44.27% | 42.74% |
| ROC-AUC | 79.83% | 65.17% |

### Key Findings

- Decision Tree achieved slightly higher accuracy and precision.
- Logistic Regression achieved higher recall, F1-score, and ROC-AUC.
- Logistic Regression correctly identified 29 out of 47 actual attrition cases.
- Overtime and total working years were among the important features identified by both models.

### Final Model Selection

**Logistic Regression** was selected as the preferred model because it achieved better recall, F1-score, and ROC-AUC.

Since identifying employees who may leave is a key objective, recall was given particular importance. The model is intended as a decision-support tool, not as a definitive judgment about individual employees.

## Visualizations

The project includes the following visualizations:

- Confusion Matrix Comparison
- ROC Curve Comparison
- Logistic Regression Feature Importance
- Decision Tree Feature Importance

These visualizations help explain model performance, classification errors, and the employee attributes used by the models.

## Repository Structure

```text
Week-4-HR-Predictive-Analytics/
│
├── Week_4_HR_Attrition_Prediction.ipynb
├── HR_Attrition_Logistic_Regression.pkl
├── Week_4_HR_Metrics_and_Attrition_Prediction_Report.pdf
├── README.md
├── requirements.txt
│
└── Results/
    ├── Model_Performance_Comparison.csv
    ├── Confusion_Matrix_Comparison.png
    ├── ROC_Curve_Comparison.png
    ├── Logistic_Regression_Feature_Importance.csv
    └── Decision_Tree_Feature_Importance.csv
```

## How to Run the Project

1. Clone or download this repository.
2. Install the required Python libraries.
3. Open `Week_4_HR_Attrition_Prediction.ipynb` in Google Colab or Jupyter Notebook.
4. Upload the cleaned HR dataset when prompted by the notebook.
5. Execute the notebook cells sequentially to reproduce the analysis and model evaluation.

Install dependencies using:

```bash
pip install -r requirements.txt
```

## Limitations

- The dataset contains an imbalanced target variable.
- The selected model produces false-positive predictions.
- Model evaluation was performed using a single train-test split.
- Feature associations do not establish causation.
- Further validation on additional organizational datasets is required before real-world deployment.

## Conclusion

This project demonstrates the application of Machine Learning in HR Analytics through employee attrition prediction. By comparing Logistic Regression and Decision Tree models, the analysis highlights how predictive analytics can help identify potential attrition patterns and support workforce planning and employee retention strategies.

---

**Project:** Week 4 – HR Metrics & Predictive Analytics  
**Domain:** Human Resources Analytics | Machine Learning  
**Author:** Vedant Girme
