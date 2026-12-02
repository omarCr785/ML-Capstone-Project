# ML Capstone Project: Disease Prediction from Clinical Data (AIN3101)

**Team:** *(write your names here)*

This project runs the full machine learning pipeline on two UCI datasets, **Chronic Kidney Disease (CKD)** as the main dataset and **Indian Liver Patient (ILPD)** as a second one: data loading, EDA, preprocessing, three models of three different types, evaluation, and a written report.

* **Final report:** [project_report.pdf](project_report.pdf)
* **Google Colab notebook (Runtime > Run all):** https://colab.research.google.com/github/YOUR-USERNAME/ML-Capstone-Project/blob/main/notebooks/ML_Project_Notebook.ipynb

## Datasets

### 1. Chronic Kidney Disease (main dataset)

| | |
|---|---|
| Name | Chronic Kidney Disease (CKD) |
| Source | https://archive.ics.uci.edu/dataset/336/chronic+kidney+disease |
| Authors | Soundarapandian, Rubini, Eswaran (2015) |
| License | CC BY 4.0 |
| Size | 400 patients, 24 features + class (250 CKD, 150 not CKD) |
| Missing values | 1012 cells (marked `?` in the original file) |

Files in `data/`:

* `chronic_kidney_disease_full.arff`: the original file from UCI (kept unchanged)
* `chronic_kidney_disease_info.txt`: the dataset description from UCI
* `ckd.csv`: the cleaned table used by the notebook (stray tabs and malformed rows fixed, `?` replaced by empty values, no patient removed)

### 2. Indian Liver Patient, ILPD (second dataset)

| | |
|---|---|
| Source | https://archive.ics.uci.edu/dataset/225/ilpd+indian+liver+patient+dataset |
| Authors | Ramana, Venkateswarlu (2012) |
| License | CC BY 4.0 |
| Size | 583 patients, 10 features (416 liver patients, 167 not), 4 missing cells, 13 duplicated rows (kept) |

`data/ilpd.csv` is the original file with column names added (the original has no header). `selector` = 1 means liver patient, 2 means not.

## Tasks and models

| Task | Model | Target | Metrics |
|---|---|---|---|
| Regression | Linear Regression | `hemo` (haemoglobin) | MSE, RMSE, R² |
| Classification | Logistic Regression, Decision Tree | `class` (CKD or not) | Accuracy, Confusion Matrix, Precision, Recall, F1 |
| Clustering | K-Means (no labels) | none | Elbow method, Silhouette Score |

Both datasets go through the three tasks. For ILPD the regression target is `albumin` (the `ag_ratio` column is excluded because it is computed from albumin) and the classification target is `selector`.

Preprocessing (learned on the training data only): median imputation for numeric columns, most-frequent imputation for categorical columns, one-hot encoding, standard scaling, stratified 80/20 train/test split (seed 42). Hyper-parameters are tuned with 5-fold cross-validation on the training set.

## Results summary

*(Numbers from one run of the notebook with seed 42. Re-run the notebook and check that your numbers match before you copy them into the report.)*

| Task | Model | Result |
|---|---|---|
| **CKD** Regression | Linear Regression | RMSE 1.68 g/dl, R² 0.75 (baseline that predicts the mean: RMSE 3.42, R² -0.05) |
| **CKD** Classification | Logistic Regression | Accuracy 0.975, Precision 1.00, Recall 0.96 (2 false negatives, 0 false positives) |
| **CKD** Classification | Decision Tree | Accuracy 0.975, Precision 0.98, Recall 0.98 (1 false negative, 1 false positive) |
| **CKD** Clustering | K-Means, K = 3 | Silhouette 0.208 |
| **ILPD** Regression | Linear Regression | RMSE 0.42 g/dl, R² 0.72 (baseline: RMSE 0.81, R² -0.01) |
| **ILPD** Classification | Logistic Regression | Accuracy 0.752, Precision 0.76, Recall 0.95 (4 FN, 25 FP) |
| **ILPD** Classification | Decision Tree | Accuracy 0.718, Precision 0.78, Recall 0.84 (13 FN, 20 FP) |
| **ILPD** Clustering | K-Means, K = 2 | Silhouette 0.485 (one small cluster of severe cases, the rest mixed) |

On CKD the test set has only 80 patients, so the two classifiers cannot be called clearly different, and the elbow curve has no sharp bend (K = 2 and K = 3 are both reasonable). ILPD is much harder: always answering "liver patient" already gives 0.71 accuracy, and Logistic Regression reaches its high recall by calling many healthy patients sick (25 false positives).

All figures are in `results/`.

## Project structure

```
ML-Capstone-Project/
├── data/
│   ├── chronic_kidney_disease_full.arff
│   ├── chronic_kidney_disease_info.txt
│   ├── ckd.csv
│   └── ilpd.csv
├── notebooks/
│   └── ML_Project_Notebook.ipynb
├── results/                (figures and result tables)
├── requirements.txt
├── README.md
└── project_report.pdf
```

## How to run

**In Colab:** open the Colab link above. In the first code cell set `GITHUB_USER` to the GitHub username that owns this repository, then choose `Runtime > Run all`.

**Locally:**

```bash
git clone https://github.com/YOUR-USERNAME/ML-Capstone-Project.git
cd ML-Capstone-Project
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook notebooks/ML_Project_Notebook.ipynb
```

## Limitations

Small datasets (400 and 583 patients) from one region (India), one train/test split, small tuning grids. The models are for study only and are not medical advice.
