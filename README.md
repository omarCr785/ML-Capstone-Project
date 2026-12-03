# ML Capstone Project: Chronic Kidney Disease (AIN3101)

**Team:** Abdelmoez Taher Mahmoud, Omar Mohamed Gomaa, Shady Milad Loz

The full machine learning pipeline on the UCI **Chronic Kidney Disease** dataset: data loading, EDA, preprocessing, three models of three different types, evaluation, and a written report.

* **Final report:** [project_report.pdf](project_report.pdf)
* **Google Colab notebook (Runtime > Run all):** https://colab.research.google.com/github/omarCr785/ML-Capstone-Project/blob/main/notebooks/ML_Project_Notebook.ipynb

## Dataset

| | |
|---|---|
| Source | https://archive.ics.uci.edu/dataset/336/chronic+kidney+disease |
| Authors | Soundarapandian, Rubini, Eswaran (2015) |
| License | CC BY 4.0 |
| Size | 400 patients, 24 features + class (250 CKD, 150 not CKD) |
| Missing values | 1012 cells (marked `?` in the original file) |

Files in `data/`:

* `chronic_kidney_disease_full.arff`: the original file from UCI (unchanged)
* `chronic_kidney_disease_info.txt`: the dataset description from UCI
* `ckd.csv`: the cleaned table used by the notebook (stray tabs and malformed rows fixed, `?` replaced by empty values, no patient removed)

## Tasks and models

| Task | Model | Target | Metrics |
|---|---|---|---|
| Regression | Linear Regression | `hemo` (haemoglobin) | MSE, RMSE, R² |
| Classification | Logistic Regression | `class` (CKD or not) | Accuracy, Confusion Matrix, Precision, Recall |
| Clustering | K-Means (no labels) | none | Elbow method, Silhouette Score |

Preprocessing (learned on the training data only): median imputation for numeric columns, most-frequent imputation for categorical columns, one-hot encoding, standard scaling, 80/20 train/test split (seed 42).

## Results (seed 42)

| Task | Result |
|---|---|
| Regression | RMSE 1.68 g/dl, R² 0.75 |
| Classification | Accuracy 0.988, Precision 1.00, Recall 0.98 (1 false negative, 0 false positives, 80 test patients) |
| Clustering | K = 3, Silhouette 0.208 |

The test set is small (80 patients), and the elbow curve has no sharp bend (K = 2 and K = 3 are both reasonable). Details are in the report.

## Project structure

```
ML-Capstone-Project/
├── data/
├── notebooks/
│   └── ML_Project_Notebook.ipynb
├── results/                (figures)
├── requirements.txt
├── README.md
└── project_report.pdf
```

## How to run

**In Colab:** open the Colab link above and choose `Runtime > Run all`. The notebook downloads the data from this repository, so the repository must stay public.

**Locally:**

```bash
git clone https://github.com/omarCr785/ML-Capstone-Project.git
cd ML-Capstone-Project
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook notebooks/ML_Project_Notebook.ipynb
```

## Limitations

Small dataset (400 patients) from one region (India), one train/test split, no hyper-parameter tuning. The models are for study only and are not medical advice.
