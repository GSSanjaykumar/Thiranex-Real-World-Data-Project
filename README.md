# Credit Card Default Prediction Using Machine Learning

## Project Overview
This project focuses on predicting whether a credit card customer is likely to default on their next payment using machine learning classification algorithms.

The project uses financial and demographic data to analyze customer payment behavior and build predictive models.

## Dataset Information
- **Total Records:** 30,000
- **Total Features:** 25
- **Target Variable:** `default payment next month`

### Key Features
- Credit limit (LIMIT_BAL)
- Gender, education and marital status
- Customer age
- Previous payment history
- Bill amounts
- Previous payment amounts

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Project Workflow
1. Dataset loading and exploration
2. Data cleaning and preprocessing
3. Exploratory Data Analysis (EDA)
4. Correlation analysis and visualization
5. Feature preparation
6. Machine learning model development
7. Model evaluation and comparison

## Machine Learning Models

Two classification algorithms were implemented:

- Logistic Regression
- Random Forest Classifier

## Model Performance

| Metric | Logistic Regression | Random Forest |
|---|---:|---:|
| Accuracy | 67.88% | **80.32%** |
| Precision | 36.81% | **56.51%** |
| Recall | **63.07%** | 47.78% |
| F1 Score | 46.49% | **51.78%** |
| ROC-AUC | 71.04% | **76.67%** |

**Best Overall Model: Random Forest Classifier**

Random Forest achieved better accuracy, F1 score and ROC-AUC compared to Logistic Regression.

## Visualizations
The project includes:
- Default Payment Distribution
- Correlation Heatmap
- Model Performance Comparison

## Expected Outcome
Developed practical experience in data analysis, exploratory data analysis, machine learning classification and model evaluation using a real-world financial dataset.

## Project Files
- `thiranex_project_4_credit_card_default_prediction.ipynb` – Complete project notebook
- `default_distribution.png` – Target distribution visualization
- `correlation_heatmap.png` – Feature correlation visualization
- `model_comparison.csv` – Model performance comparison
- `classification_report.csv` – Classification evaluation
- `statistical_summary.csv` – Statistical summary

## Author
**Sanjay Kumar G S**

GitHub: [GSSanjaykumar](https://github.com/GSSanjaykumar)
