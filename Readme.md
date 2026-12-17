# Histopathologic Cancer Detection

Comparative machine learning and deep learning experiments for binary classification of histopathology image patches.

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-Keras-FF6F00?logo=tensorflow&logoColor=white)
![Status](https://img.shields.io/badge/Evaluation-under%20review-orange)

## Overview

This academic computer vision project investigates whether classical classifiers, custom CNNs and pretrained feature extractors can distinguish cancer-positive from cancer-negative tissue image patches. The best recorded validation result comes from a dual-backbone Xception and NASNetMobile feature-fusion model.

**Research prototype:** results are historical validation measurements, not independent test results or evidence of clinical readiness.

## Methodology

- Load labeled 96 × 96 TIFF image patches and sample both classes.
- Explore raw-pixel features with standardization and PCA.
- Compare SVM, KNN and logistic regression against VGG19 feature-based classifiers.
- Experiment with basic, enhanced and regularized CNNs.
- Explore frozen VGG19 transfer learning and Xception + NASNetMobile feature fusion.
- Use checkpointing, learning curves, ROC analysis and class-wise evaluation.

### Fusion architecture

```mermaid
flowchart LR
    A["RGB patch · 96 × 96"] --> B["Xception"]
    A --> C["NASNetMobile"]
    B --> D["Global average pooling"]
    C --> E["Global average pooling"]
    D --> F["Concatenate"]
    E --> F
    F --> G["Dropout · 0.5"]
    G --> H["Dense · sigmoid"]
    H --> I["Binary prediction"]
```

[Original model architecture visualization](Visualizations/model_plot.png)

## Dataset

The notebook expects the Histopathologic Cancer Detection competition data in the form of TIFF files and a `train_labels.csv` file containing image IDs and binary labels.

Dataset reference: [Kaggle — Histopathologic Cancer Detection](https://www.kaggle.com/competitions/histopathologic-cancer-detection/data). Obtain the files separately under the applicable competition terms; the raw dataset and trained weights are not included in this repository.

Saved generator outputs report 6,325 training images and 1,592 validation images. The current sampling cell requests only 1,000 images per class, so these counts cannot be reproduced from that cell alone. Generated split folders can also retain files from previous runs. See the [evaluation audit](docs/evaluation-audit.md).

## Historical results

| Approach | Model | Recorded validation accuracy |
| --- | --- | ---: |
| Raw pixels + PCA | SVM | 69.00% |
| Raw pixels + PCA | KNN | 65.00% |
| Raw pixels + PCA | Logistic regression | 71.75% |
| VGG19 features | SVM | 82.91% |
| VGG19 features | Random forest | 81.16% |
| VGG19 features | Gradient boosting | 81.78% |
| VGG19 features | Dense neural network | 82.54% |
| Custom CNN | Basic CNN | 70.21% |
| Custom CNN | Enhanced CNN | 67.03% |
| Custom CNN | Regularized CNN | 81.17% |
| Transfer learning | Frozen VGG19 (final epoch) | 75.15% |
| Feature fusion | Xception + NASNetMobile | **88.95%** |

These are saved notebook outputs and are not a controlled benchmark: the classical raw-pixel models use a separate random split, and the exact membership of the historical image folders is unavailable.

### Class-wise performance of the fusion model

| Class | Precision | Recall | F1 | Support |
| --- | ---: | ---: | ---: | ---: |
| Non-cancerous | 0.85 | 0.94 | 0.89 | 798 |
| Cancerous | 0.93 | 0.83 | 0.88 | 794 |
| Weighted average | 0.89 | 0.89 | 0.89 | 1,592 |

The saved conclusion records 660 true positives, 751 true negatives, 47 false positives and 134 false negatives on the validation set. The 0.83 cancer-positive recall highlights the need to investigate missed positive patches. These observations require confirmation with reproducible, independent evaluation.

### Learning curves and ROC

| Loss | Accuracy |
| --- | --- |
| ![Training and validation loss](Visualizations/training.png) | ![Training and validation accuracy](Visualizations/validation.png) |

![Historical validation ROC curve](Visualizations/roc.png)

[Training logs](Documentation%20%26%20Logs/training_logs.csv) · [Historical project report](Documentation%20%26%20Logs/Project_Documentation.pdf)

## Repository layout

```text
.
├── Code/
│   └── histopathologic_cancer_detector.ipynb
├── Documentation & Logs/
│   ├── Project_Documentation.pdf
│   └── training_logs.csv
├── Visualizations/
│   ├── model_plot.png
│   ├── roc.png
│   ├── training.png
│   └── validation.png
├── docs/
│   └── evaluation-audit.md
├── requirements.txt
├── .gitignore
└── Readme.md
```

## Getting started

```bash
git clone https://github.com/salehbedda/histopathologic-cancer-detection.git
cd histopathologic-cancer-detection
python -m venv .venv
```

Activate the environment (Windows PowerShell: `.venv\Scripts\Activate.ps1`; macOS/Linux: `source .venv/bin/activate`), then install the proposed dependencies:

```bash
python -m pip install -r requirements.txt
```

Place the extracted `train/` directory and `train_labels.csv` inside `Code/`, as the notebook expects these relative to its working directory. For a new experiment, use clean generated split folders to avoid stale images.

```bash
cd Code
jupyter notebook histopathologic_cancer_detector.ipynb
```

Python 3.11 is a proposed starting point based on notebook metadata. The environment and notebook have not been execution-tested after this documentation update. Some cells reference missing imports, generated plots and model checkpoints; a clean end-to-end run requires code review.

## Limitations and next steps

- Establish fresh, reproducible, non-overlapping training, validation and independent test sets.
- Verify exact and near-duplicate images and group by patient or slide where metadata permits.
- Use a common split and consistent preprocessing for fair model comparisons.
- Confirm backbone-specific preprocessing, checkpoint loading and fresh-kernel execution.
- Report independently evaluated metrics and analyze false negatives.

See the [technical audit and acceptance checklist](docs/evaluation-audit.md) for more details.

## License and intended use

No license file has been verified. Dataset access and use remain subject to the original provider's terms. This project is educational and is not a clinical diagnostic tool.

## Author

Saleh Gamal Bedda · [GitHub](https://github.com/salehbedda) · [LinkedIn](https://www.linkedin.com/in/salehbedda/)
