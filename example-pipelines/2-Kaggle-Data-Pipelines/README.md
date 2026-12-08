# Kaggle Data Pipeline

This example uses the INSAFEDARE Web Application to ingest a lung-cancer dataset, generate synthetic tabular data, and evaluate the generated dataset. The example contains:

- `dataset.json` — the source data;
- `Kaggle Data Pipeline.zip` — the pipeline project to import into the application.

## Dataset and Source

The supplied `dataset.json` corresponds to the [Lung Cancer Dataset on Kaggle](https://www.kaggle.com/datasets/akashnath29/lung-cancer-dataset). It contains demographic, behavioural, and symptom-related fields, with `LUNG_CANCER` as the classification target. The README describes the **supplied JSON file**; values and row counts may differ from other files or versions on the Kaggle page.

| Property | Value |
|---|---|
| Input file | `dataset.json` |
| Source | [Kaggle: Lung Cancer Dataset](https://www.kaggle.com/datasets/akashnath29/lung-cancer-dataset) |
| Format | JSON array of records |
| Records | 3,000 |
| Columns | 16 (15 predictors and one target) |
| Age range in supplied file | 30–80 years |
| Prediction target | `LUNG_CANCER` (`YES`: 1,518; `NO`: 1,482) |
| Missing values in supplied file | None |

The columns are:

| Group | Columns |
|---|---|
| Demographics | `GENDER`, `AGE` |
| Behavioural and health indicators | `SMOKING`, `YELLOW_FINGERS`, `ANXIETY`, `PEER_PRESSURE`, `CHRONIC_DISEASE`, `FATIGUE`, `ALLERGY`, `WHEEZING`, `ALCOHOL_CONSUMING`, `COUGHING`, `SHORTNESS_OF_BREATH`, `SWALLOWING_DIFFICULTY`, `CHEST_PAIN` |
| Classification target | `LUNG_CANCER` |

The supplied file has two duplicate complete records. The pipeline export does not include a duplicate-removal component.

## Pipeline Overview

**File Extraction → Label Encoder → Train/test split → Gaussian Copula Synthesizer → Statistical, Utility, and Privacy Evaluations**

After encoding, a train/test split keeps 30 % of the records out of synthesis. The synthesizer learns from the other 70 %, and the evaluations compare its output with those training records. The utility and privacy evaluations also use the held-out records, as the real test set and as the control set.

| Step | Component | Configuration and role |
|---|---|---|
| 1 | **File Extraction** (`realData`) | Reads `dataset.json` and converts it to the pipeline's Parquet format. No column filter is specified, so all columns are ingested. |
| 2 | **Label Encoder** (`encodedData`) | Encodes `GENDER` and `LUNG_CANCER` as numeric labels. |
| 3 | **Train/test split** (`train_test_split`) | Keeps 30 % of the records as held-out real data (`train_size = 0.7`, `seed = 42`, stratified on `LUNG_CANCER`). |
| 4 | **Gaussian Copula Synthesizer** (`syntheticData`) | Generates a synthetic dataset of the same size from the training records. It has no settings. |
| 5 | **Statistical Evaluation** (`statisticalEvaluation`) | Compares the distributions and correlations of the training records and the synthetic dataset. |
| 6 | **Utility Evaluation** (`utilityEvaluation`) | Predicts `LUNG_CANCER` from the 15 other columns with a `RandomForestClassifier`, trained once on the real training records (TRTR) and once on the synthetic dataset (TSTR), both tested on the held-out records. Metrics: `accuracy`, `f1`, `roc_auc`. |
| 7 | **Privacy Evaluation** (`privacyEvaluation`) | Runs singling-out, linkability and attribute inference attacks (Anonymeter) against the synthetic dataset, with the held-out records as the control set. |

### Privacy Evaluation Settings

| Parameter | Value |
|---|---|
| Quasi-identifiers | `GENDER`, `AGE`, `SMOKING`, `CHRONIC_DISEASE` |
| Sensitive attribute | `LUNG_CANCER` |
| Linkability auxiliary columns | `GENDER`, `AGE` and `SMOKING`, `CHRONIC_DISEASE` |

Most columns of this dataset take only two values, so few records can be singled out by their quasi-identifiers and the singling-out attack may report that it could build no queries. A risk of zero in that case is inconclusive, not evidence of no risk.

This dataset and example pipeline are intended for demonstration and pipeline testing. Their outputs should not be treated as a validated clinical prediction tool.
