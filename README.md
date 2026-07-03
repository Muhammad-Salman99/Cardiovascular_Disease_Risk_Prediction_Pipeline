# Cardiovascular Disease Risk Prediction Pipeline

## 📌 Project Overview
This project is an end-to-end Data Science pipeline developed for the Data Science Mini Project at the University of Engineering & Technology (UET), Peshawar. It utilizes machine learning to predict the presence of cardiovascular disease in patients based on non-invasive clinical indicators.

## 👥 Team Members
* **Muhammad Salman** - [Registration Number]
* **[Teammate 2 Name]** - [Registration Number]
* **[Teammate 3 Name]** - [Registration Number]

## 📊 Dataset 
* **Source:** [Kaggle Cardiovascular Disease Dataset](https://www.kaggle.com/datasets/sulianova/cardiovascular-disease-dataset)
* **Records:** 70,000 baseline observations.
* **Features:** 12 raw clinical attributes (Age, Height, Weight, Blood Pressure, Cholesterol, etc.).

## 🚀 Machine Learning Workflow
1. **Data Preprocessing:** Handled exact duplicates and applied clinical bounding filters to remove biological outliers in blood pressure readings.
2. **Feature Engineering:** Calculated physiological indicators like `BMI` and `Pulse Pressure`. Applied Standard Scaling and One-Hot Encoding.
3. **Feature Selection:** Utilized Recursive Feature Elimination (RFE) and Tree-based feature importance.
4. **Modeling:** 
   * Baseline: `Logistic Regression`
   * Advanced: `Random Forest Classifier`, `XGBoost Classifier` (Tuned via GridSearchCV)
   * Dimensionality Reduction: `PCA` (3 components)
5. **Evaluation:** The fine-tuned XGBoost model achieved the highest performance metrics, visualized via Confusion Matrices and ROC-AUC curves.

## 📂 Repository Structure
* `cardio_train.csv` - The original dataset (must be downloaded from Kaggle).
* `Data_Science_Project_Code.ipynb` - The complete Jupyter Notebook containing EDA, engineering, and modeling code.
* `Final_Project_Report.pdf` - Comprehensive 10-page documentation of the methodology and results.
* `Project_Presentation.pdf` - Slide deck used for final evaluation.

## ⚙️ How to Run
1. Clone this repository.
2. Ensure you have Python installed along with `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`, and `xgboost`.
3. Open the Jupyter Notebook and run all cells sequentially.