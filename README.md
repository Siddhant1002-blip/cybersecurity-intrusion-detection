# Cybersecurity Intrusion Detection System (NSL-KDD)

A machine learning project that looks at network connections and decides whether each one is **normal or an attack**, and which **type of attack** it is (DoS, Probe, R2L, U2R).

Team: Name 1 (Roll No.), Name 2 (Roll No.), Name 3 (Roll No.)

## What is inside this folder

```
IDS_Project/
├── README.md                  <- this file
├── REPORT.md                  <- full project report (with graphs and results)
├── IDS_Project_Colab.ipynb    <- the whole project in ONE notebook (EDA -> preprocessing -> models -> dashboard)
├── requirements.txt           <- libraries needed
├── data/
│   └── NSL_KDD_full_dataset.csv   <- the dataset (147,907 connections)
└── images/                    <- all graphs used in the report
```

## How to run it in Google Colab (easiest way)

1. Go to **colab.research.google.com** and sign in.
2. Click **File -> Upload notebook** and choose `IDS_Project_Colab.ipynb`.
3. Click **Runtime -> Run all**.
4. When the notebook asks for the data file, click the button that appears and choose `data/NSL_KDD_full_dataset.csv`.
5. Wait about 2 to 5 minutes. All graphs and results appear in the notebook.

Libraries are already installed in Colab, so nothing else is needed.

## How to run it from GitHub in Colab

1. Upload this whole folder to a **public** GitHub repository.
2. In Colab choose **File -> Open notebook -> GitHub**, paste your repository link and open the notebook.
3. In the first data cell, replace the file-loading code with:
   `data = pd.read_csv("https://raw.githubusercontent.com/USERNAME/REPO/main/data/NSL_KDD_full_dataset.csv")`

## How to run it on your own computer

```
pip install -r requirements.txt jupyter
jupyter notebook IDS_Project_Colab.ipynb
```

## Dataset
**NSL-KDD** (improved version of KDD Cup 1999) from the Canadian Institute for Cybersecurity. The official train and test files were combined and de-duplicated into one file. 147,907 connections, 41 features and an attack label (76,967 normal and 70,940 attacks).

## Main results (test set)

| Model | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|
| Logistic Regression (baseline) | 0.9728 | 0.9540 | 0.9633 | 0.9938 |
| Random Forest | 0.9972 | 0.9939 | 0.9956 | 0.9997 |
| Gradient Boosting | 0.9978 | 0.9939 | 0.9959 | 0.9999 |

Attack type detection (Random Forest): macro F1 = 0.9585.
Anomaly detection (Isolation Forest, trained on normal traffic only): ROC-AUC = 0.9702.

See `REPORT.md` for the details and for the limitations of these numbers.
