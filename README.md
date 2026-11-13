# Explainable Deep Learning for Multi-Label Chest X-ray Classification

## Project Overview

This independent student research project investigates deep learning for multi-label classification of chest radiographs using the NIH ChestX-ray14 dataset.

A DenseNet121-based convolutional neural network was configured to predict 14 disease-related findings. Grad-CAM was additionally explored to visualize model activation patterns.

The project examines class imbalance, evaluates recorded weighted and unweighted experiments, and documents limitations affecting reproducibility and interpretation.

## Research Objectives

1. Develop a 14-label chest X-ray classification workflow.
2. Examine disease-label imbalance in the dataset.
3. Compare recorded weighted and unweighted experiment results.
4. Evaluate performance using ROC-AUC and Average Precision.
5. Explore Grad-CAM visualizations.
6. Document methodological limitations and future research requirements.

## Dataset

- **Dataset:** NIH ChestX-ray14
- **Images:** 112,120
- **Unique patients:** 30,805
- **Finding categories:** 14 disease-related labels
- **Model input dimensions:** 224 × 224 pixels
- **Partitioning:** Patient-level training, validation, and testing subsets

| Subset | Images | Patients |
|---|---:|---:|
| Training | 78,566 | 21,563 |
| Validation | 17,063 | 4,621 |
| Testing | 16,491 | 4,621 |

The patient-overlap audit found zero shared patients between the three subsets.

The dataset also includes images labelled as `No Finding`. The classification task focuses on the 14 disease-related labels.

## Model and Methodology

- **Architecture:** DenseNet121
- **Task:** Multi-label classification
- **Output labels:** 14
- **Unweighted loss:** BCEWithLogitsLoss
- **Unweighted optimizer:** Adam
- **Unweighted learning rate:** 0.0001
- **Unweighted batch size:** 16
- **Recorded training duration:** 5 epochs
- **Interpretability method:** Grad-CAM

The weighted and unweighted experiments were conducted as separate runs. Some weighted-training configuration details could not be independently recovered.

## Recorded Experimental Results

| Experiment | Test macro ROC-AUC | Test macro Average Precision |
|---|---:|---:|
| Weighted | 0.8209 | 0.2335 |
| Unweighted | 0.7755 | 0.1615 |

For the weighted experiment, validation-selected thresholds were applied to the held-out test subset.

| Threshold-dependent metric | Weighted experiment |
|---|---:|
| Macro Precision | 0.2630 |
| Macro Recall | 0.3864 |
| Macro F1-score | 0.3086 |

These values represent recorded experimental results. The difference between the two experiments does not establish that class weighting alone caused the observed performance difference.

## Explainability

Grad-CAM was explored to visualize activation patterns associated with model predictions.

These visualizations are exploratory. They have not been validated against expert annotations or lesion-localization ground truth and should not be interpreted as evidence of diagnostic reasoning or accurate lesion localization.

## Repository Structure
The repository is organized as follows:

Explainable-Deep-Learning-ChestXray14/
│
├── README.md
│
├── configs/
│   ├── unweighted_experiment_config.json
│   └── weighted_experiment_verified_metadata.json
│
├── docs/
│   ├── METHODS.md
│   ├── RESULTS.md
│   ├── DISCUSSION.md
│   └── CONCLUSION.md
│
├── figures/
│   ├── class_imbalance.png
│   ├── class_imbalance_updated.png
│   ├── weighted_vs_unweighted_AP.png
│   ├── weighted_vs_unweighted_ROC_AUC.png
│   └── publication_figure_index.csv
│
├── notebooks/
│   └── ChestXray14_Research_CLEAN_REVIEW.ipynb
│
└── results/
    ├── class_imbalance_counts.csv
    ├── epoch5_validation_auc.csv
    ├── final_test_metrics.csv
    ├── final_test_threshold_metrics.csv
    ├── retraining_history.csv
    ├── training_history.csv
    ├── unweighted_per_disease_test_results.csv
    ├── validation_optimal_thresholds.csv
    └── weighted_vs_unweighted_final_comparison.csv

The repository contains the cleaned review notebook, experiment configuration records, research documentation, selected figures, and aggregate experimental results.

The notebook has undergone structural validation, but its complete end-to-end reproducibility has not yet been established.

## Important Limitations

- The weighted and unweighted experiments were separate runs, not a fully controlled repeated-seed comparison.
- Some weighted-training settings, including the exact loss configuration, class-weight values, batch size, and training transforms, could not be independently recovered.
- A discrepancy remains between the expected and recorded optimizer-step counts in the weighted checkpoint.
- Exact original training-time preprocessing and augmentation settings were not independently verified.
- Multiple random seeds and uncertainty estimates are needed for stronger comparative conclusions.
- External validation on an independent dataset has not been performed.
- Grad-CAM visualizations have not been validated as lesion-localization outputs.
- The model has not undergone clinical validation.

## Reproducibility Status

The clean review notebook passed structural validation, including notebook-format validation, output cleanup, patient-split consistency checks, and a credential-pattern scan.

However, the notebook has not been executed end-to-end as a fresh reproduction. The complete training pipeline and all weighted-experiment settings have not been independently verified.

Accordingly, this repository documents recorded experiments and their limitations. It should not be considered a fully independently reproduced research pipeline.

## Data Access and Privacy

The original chest radiograph images are not included in this repository.

Researchers must obtain NIH ChestX-ray14 through its authorized distribution source and follow the applicable access and usage conditions.

Do not upload raw medical images, patient-identifying metadata, private credentials, model checkpoints, or unreviewed prediction-level data to this repository.

## Project Status

This is an independent student research project.

The initial experiment documentation, selected aggregate results, figures, configuration records, and clean notebook structural review have been prepared. Final source-code integration, dataset-term verification, and fresh end-to-end reproducibility testing remain outstanding.

## Dataset Attribution

This project uses the NIH ChestX-ray14 dataset.

- **Dataset provider:** National Institutes of Health (NIH) Clinical Center.
- **Dataset access:** [NIH ChestX-ray Dataset](https://nihcc.app.box.com/v/ChestXray-NIHCC).
- **Original research paper:**

  Wang, X. et al. (2017). *ChestX-ray8: Hospital-scale Chest X-ray Database and Benchmarks on Weakly-Supervised Classification and Localization of Common Thorax Diseases.* IEEE Conference on Computer Vision and Pattern Recognition (CVPR), pp. 3462–3471.

  DOI: [10.1109/CVPR.2017.369](https://doi.org/10.1109/CVPR.2017.369).

The NIH Clinical Center is acknowledged as the dataset provider. This repository contains selected documentation and derived research results, not the original chest radiograph images.

Dataset access and any redistribution must comply with the official dataset terms.
