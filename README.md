# Diabetes Prediction Project (DS 301 Midterm)

## Overview
This project applies machine learning classification algorithms to predict the likelihood of a patient having diabetes based on diagnostic measurements. The analysis uses the **Pima Indians Diabetes Database** and compares three different predictive models:
- Logistic Regression
- K-Nearest Neighbors (KNN)
- Decision Tree

## Prerequisites
To run this notebook successfully, you will need the following Python libraries installed:
- `pandas`
- `numpy`
- `matplotlib`
- `scikit-learn`
- `jupyter`

You can install these dependencies using `pip`:
```bash
pip install pandas numpy matplotlib scikit-learn jupyter
```

## How to Run the Code
Follow these straightforward steps to execute the analysis:

1. **Verify Project Files:** Ensure that the Jupyter Notebook file (e.g., `Midterm_project copy.ipynb`) and the dataset (`diabetes.csv`) are downloaded and located in the very same directory.
2. **Launch Environment:** Open your terminal, command prompt, or VS Code, navigate to the project directory, and launch your Jupyter environment (if using terminal, type `jupyter notebook`).
3. **Open the Notebook:** Click on the `.ipynb` file to open it.
4. **Execute Cells Sequentially:** Run the notebook cells from top to bottom (using `Shift + Enter` or the "Run All" button). 

The script will automatically execute the following pipeline:
- Load the `diabetes.csv` dataset.
- Perform Data Preprocessing and handling outliers using `RobustScaler`.
- Train the Logistic Regression, KNN, and Decision Tree models.
- Generate and display the `classification_report` and visually plotted `Confusion Matrices` for model evaluation.

## Clinical Evaluation Note
During the final evaluation within the notebook, **Recall (Sensitivity)** for the diabetic class is prioritized over raw accuracy to minimize dangerous clinical False Negatives. Details and future improvement strategies (such as Ensemble Methods and SMOTE) are provided at the conclusion of the notebook.
