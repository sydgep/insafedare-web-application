# Benchmark Data Pipelines

This example contains the artificial benchmark dataset, `raw_data.csv`, and two pipelines (`Benchmark Data Pipeline - Anonymization` and  `Benchmark Data Pipeline - Synthetic Data Generation`).

## Dataset and Source

`raw_data.csv` is a **purpose-built artificial healthcare benchmark**, created to test and demonstrate the components developed within the INSAFEDARE project. Its names, contact details, diagnoses, treatments, and outcomes are synthetic examples; the file does not originate from a hospital or patient-record system. The records resemble a simple admissions dataset so that transformations and evaluations can be inspected easily.

### Dataset Metadata

| Property | Value |
|---|---|
| Dataset | Artificial healthcare benchmark (`raw_data.csv`) |
| Source | The dataset is generated with ChatGPT; not derived from real patient records. |
| Format | CSV input |
| Records | 2,000 artificial patient records |
| Columns | 13 |
| Direct identifiers | `Patient_ID`, `Full_Name`, `Email`, `Phone` |
| Quasi-identifiers in the source dataset | `Age`, `Gender`, `ZIP_Code`, `Marital_Status`, `Occupation`, `Admission_Date` |
| Sensitive attributes | `Diagnosis`, `Treatment`, `Outcome` |

## Benchmark Data Pipeline - Anonymization

This pipeline transforms the original records and then evaluates the result against the ingested source data. Its stages are:

**File Extraction → De-identification → Train/test split → Anonymization (Age & Admission date) → Evaluations (Statistical, Utility & Privacy)**

| Step | Component | Configuration and purpose |
|---|---|---|
| 1 | **File Extraction** | Ingest `raw_data.csv` and write a Parquet dataset for subsequent components. |
| 2 | **De-identification** | Remove the direct-identifier columns `Patient_ID`, `Full_Name`, `Email`, and `Phone`. |
| 3 | **Train/test split** | Keep 30 % of the records as a held-out real test set for the utility evaluation (`train_size = 0.7`, `seed = 42`, stratified on `Outcome`). The steps below work on the other 70 %. |
| 4 | **Anonymization: Age** | Generalize the quasi-identifier `Age` into **10-year intervals** (`interval = 10`). |
| 5 | **Anonymization: Admission_Date** | Generalize the quasi-identifier `Admission_Date` to **year precision** (`strategy = date`, `precision = year`). |
| 6 | **Statistical Fidelity Evaluation** | Compare the original and anonymized training records to assess how well the transformation preserves their statistical properties. |
| 7 | **ML Utility Evaluation** | Assess whether the anonymized data retains predictive value for `Outcome`, using the settings below. |
| 8 | **K-Anonymity** | Evaluate the anonymized data using the four selected quasi-identifiers with `expected K = 5`. |
| 9 | **L-Diversity** | Evaluate the diversity of `Diagnosis` within groups defined by the same four quasi-identifiers, with `expected L = 2`. |
| 10 | **T-Closeness** | Compare each group's `Diagnosis` distribution with the overall distribution, using the same four quasi-identifiers and `expected T = 0.2`. |

### ML Utility Settings

| Parameter | Value |
|---|---|
| Features | `Age`, `Gender`, `Marital_Status`, `Diagnosis`, `Treatment` |
| Target | `Outcome` |
| Model | `RandomForestClassifier` (random forest) |
| Training proportion | `0.7`, from the train/test split |
| Metrics | `accuracy`, `f1`, `roc_auc` |

The utility component trains a classifier on the original training records as a baseline and compares it with a classifier trained on the anonymized records. Both are evaluated against the held-out original records. The selected features and target must be present in both input datasets.

### Privacy Evaluation Settings

All three privacy evaluations use these quasi-identifiers:

`Age`, `Gender`, `Marital_Status`, `Admission_Date`

| Evaluation | Additional setting | Expected threshold |
|---|---|---|
| K-Anonymity | — | `K = 5` |
| L-Diversity | Sensitive attribute: `Diagnosis` | `L = 2` |
| T-Closeness | Sensitive attribute: `Diagnosis` | `T = 0.2` |

The thresholds are **configured evaluation criteria**, not claims that the pipeline automatically satisfies them. Inspect the generated evaluation results after running the pipeline.

## Benchmark Data Pipeline - Synthetic Data Generation

This pipeline uses a variational autoencoder (VAE) to generate new artificial records from the de-identified benchmark data. It then compares the synthetic dataset with the original data for statistical fidelity, predictive utility, and privacy risk.

**File Extraction → De-identification → Train/test split → VAE synthesis → Statistical fidelity, ML utility & Privacy evaluation**

| Step | Component | Configuration and purpose |
|---|---|---|
| 1 | **File Extraction** | Ingest `raw_data.csv` and write a Parquet dataset for subsequent components. |
| 2 | **De-identification** | Remove `Patient_ID`, `Full_Name`, `Email`, and `Phone` before training the synthesizer. |
| 3 | **Train/test split** | Keep 30 % of the records as a held-out real test set (`train_size = 0.7`, `seed = 42`, stratified on `Outcome`). The synthesizer never sees these records. |
| 4 | **VAE Synthesizer** | Train on the other 70 % (`epochs = 300`, `batch_size = 64`) and generate a synthetic dataset. The output is available in CSV and Parquet formats. |
| 5 | **Statistical Fidelity Evaluation** | Compare the original training records and the synthetic dataset to assess how well their statistical properties agree. |
| 6 | **ML Utility Evaluation** | Compare predictive performance of a model trained on the original training records with one trained on the synthetic dataset, both tested on the held-out records. |
| 7 | **Privacy Evaluation** | Run singling-out, linkability and attribute inference attacks (Anonymeter) against the synthetic dataset, using the held-out records as the control set. |

### ML Utility Settings

| Parameter | Value |
|---|---|
| Features | `Age`, `Gender`, `Marital_Status`, `Diagnosis`, `Treatment` |
| Target | `Outcome` |
| Model | `SVC` (support vector classifier) |
| Training proportion | `0.7`, from the train/test split |
| Metrics | `accuracy`, `f1`, `roc_auc` |

The utility evaluation compares **Train on Real, Test on Real (TRTR)** with **Train on Synthetic, Test on Real (TSTR)**. Both modes use held-out original records for testing.

### Privacy Evaluation Settings

| Parameter | Value |
|---|---|
| Quasi-identifiers | `Age`, `Gender`, `Marital_Status`, `Admission_Date` |
| Sensitive attribute | `Diagnosis` |
| Linkability auxiliary columns | `Age`, `Gender` and `Marital_Status`, `Admission_Date` |

For each attack, the result gives the attack's success rate on the synthetic data, the success rate of a naive baseline guess, and the privacy risk estimated with the held-out control records. A risk of zero with an attack that did not beat the baseline is reported as inconclusive, not as evidence of no risk. Synthetic generation alone does not establish that the resulting records are sufficiently private for release.

Earlier versions of this example ran separate record linkage, attribute inference, distance to closest record, data quality and overfitting steps. Those components were replaced by the privacy evaluation above and are no longer part of the application.
