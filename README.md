# SOFA-2-Benchmark: A Dual-Modality Benchmark Dataset for Sepsis-3 Trajectory Prediction

[![DOI](https://img.shields.io/badge/DOI-10.1038/s41597--026--XXXX--X-blue)](https://doi.org/10.1038/s41597-026-XXXX-X)
[![License: CC BY-NC-ND 4.0](https://img.shields.io/badge/License-CC_BY--NC--ND_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-nd/4.0/)

## Project Overview
SOFA-2 is a comprehensive dual-modality benchmark dataset designed to address the "easy negatives illusion" and negative transfer in clinical machine learning. By synchronizing high-resolution tabular physiological matrices with text-serialized "pseudo-notes," SOFA-2 enables researchers to evaluate both traditional tabular classifiers (e.g., XGBoost) and advanced medical Large Language Models (LLMs) on Sepsis-3 trajectory prediction tasks across heterogeneous ICU databases (MIMIC-IV and eICU-CRD).

## Key Features
* **Dual-Modality Architecture:** Each clinical record is represented as both a structured organ-dysfunction matrix and a chronological sequence of narrative clinical text.
* **Clinical Harmonization:** Standardized mapping for six primary organ systems (SOFA) across disparate database schemas, minimizing institutional charting noise.
* **Deterministic Hash Splitting:** Implements an MD5-based patient-level splitting mechanism to guarantee zero data leakage across training and testing boundaries.
* **Few-Shot Benchmarking:** Includes verified datasets to test the resilience of foundation models against catastrophic "negative transfer" when adapting to sparse target-domain clinical records.

## Data Structure
The dataset is aligned across four critical components using unique identifiers (`stay_id`):
1. **Tabular Modality:** Day-1 maximum SOFA sub-scores and extremity vital signs.
2. **Textual Modality:** Chronologically serialized narrative "pseudo-notes" (text-serialized clinical states).
3. **Harmonization Dictionary:** Mapping logic for cross-database concept alignment.
4. **Extended Distribution Tables:** Detailed organ-specific sub-score distributions for robustness analysis.

## Benchmark Performance
SOFA-2 provides a rigorous testing ground for models challenged by severe domain shift:

| Evaluation Domain | Model Architecture | AUROC | AUPRC |
| :--- | :--- | :--- | :--- |
| **MIMIC-IV (Internal)** | Tabular XGBoost | 0.7369 | 0.6967 |
| **MIMIC-IV (Internal)** | MedBERT (5% Few-shot) | 0.7343 | 0.7042 |
| **eICU-CRD (External)** | MedBERT (Zero-shot) | 0.7799 | 0.0139 |
| **eICU-CRD (External)** | MedBERT (5% Few-shot) | 0.5773 | 0.0091 |

## Getting Started
1. **Prerequisites:** Ensure you have access to the [MIMIC-IV](https://doi.org/10.13026/6mm1-ek67) and [eICU-CRD](https://doi.org/10.13026/c282-qw05) databases via PhysioNet.
2. **Data Processing:** Run the provided PostgreSQL scripts (`sql/`) to generate the unified population matrices from the raw databases.
3. **Benchmark Execution:** Execute the Python scripts in the `benchmark/` folder to replicate the tabular XGBoost baseline and MedBERT fine-tuning pipeline.

## Ethics and License
This project is licensed under the Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International License (CC BY-NC-ND 4.0). All data records are fully de-identified. Access requests are subject to PhysioNet’s credentialing and data use agreements.
