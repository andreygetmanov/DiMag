# DiMag2

---

[![OSA-improved](https://img.shields.io/badge/improved%20by-OSA-yellow)](https://github.com/aimclub/OSA)

---

## Overview

Magnetic nanoparticles are a prospective class of materials for use in biomedicine as agents for magnetic resonance imaging (MRI) and hyperthermia treatment. Machine learning accelerates the discovery of magnetic nanoparticles for biomedical applications by predicting their efficacy in MRI imaging and hyperthermia treatment.

Researchers compiled a comprehensive database of over 980 magnetic nanoparticles from scientific literature and developed tree-based ensemble models achieving high predictive accuracy for specific absorption rate (SAR) and relaxivity measurements (r₁/r₂). After hyperparameter optimization, models reach performance of R² = 0.86, R² = 0.78 and R² = 0.75, respectively. Testing the models on samples unseen during the training shows no performance drops.

The methodology integrates rigorous data preprocessing, hyperparameter optimization, and interpretability analysis to ensure predictions align with established experimental principles. By capturing complex system characteristics including surface coatings and experimental conditions, this approach overcomes limitations of traditional theoretical models. The DiMag platform democratizes access to these trained models and the expandable database, enabling rapid computational screening of nanomaterials and significantly accelerating materials discovery for biomedical nanotechnology.

---

## Table of Contents

- [Content](#content)
- [Algorithms](#algorithms)
- [Installation](#installation)
- [Citation](#citation)

---

## Content

DiMag2 is a machine learning framework for predicting magnetic nanoparticle efficacy in biomedical applications. The project integrates four core components:

1. **Database**: A curated collection of over 980 magnetic nanoparticles manually extracted from scientific literature, providing comprehensive compositional and experimental data (CSV files of manually collected and processed databases for training and testing of ML models).

2. **Ensemble-based Regression Models**: LightGBM, XGBoost, ExtraTreesRegressor, and RandomForestRegressor trained to predict specific absorption rate (SAR) for hyperthermia and relaxivity metrics (r₁, r₂) for MRI imaging.

3. **Model Selection & Preprocessing**: Systematic data preprocessing and model selection utilities implementing stratified splitting, normalization, and cross-validation (Python files for ML models involved in model selection).

4. **Validation & Interpretability**: Validation and visualization modules assessing model generalization through performance metrics and SHAP-value interpretability analysis (Python files for the best ML models and CSV data files used in the validation process).

Collectively, these components enable rapid in silico screening of nanomaterials, accelerating materials discovery while maintaining scientific rigor through rigorous evaluation and explainability frameworks.

**Repository Structure:**
- `database`: CSV files of manually collected and processed databases for training and testing of ML models.
- `model_selection`: Python files for ML models involved in model selection.
- `models`: Python files with ML models of the best performance.
- `validation`: Python files for the best ML models and CSV data files used in the validation process.

---

## Algorithms

DiMag2 employs ensemble tree-based machine learning methods for predicting magnetic nanoparticle efficacy. The core algorithms include:

- **Gradient Boosting** (LGBMRegressor)
- **Extremely Randomized Trees** (ExtraTreesRegressor)
- **Random Forests**
- **XGBoost**

Each model is trained to predict specific absorption rate (SAR) and relaxivity parameters (r₁, r₂).

**Data Preprocessing:**
- Stratified train-test splitting using discretized target bins
- MinMax normalization of features
- Logarithmic transformation of targets

**Model Validation:**
- 10-fold cross-validation with R² and RMSE metrics
- Hyperparameter optimization via Optuna framework tuning learning rates, tree depths, and regularization parameters
- SHAP-value analysis providing interpretability by identifying feature importance and validating alignment with experimental physics

These ensemble methods capture complex nonlinear relationships between nanoparticle composition, morphology, experimental conditions, and biomedical efficacy, enabling rapid in silico screening and materials discovery acceleration.

---

## Installation

Install DiMag2 using one of the following methods:

**Build from source:**

1. Clone the DiMag2 repository:
```bash
git clone https://github.com/andreygetmanov/DiMag2
```

2. Navigate to the project directory:
```bash
cd DiMag2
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
andreygetmanov (2026). DiMag2 repository [Computer software]. https://github.com/andreygetmanov/DiMag2
```

### BibTeX format:

```bibtex
@misc{DiMag2,
    author = {andreygetmanov},
    title = {DiMag2 repository},
    year = {2026},
    publisher = {github.com},
    journal = {github.com repository},
    howpublished = {\url{https://github.com/andreygetmanov/DiMag2.git}},
    url = {https://github.com/andreygetmanov/DiMag2.git}
}
```