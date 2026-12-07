# Machine Learning Projects

A collection of hands-on machine learning projects using Python and scikit-learn, covering classification, preprocessing, dimensionality reduction, and model evaluation.

## Projects

| Notebook | Focus | Dataset source |
|---|---|---|
| [Census Income Classification](notebooks/census-income-classification.ipynb) | Data cleaning and Logistic Regression, Decision Tree, and Random Forest | [UCI Adult dataset](https://archive.ics.uci.edu/dataset/2/adult); fetched automatically in the notebook |
| [Heart Disease Prediction](notebooks/heart-disease-prediction.ipynb) | Cleveland dataset exploration and classifier comparison | [UCI Heart Disease dataset](https://archive.ics.uci.edu/dataset/45/heart+disease); fetched automatically in the notebook |
| [Smoking Behaviour Classification](notebooks/smoking-behaviour-classification.ipynb) | EDA, LDA dimensionality reduction, and classification | `datasets/smoking.csv` |
| [Credit Card Fraud Detection](notebooks/credit-card-fraud-detection.ipynb) | Fraud detection and tree-based model comparison | [Kaggle credit card fraud dataset](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud); downloaded automatically with KaggleHub |
| [Customer Churn Prediction](notebooks/customer-churn-prediction.ipynb) | Customer churn exploration, preprocessing, and classification experiments | `datasets/customer_churn.csv`; loaded directly from this GitHub repository |
| [Handwritten Digit Classification](notebooks/handwritten-digit-classification.ipynb) | Digit images, PCA/LDA, and classification | Built-in scikit-learn digits dataset |

## Repository structure

```text
machine_learning_projects/
├── datasets/
│   ├── customer_churn.csv
│   └── smoking.csv
├── notebooks/
│   └── six project notebooks
└── README.md
```

## Tools

Python · Pandas · NumPy · Scikit-learn · Matplotlib · Seaborn · Jupyter / Google Colab · ucimlrepo

## Running the notebooks

Open a notebook in GitHub and use **Open in Colab**, or download it and run it in Jupyter. The Census Income and Heart Disease notebooks fetch their datasets directly from UCI using `ucimlrepo`; they do not require manual dataset uploads. Customer Churn loads its CSV directly from this GitHub repository. Smoking Behaviour reads `datasets/smoking.csv`. Credit Card Fraud downloads its public Kaggle dataset with KaggleHub. Handwritten Digit Classification uses the built-in scikit-learn dataset.

For local CSV datasets, keep the `datasets/` folder alongside `notebooks/` and update the notebook loading path if running from a different working directory.

## Dataset attribution

- Adult: Becker, B. & Kohavi, R. (1996). UCI Machine Learning Repository. https://doi.org/10.24432/C5XW20. CC BY 4.0.
- Heart Disease: Janosi, A., Steinbrunn, W., Pfisterer, M., & Detrano, R. (1989). UCI Machine Learning Repository. https://doi.org/10.24432/C52P4X. CC BY 4.0.

## Review notes before presenting

- **Credit Card Fraud:** the current notebook compares models mainly with accuracy, which can be misleading for highly imbalanced data. Improve it with a stratified split and precision, recall, F1, and PR-AUC; also ensure the scaled amount feature is actually used.
- **Customer Churn:** the notebook includes an exploratory Linear Regression attempt even though churn is a categorical target. The later classification section is the appropriate direction; remove or clearly label the regression experiment before presenting it as a finished model.
- **Census Income:** review categorical encoding, feature scaling, and stratified evaluation before treating the model scores as final.
- **Heart Disease and Smoking Behaviour:** rerun the notebooks from a clean runtime and report class-wise metrics, not accuracy alone.

These are learning/portfolio projects, not production-ready models. Rerun each notebook and verify its metrics before quoting results in a resume or interview. Repository copies retain the original code cells but clear saved outputs and embedded screenshots to keep files lightweight.
