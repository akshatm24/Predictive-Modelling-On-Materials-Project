# Predictive-Modelling-On-Materials

**Project Timeline:** February 2026 – April 2026

**Type:** Research Project

**Authors:** Akshat Mittal, Harshit Dashore

**Supervisor:** Prof. Somnath Bhowmick

**Institution:** Indian Institute of Technology (IIT) Kanpur

## Overview

This project predicts the thermal conductivity of materials at 300K ($TC\_300$) using material descriptors. It implements a leakage-safe, interpretable machine learning pipeline using reproducible space-group-number (SGN) grouped Cross-Validation (CV). The workflow enforces a strict architectural separation between internal structural descriptors (Track-A) and composition-only descriptors (Track-B).

An advanced extension framework integrates descriptor machine learning with analytical physics and crystal-graph learning models to comprehensively evaluate predictive boundaries in materials science.

## High-Performance Regression Models (Track-A)

The internal descriptor track yields highly accurate predictions, with tree ensembles outperforming linear baselines on the complete dataset:

| Model | $R^2$ | MAE | RMSE | MAPE (%) |
| --- | --- | --- | --- | --- |
| **XGBoost + Optuna** | **0.8995** | **4.17** | **4.17** | **16.14** |
| **Extra Trees (Baseline)** | 0.8657 | 1.13 | 4.93 | 14.93 |
| **Random Forest** | 0.8617 | 1.19 | 5.01 | 15.60 |
| **Gradient Boosting** | 0.8607 | 1.22 | 5.02 | 16.57 |
| **RidgeCV** | 0.8149 | 1.69 | 5.78 | 25.41 |

* **XGBoost + Optuna Integration:** By implementing hyperparameter optimization with Optuna under an SGN-grouped CV protocol, the pipeline achieves an $R^2$ score of **0.8995**, significantly improving predictive accuracy over standard tree baselines.
* **SHAP Interpretability:** SHAP values confirm that the acoustic Debye temperature (`DT_A_AGL`) is the dominant feature driving model predictions, matching the ranking derived from permutation importance.

## Multi-Model Architecture Comparison

To evaluate the boundary limits of physics-based models, graph neural networks, and standard ML, models were mapped against distinct paradigms:

* **Slack Physics Formula Validation ($R^2$: -4.6019, RMSE: 32.26):** While the analytical Slack formula captures the primary directional trend of the Debye temperature, it struggles to account for material-specific phonon-phonon scattering and structural anomalies. Trend correlation with SHAP values remains at $r = 0.389$.
* **Physics-Informed Hybrid ($R^2$: 0.5597, RMSE: 9.05):** Incorporating the analytical Slack model output as a prior within a residual hybrid framework regularizes learning, yielding a balanced physics-ML combination.
* **CGCNN Crystal-Structure Model ($R^2$: 0.4405, RMSE: 7.64):** Trained on a matched subset of 4,689 crystal structures retrieved from the Materials Project via API, the Crystal Graph Convolutional Neural Network captures explicitly learned spatial geometries.
* **Track-B Composition-Only ML ($R^2$: 0.5854, RMSE: 8.71):** Utilizing 132 `matminer` composition descriptors, the pipeline identifies broad elemental row, group, and valence patterns, which were optimized using SelectKBest feature reduction down to a tuned set of $k=72$ features.

## Tech Stack

* **Programming Language:** Python 3
* **Materials Science Frameworks:** `pymatgen` (>=2024.5), `matminer` (0.9.3)
* **Machine Learning & Optimization:** `scikit-learn`, `xgboost`, `optuna`
* **Data Processing & Visualization:** `pandas`, `numpy`, `matplotlib`, `seaborn`

## Project Setup

1. Place the underlying data asset `thermal_data.xlsx` into the root directory or inside the path `data/raw/`.
2. Launch the primary Jupyter Notebook `structured_ppt_continued_full_end_to_end (2) (1).ipynb`. It handles dependency resolution, executes the programmatic data pruning filters, and performs hyperparameter sweeps.
3. Review the finalized presentation deck `Final_Thermal_Presentation_Structured (1).pdf` for core documentation, model behavior breakdowns, and cross-track comparative charts.
