# Machine Learning Projects

A collection of hands-on machine learning projects using Python and scikit-learn, covering classification, preprocessing, dimensionality reduction, and model evaluation.

## Projects

| Notebook | Focus |
|---|---|
| [Census Income Classification](notebooks/census-income-classification.ipynb) | Data cleaning and Logistic Regression, Decision Tree, and Random Forest |
| [Heart Disease Prediction](notebooks/heart-disease-prediction.ipynb) | Cleveland dataset exploration and classifier comparison |
| [Smoking Behaviour Classification](notebooks/smoking-behaviour-classification.ipynb) | EDA, LDA dimensionality reduction, and classification |
| [Credit Card Fraud Detection](notebooks/credit-card-fraud-detection.ipynb) | Fraud detection and tree-based model comparison |
| [Customer Churn Prediction](notebooks/customer-churn-prediction.ipynb) | Customer churn exploration, preprocessing, and classification experiments |
| [Handwritten Digit Classification](notebooks/handwritten-digit-classification.ipynb) | Digit images, PCA/LDA, and classification |

## Tools

Python · Pandas · NumPy · Scikit-learn · Matplotlib · Seaborn · Jupyter / Google Colab

## Running the notebooks

Open a notebook in GitHub and use **Open in Colab**, or download it and run it in Jupyter. Each notebook begins with its expected dataset and setup notes. Dataset files are not bundled here unless the notebook uses a built-in scikit-learn dataset.

## Review notes before presenting

- **Credit Card Fraud:** the current notebook compares models mainly with accuracy, which can be misleading for highly imbalanced data. Improve it with a stratified split and precision, recall, F1, and PR-AUC; also ensure the scaled amount feature is actually used.
- **Customer Churn:** the notebook includes an exploratory Linear Regression attempt even though churn is a categorical target. The later classification section is the appropriate direction; remove or clearly label the regression experiment before presenting it as a finished model.
- **Census Income:** review categorical encoding, feature scaling, and stratified evaluation before treating the model scores as final.
- **Heart Disease and Smoking Behaviour:** rerun the notebooks from a clean runtime and report class-wise metrics, not accuracy alone.

These are learning/portfolio projects, not production-ready models. Rerun each notebook and verify its metrics before quoting results in a resume or interview. Repository copies retain the original code cells but clear saved outputs and embedded screenshots to keep files lightweight.
