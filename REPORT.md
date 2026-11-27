# Project Report
# Cybersecurity Intrusion Detection System using Machine Learning

**Team:** Name 1 (Roll No.), Name 2 (Roll No.), Name 3 (Roll No.)
**Dataset:** NSL-KDD
**Code:** `IDS_Project_Colab.ipynb` (all results in this report come from that notebook)

---

## 1. Abstract
This project builds a machine learning system that checks network connections and decides whether each one is **normal or an attack**, and also which **type of attack** it is (DoS, Probe, R2L or U2R). We explored the NSL-KDD dataset, cleaned and prepared it (feature engineering, encoding, outlier handling, scaling), and compared three models. Gradient Boosting gave the best result (F1 = 0.996, ROC-AUC = 0.9999). We also added an Isolation Forest that detects unusual traffic without using attack labels, and a summary dashboard.

## 2. Introduction
Computer networks are attacked all the time. Traditional security tools use fixed rules and known attack patterns, so they miss new attacks and raise many false alarms. Machine learning can learn the behaviour of normal and malicious traffic from data and flag suspicious connections automatically.

## 3. Problem statement
Given the details of a network connection (protocol, bytes sent, error rates, login attempts and so on), predict:
1. whether it is normal or an attack (binary classification),
2. which attack type it belongs to (multi-class classification),
3. whether it looks unusual compared to normal traffic (anomaly detection).

## 4. Objectives
- Explore and understand the data with graphs (EDA).
- Prepare the data properly (cleaning, encoding, outlier handling, scaling).
- Train and compare several models using precision, recall, F1 and ROC-AUC.
- Identify the attack type and explain which features matter.
- Detect unusual traffic with anomaly detection.
- Present the results in a simple dashboard.

## 5. Dataset
**NSL-KDD** is an improved version of the KDD Cup 1999 dataset, from the Canadian Institute for Cybersecurity. We combined the official train and test files and removed duplicates.

| Item | Value |
|---|---|
| Connections | 147,907 |
| Original columns | 42 (41 features + label) |
| Normal / Attack | 76,967 / 70,940 |
| Missing values | 0 |

Attack types (grouped from the raw labels):

| Type | Meaning | Rows |
|---|---|---|
| Normal | Normal traffic | 76,967 |
| DoS | Flooding a server so users cannot use it | 52,985 |
| Probe | Scanning the network for weak spots | 13,954 |
| R2L | Outsider trying to get remote access | 3,882 |
| U2R | Normal user trying to become admin | 119 |

## 6. Exploratory Data Analysis
**Class distribution.** Normal and attack traffic are fairly balanced, but R2L and U2R are very rare. One attack, `neptune` (a DoS flood), makes up nearly two thirds of all attack rows.

![Class distribution](images/01_class_distribution.png)

**Categorical features.** The protocol matters a lot: 84.5% of `icmp` connections are attacks, 49.4% of `tcp` and 19.4% of `udp`. The connection flag also separates traffic well (`SF` is mostly normal, `S0` and `REJ` are mostly attacks).

![Categorical features](images/02_categorical_features.png)

**Numeric features.** Byte and duration features are extremely skewed. For example the skewness of `src_bytes` is 302.4, so a few huge values dominate. Normal and attack traffic have different shapes, which gives the models something to learn.

![Numeric distributions](images/03_numeric_distributions.png)

**Boxplots.** Attack types have different typical ranges. DoS attacks have a very high connection `count` (median around 160) compared with normal traffic (median around 4).

![Boxplots](images/04_boxplots_by_category.png)

**Correlation.** `same_srv_rate`, `dst_host_srv_count`, `dst_host_same_srv_rate` and `logged_in` have the strongest negative link with attacks, and the `serror_rate` family has the strongest positive link.

![Correlation with target](images/05_correlation_with_target.png)
![Correlation heatmap](images/06_correlation_heatmap.png)

## 7. Preprocessing
1. **Cleaning.** No duplicates or missing values were found. We removed `num_outbound_cmds`, which has the same value in every row.
2. **Feature engineering.** We created 9 behaviour features: `total_bytes`, `bytes_per_second`, `src_bytes_per_second`, `dst_bytes_per_second`, `src_dst_byte_ratio`, `connections_per_second`, `failed_login_rate`, `error_rate_total` and `host_error_rate_total`.
3. **Encoding.** One-hot encoding of `protocol_type`, `service` and `flag`. This gives 130 input features.
4. **Train/test split.** 80% / 20% (118,325 / 29,582 rows), stratified by attack type. All steps after this learn only from the training set.
5. **Outlier detection and removal.**
   - *Detection:* IQR rule on `duration`, `src_bytes`, `dst_bytes`, `count` and `srv_count`.
   - *Finding:* the plain IQR rule flags 40.7% of the training rows, including 19.2% of all attack rows. Network data has long tails and many zeros, and attacks are unusual by nature, so removing everything flagged would delete real attack patterns.
   - *Removal:* we only removed **extreme** values from **normal** training traffic: rows above the 99.9th percentile of `duration` (16,894), `src_bytes` (2,194,619) or `dst_bytes` (407,150). This removed 137 rows (0.12%). Attack rows and the test set were never touched.

   ![Before removal](images/07_outliers_before.png)
   ![After removal](images/08_outliers_after.png)
6. **Scaling and standardization.** Skewed features got a log transform (for example skewness of `src_bytes` went from 302.4 to 0.3, `dst_bytes` from 94.7 to 0.4). Then `StandardScaler` set every number column to average 0 and spread 1, learned from the training set only.

   ![Scaling](images/09_scaling_src_bytes.png)

## 8. Models
| Model | Why |
|---|---|
| Logistic Regression | Simple baseline with a straight decision boundary |
| Random Forest | Many decision trees voting together |
| Gradient Boosting | Trees built one after another, each correcting the previous |
| Isolation Forest | Anomaly detection, trained on normal traffic only |

For attack type detection we used Random Forest with `class_weight="balanced"` so that the rare classes (R2L, U2R) count as much as the large ones. We did not use SMOTE, to keep the pipeline simple.

## 9. Results

### 9.1 Normal vs attack (test set, 29,582 connections)
| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| Logistic Regression | 0.9652 | 0.9728 | 0.9540 | 0.9633 | 0.9938 |
| Random Forest | 0.9957 | 0.9972 | 0.9939 | 0.9956 | 0.9997 |
| **Gradient Boosting** | **0.9960** | **0.9978** | **0.9939** | **0.9959** | **0.9999** |

The best model (Gradient Boosting) missed 86 attacks and raised 31 false alarms out of 29,582 connections.

![ROC curves](images/10_roc_curves.png)
![Model comparison](images/11_model_comparison.png)
![Confusion matrix](images/12_confusion_matrix_binary.png)

### 9.2 Attack type (Random Forest)
| Type | Precision | Recall | F1 | Test rows |
|---|---|---|---|---|
| Normal | 0.997 | 0.996 | 0.996 | 15,394 |
| DoS | 0.999 | 1.000 | 0.999 | 10,597 |
| Probe | 0.994 | 0.997 | 0.995 | 2,791 |
| R2L | 0.945 | 0.956 | 0.951 | 776 |
| U2R | 0.870 | 0.833 | 0.851 | 24 |

Macro F1 = 0.9585. U2R is the hardest type, but there are only 24 U2R rows in the test set, so that score is not very stable.

![Attack type confusion matrix](images/13_confusion_matrix_attack_types.png)

### 9.3 Important features
The ten most important features were `src_bytes`, `dst_bytes`, `total_bytes`, `bytes_per_second`, `src_bytes_per_second`, `connections_per_second`, `count`, `dst_host_srv_count`, `src_dst_byte_ratio` and `host_error_rate_total`. Six of them are features we created ourselves, so the feature engineering step helped. Correlated features share importance, so the exact order should not be over-interpreted.

![Feature importance](images/14_feature_importance.png)

### 9.4 Anomaly detection (Isolation Forest)
Trained on normal traffic only, with the alert limit set at the 95th percentile of normal training scores: precision 0.9343, recall 0.7826, F1 0.8518, ROC-AUC 0.9702. It scores lower than the supervised models, which is expected because it never saw an attack. Its advantage is that it needs no attack labels and can flag new attack types.

![Isolation Forest scores](images/15_isolation_forest_scores.png)

### 9.5 Dashboard
The dashboard summarises the alerts, the share of each traffic type that was flagged, the services most involved in alerts, and the anomaly scores per traffic type.

![Dashboard](images/16_dashboard.png)

## 10. Conclusion
Gradient Boosting and Random Forest detect attacks very well on this dataset (F1 about 0.996), and clearly beat the Logistic Regression baseline (F1 0.963). Attack types are identified with macro F1 = 0.9585, with U2R the weakest class. Isolation Forest shows that unusual traffic can be found without attack labels (ROC-AUC 0.970). Careful preprocessing, especially the log transform and the cautious outlier handling, was important because the data is heavily skewed and many "outliers" are real attacks.

## 11. Limitations
- The split is random. Scores are usually higher than on the official NSL-KDD test file, which contains attack types missing from training, so these numbers should not be compared directly with papers that use the official split.
- NSL-KDD is based on older (1999) simulated traffic and has no IP addresses or ports.
- R2L and U2R have few examples, so their scores are less reliable.
- The dashboard is a set of charts inside the notebook, not a live application.

## 12. Future scope
- Use a newer dataset such as CIC-IDS2017.
- Test on attack types that are completely hidden during training.
- Build a live dashboard (for example with Streamlit) connected to real network logs.

## 13. References
1. Tavallaee, M., Bagheri, E., Lu, W., Ghorbani, A. (2009). A Detailed Analysis of the KDD CUP 99 Data Set. IEEE Symposium on Computational Intelligence for Security and Defense Applications.
2. NSL-KDD dataset, Canadian Institute for Cybersecurity: https://www.unb.ca/cic/datasets/nsl.html
3. scikit-learn documentation: https://scikit-learn.org/
