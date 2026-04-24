📘 Project Title:
Heart Disease Prediction Using Machine Learning

👨‍💻 Author:
Rafael Angelo Tibayan
CSCI 111 – Introduction to Artificial Intelligence
Ateneo de Manila University

---

🧠 Project Overview
This project uses machine learning to predict whether a patient has heart disease based on their clinical data.
It applies two supervised learning algorithms — Logistic Regression and Random Forest — using the UCI Cleveland Heart Disease dataset.
The goal is to demonstrate how AI models can assist in early medical screening and decision support.

---

📊 Dataset
- Source: UCI Machine Learning Repository – Heart Disease (Cleveland)
- Instances: 303
- Features Used: 13 clinical attributes (e.g., age, sex, cholesterol, max heart rate)
- Target: Presence of heart disease (1 = disease, 0 = no disease)

---

⚙️ Files Included
Heart_Disease_Prediction/
├── Heart_Disease_ML_Template_Lite.ipynb     →  Jupyter Notebook (source code)
├── processed.cleveland.data / heart.csv     →  Dataset used
├── Slides/Heart_Disease_Presentation.pdf    →  Slide deck
├── Presentation_Video.mp4                   →  Recorded presentation (~15–20 min)
└── README.txt                               →  This file

---

🧩 How to Run the Program
1. Requirements:
   - Python 3.11 or newer
   - Jupyter Notebook or JupyterLab
   - Libraries:
     pandas
     numpy
     scikit-learn
     matplotlib
     seaborn

   Install with:
   pip install pandas numpy scikit-learn matplotlib seaborn

2. Steps:
   - Open Heart_Disease_ML_Template_Lite.ipynb in Jupyter.
   - Run each cell in order (Shift + Enter).
   - The notebook will:
     • Load and clean the dataset
     • Encode categorical variables and scale numerical features
     • Train and evaluate both Logistic Regression and Random Forest models
     • Display metrics (accuracy, recall, precision, F1, ROC AUC) and graphs

---

📈 Expected Output
The notebook prints and plots:
- Data summary and missing values
- Model performance comparison tables
- Confusion matrices
- ROC curves
- Cross-validation averages
- Feature importance chart (Random Forest)

Result Summary:
Logistic Regression achieved slightly higher performance than Random Forest across all key metrics, with superior recall and ROC-AUC.

---

🎬 Presentation
A Zoom-recorded presentation (Presentation_Video.mp4) explains the project’s workflow, methods, and results following the accompanying Canva slide deck.

---

📚 References
- Dua, D., & Graff, C. (2019). UCI Machine Learning Repository: Heart Disease (Cleveland). University of California, Irvine.
- Detrano, R., et al. (1989). International application of a new probability algorithm for the diagnosis of coronary artery disease. The American Journal of Cardiology, 64(5), 304–310.
- Pedregosa, F., et al. (2011). Scikit-learn: Machine Learning in Python. Journal of Machine Learning Research, 12, 2825–2830.
