# DiMagn

---

[![OSA-improved](https://img.shields.io/badge/improved%20by-OSA-yellow)](https://github.com/aimclub/OSA)

---

## Overview

Magnetic nanoparticles are a prospective class of materials for use in biomedicine as agents for magnetic resonance imaging (MRI) and hyperthermia treatment. Machine learning accelerates magnetic nanoparticle design for biomedical applications by predicting their efficacy in MRI and hyperthermia treatment.

Researchers compiled a comprehensive database of over 980 magnetic nanoparticles from scientific literature and developed tree-based ensemble models achieving high predictive accuracy for specific absorption rate (SAR) and relaxivity measurements (r₁/r₂). The methodology integrates rigorous data preprocessing, hyperparameter optimization, and interpretability analysis to ensure predictions align with established experimental dependencies.

[DiMag](http://dimag.acidlab.space), an open-access web platform, democratizes access to trained models and the expandable database, enabling rapid computational screening of magnetic nanomaterials. This work significantly accelerates materials discovery while establishing a foundation for data-driven nanomaterial optimization in biomedical applications.

---

## Table of Contents

- [Overview](#overview)
- [Content](#content)
- [Algorithms](#algorithms)
- [Installation](#installation)
- [Citation](#citation)

---

## Content

DiMagn is a machine learning framework designed to predict magnetic nanoparticle efficacy for biomedical applications. The project integrates four core components:

- **Database**: CSV files of manually collected and processed databases for training and testing of ML models, containing over 980 magnetic nanoparticles with extracted properties from scientific articles.
- **Model Selection**: Python files for ML models involved in model selection, comparing multiple ensemble-based regression approaches.
- **Models**: Python files with ML models of the best performance (LightGBM, XGBoost, ExtraTreesRegressor, RandomForestRegressor) optimized to predict specific absorption rate for hyperthermia and relaxivity metrics for MRI.
- **Validation**: Python files for the best ML models and CSV data files used in the validation process.

These components collectively enable researchers to rapidly screen novel nanomaterials in silico, achieving R² scores of 0.86, 0.78, and 0.75 across prediction targets (SAR, r₁, and r₂ respectively). The integrated workflow transforms materials discovery from resource-intensive experimentation to data-driven optimization, supported by the open-access DiMag platform for global accessibility.

---

## Algorithms

DiMagn employs ensemble tree-based regression models—including Gradient Boosting (LGBMRegressor), Extremely Randomized Trees (ExtraTreesRegressor), Random Forests, and XGBoost—to predict magnetic nanoparticle efficacy parameters (SAR, r₁/r₂ relaxivities).

Data preprocessing involves:
- Stratified train-test splitting with K-bins discretization to ensure balanced distribution
- MinMax normalization of features
- Log-transformation of target variables

Model selection compares multiple algorithms via 10-fold cross-validation using R² and RMSE metrics. Hyperparameter optimization via Optuna framework maximizes predictive performance. SHAP-value analysis provides interpretability by identifying feature importance and validating alignment with established experimental dependencies. This integrated workflow enables accurate in silico screening of nanomaterial properties while maintaining model transparency and generalization capability.

---

## Installation

Install DiMagn using one of the following methods:

**Build from source:**

1. Clone the DiMagn repository:
```bash
git clone https://github.com/andreygetmanov/DiMagn
```

2. Navigate to the project directory:
```bash
cd DiMagn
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
andreygetmanov (2026). DiMagn repository [Computer software]. https://github.com/andreygetmanov/DiMagn
```

### BibTeX format:

```bibtex
@misc{DiMagn,
    author = {andreygetmanov},
    title = {DiMagn repository},
    year = {2026},
    publisher = {github.com},
    journal = {github.com repository},
    howpublished = {\url{https://github.com/andreygetmanov/DiMagn.git}},
    url = {https://github.com/andreygetmanov/DiMagn.git}
}
```