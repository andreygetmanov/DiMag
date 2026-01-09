# DiMag1

---

[![OSA-improved](https://img.shields.io/badge/improved%20by-OSA-yellow)](https://github.com/aimclub/OSA)

---

## Overview

Magnetic nanoparticles are a prospective class of materials for use in biomedicine as agents for magnetic resonance imaging (MRI) and hyperthermia treatment. Machine learning accelerates the design of magnetic nanoparticles for biomedical applications by predicting their efficacy in MRI imaging and hyperthermia treatment.

This project compiles a comprehensive database of over 980 magnetic nanoparticles from scientific literature and develops tree-based ensemble models achieving high predictive accuracy for specific absorption rate (SAR) and relaxivity measurements (r₁/r₂). The methodology integrates rigorous data preprocessing, hyperparameter optimization, and interpretability analysis to ensure predictions align with established experimental dependencies. By capturing complex system characteristics including surface coatings and experimental conditions, this approach overcomes limitations of traditional theoretical models.

**DiMag**, an open-access web service available at [http://dimag.acidlab.space](http://dimag.acidlab.space), now enables rapid computational screening and optimization of magnetic nanomaterials, significantly reducing experimental burden and accelerating clinical translation of biomedical nanotechnology.

---

## Table of Contents

- [Overview](#overview)
- [Content](#content)
- [Algorithms](#algorithms)
- [Installation](#installation)
- [Citation](#citation)

---

## Content

DiMag1 is a machine learning framework designed to predict magnetic nanoparticle efficacy for biomedical applications. The project integrates four core components:

1. **Database**: A curated collection of over 980 magnetic nanoparticles manually extracted from scientific literature, providing comprehensive training data. CSV files of manually collected and processed databases are available for training and testing of ML models.

2. **Ensemble-based Regression Models**: LightGBM, XGBoost, ExtraTreesRegressor, and RandomForestRegressor optimized to predict specific absorption rate for hyperthermia and relaxivity metrics (r₁, r₂) for MRI imaging.

3. **Data Preprocessing and Validation Workflows**: Systematic workflows employing stratified splitting, normalization, and cross-validation to ensure robust model performance.

4. **Interpretability Analysis**: SHAP values-based analysis to ensure predictions align with established experimental dependencies.

### Repository Structure

- `database`: CSV files of manually collected and processed databases for training and testing of ML models.
- `model_selection`: Python files for ML models involved in model selection.
- `models`: Python files with ML models of the best performance.
- `validation`: Python files for the best ML models and CSV data files used in the validation process.

These components collectively enable rapid in silico screening and optimization of novel magnetic nanomaterials, supporting the DiMag web platform for accelerating biomedical nanotechnology development.

---

## Algorithms

DiMag1 employs tree-based ensemble machine learning algorithms for predicting magnetic nanoparticle efficacy in biomedical applications. The core computational approach combines four ensemble regressors—Extra Trees, Random Forest, Light Gradient Boosting Machine (LGBM), and XGBoost—to predict:

- **Specific Absorption Rate (SAR)** for hyperthermia applications
- **Relaxivity metrics (r₁, r₂)** for MRI imaging

### Methodology

**Data Preprocessing**: Stratified train-test splitting using discretized target bins, MinMax normalization of features, and logarithmic transformation of target variables.

**Model Selection**: 10-fold cross-validation with R² and root mean squared error metrics. After hyperparameter optimization, models reach performance of R² = 0.86 (SAR), R² = 0.78 (r₁), and R² = 0.75 (r₂). Testing on unseen samples shows no performance drops.

**Hyperparameter Optimization**: Optuna framework tunes learning rates, tree depths, regularization parameters, and sample thresholds.

**Interpretability**: SHAP-value analysis provides interpretability by identifying feature contributions to predictions.

This ensemble strategy captures complex nonlinear relationships between nanoparticle composition, experimental conditions, and magnetic efficacy, enabling rapid in silico screening for biomedical nanomaterial design.

---

## Installation

Install DiMag1 using one of the following methods:

**Build from source:**

1. Clone the DiMag1 repository:
```bash
git clone https://github.com/andreygetmanov/DiMag1
```

2. Navigate to the project directory:
```bash
cd DiMag1
```

3. Install the project dependencies:
```bash
pip install -r requirements.txt
```

---

## Citation

If you use this software, please cite it as below.

### APA format:

```
andreygetmanov (2026). DiMag1 repository [Computer software]. https://github.com/andreygetmanov/DiMag1
```

### BibTeX format:

```bibtex
@misc{DiMag1,
    author = {andreygetmanov},
    title = {DiMag1 repository},
    year = {2026},
    publisher = {github.com},
    journal = {github.com repository},
    howpublished = {\url{https://github.com/andreygetmanov/DiMag1.git}},
    url = {https://github.com/andreygetmanov/DiMag1.git}
}
```