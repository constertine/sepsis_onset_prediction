# Early Identification of Sepsis Onset in ICU Patients Using Vital Signs

An hourly machine learning early-warning pipeline that predicts **Sepsis-3 onset within the next 6 hours** using continuous ICU vital signs, demographics, and intermittent laboratory measurements.



---

## Overview

Early recognition of sepsis in the ICU is challenging because abnormal vital signs are common even in non-septic patients, while laboratory tests arrive intermittently[cite: 3]. This project builds a strictly **causal (leakage-free)** hourly prediction model evaluated on both discrimination metrics (AUROC, AUPRC) and the official **PhysioNet/Computing in Cardiology Challenge 2019 Utility Score**[cite: 2, 4, 8].

### Key Highlights
* **Dataset:** PhysioNet/CinC Challenge 2019 (`40,336` ICU patients; `1,552,210` patient-hours across two hospital systems; `7.3%` sepsis prevalence)[cite: 2, 6].
* **Leakage-Free Feature Engineering:** `205` time-aware features (`140` vital-sign & timing features, `5` demographic features, `60` laboratory features) computed strictly from current and past ICU hours (`≤ t`), verified via automated future-scrambling tests.
* **Patient-Level Split:** Stratified `70% / 15% / 15%` split (`28,235` train / `6,050` val / `6,051` test patients) preventing cross-patient data leakage[cite: 7].
* **Model Progression:** Compares clinical **SIRS count** and **Logistic Regression** baselines against **LightGBM** across three incremental feature sets[cite: 2, 7, 10].

---

## Results Summary (Unseen Test Set: 6,051 Patients)

| Model | Features | Val AUROC | Test AUROC (95% CI) | Test AUPRC | Test Utility Score |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Baseline: SIRS Count** | 3 | 0.608 | 0.612 | 0.017 | 0.087 |
| **Baseline: Logistic Regression** (Vitals + ICULOS) | 140 | 0.736 | 0.731 | 0.044 | 0.313 |
| **LightGBM** (Vitals + ICULOS) | 140 | 0.789 | 0.791 (0.771–0.809) | 0.062 | 0.381 |
| **LightGBM** (+ Demographics) | 145 | 0.804 | 0.814 | 0.067 | 0.408 |
| **LightGBM** (+ Demographics + Labs) | 205 | 0.830 | **0.838** (0.823–0.855) | **0.079** | **0.459** |

* **Early-Warning Performance (Full Model @ Utility-Optimal Threshold):** Alerts before clinical onset for **88.4%** of septic test patients, with **40.8%** of non-septic patients receiving at least one alert[cite: 11].

---

## Repository Structure

```text
├── sepsis_onset_prediction_optimized_.ipynb   # Full executed Colab notebook with outputs & plots
└── README.md                                # Project documentation
