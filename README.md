# Heart Disease Prediction Using Machine Learning

## Overview
This project looks at whether a patient is likely to have heart disease using machine learning and clinical data from the UCI Cleveland Heart Disease dataset.

I used two models, Logistic Regression and Random Forest, and compared how they performed on the same binary classification problem. The main goal was to practice the full workflow: cleaning the data, preparing it for modeling, evaluating the results, and understanding which model made more sense for this dataset.

## Dataset
- Source: UCI Machine Learning Repository – Cleveland Heart Disease dataset
- Size: 303 records
- Features: 13 clinical variables, including age, sex, cholesterol, chest pain type, and maximum heart rate
- Target:
  - 1 = heart disease
  - 0 = no heart disease

## Tools Used
- Python
- Jupyter Notebook
- pandas
- numpy
- scikit-learn
- matplotlib
- seaborn

## What I Did
For this project, I:
- loaded and cleaned the dataset
- handled missing values
- encoded categorical variables and scaled numeric ones
- split the data into training and testing sets
- trained Logistic Regression and Random Forest models
- compared them using common classification metrics

The evaluation included:
- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC
- Confusion Matrices
- 5-fold Cross-Validation

## Results
Both models performed well, but Logistic Regression gave slightly better results overall on this dataset.

Some of the outputs in this repo include:
- confusion matrices
- ROC curve
- cross-validation summary
- Random Forest feature importance chart
- Logistic Regression coefficient plot

## Repository Structure
heart-disease-prediction-ml/
├── Heart_Disease_ML.ipynb
├── README.md
├── data/
│   ├── heart-disease.names
│   └── processed.cleveland.data
└── results/
    ├── cm_logreg.png
    ├── cm_random_forest.png
    ├── cv_summary.csv
    ├── feature_importance_top10.png
    ├── logreg_coefficients.png
    ├── roc_test.png
    └── test_comparison.csv

## How to Run
First, install the required libraries:

pip install pandas numpy scikit-learn matplotlib seaborn

Then open Heart_Disease_ML.ipynb in Jupyter Notebook or JupyterLab and run the cells in order.

## What I Learned
This project gave me more hands-on practice in data cleaning, preprocessing, model comparison, and evaluation.

One thing that stood out to me was that a simpler model can still perform better than a more complex one, especially on a smaller dataset. In this case, Logistic Regression ended up performing slightly better than Random Forest, which made the comparison more interesting.

## References
- Dua, D., & Graff, C. (2019). UCI Machine Learning Repository: Heart Disease (Cleveland). University of California, Irvine.
- Detrano, R., et al. (1989). International application of a new probability algorithm for the diagnosis of coronary artery disease. The American Journal of Cardiology, 64(5), 304–310.
- Pedregosa, F., et al. (2011). Scikit-learn: Machine Learning in Python. Journal of Machine Learning Research, 12, 2825–2830.
