# Research Methods

## 1. Study Design

This project investigates multi-label classification of chest radiographs using deep learning and explores Grad-CAM for visualizing model activation patterns.

The study uses the NIH ChestX-ray14 dataset and a DenseNet121-based classifier with 14 output labels.

## 2. Dataset

The dataset contains 112,120 frontal chest radiographs from 30,805 unique patients.

Fourteen disease-related finding categories are considered. The dataset also includes images designated as No Finding.

## 3. Data Partitioning

The dataset was partitioned at the patient level to prevent images from the same patient appearing in different subsets.

| Subset | Images | Patients |
|---|---:|---:|
| Training | 78,566 | 21,563 |
| Validation | 17,063 | 4,621 |
| Testing | 16,491 | 4,621 |

The patient-overlap audit found zero overlapping patients between the training, validation, and testing subsets.

## 4. Image Dimensions

Model input images were represented at 224 x 224 pixels.

The exact original training-time preprocessing and augmentation pipeline could not be independently recovered. This is a reproducibility limitation.

## 5. Model Architecture

DenseNet121 was used as the convolutional neural network architecture for multi-label chest radiograph classification.

The final classification layer was configured to produce 14 output values, corresponding to the 14 disease-related finding categories.

Each output represents a separate label prediction. The task is therefore formulated as multi-label classification rather than mutually exclusive multi-class classification.

The weighted experiment checkpoint contains the DenseNet121 model state and optimizer state. The saved model architecture was successfully restored with 14 output labels.

The checkpoint records an epoch number of 5 and a training loss of approximately 0.8342.

The exact weighted-loss formula, class-weight values, and weighted training batch size were not recovered. These details are therefore not assumed in this documentation.

## 6. Experimental Training Details

### 6.1 Unweighted Experiment

The unweighted experiment used Binary Cross-Entropy with Logits Loss (BCEWithLogitsLoss) and the Adam optimizer.

- Learning rate: 0.0001
- Batch size: 16
- Training epochs: 5
- Weight decay: 0
- Weighted loss: No

### 6.2 Weighted Experiment

A separate weighted experiment was conducted using a DenseNet121 model. Its saved checkpoint corresponds to epoch 5.

The optimizer state records a learning rate of 0.0001, beta values of 0.9 and 0.999, epsilon of 1e-8, and weight decay of zero.

The optimizer state is consistent with Adam, although the optimizer class name was not explicitly stored in the checkpoint.

The exact loss function, class-weighting formula, batch size, random seed, and complete training configuration were not independently recovered.

### 6.3 Experimental Comparison

The weighted and unweighted experiments were conducted as separate runs. Their recorded performance is compared descriptively.

Differences between these runs cannot be attributed solely to class weighting because all experimental conditions were not independently verified as identical.

## 7. Evaluation Metrics

Model performance was assessed using threshold-independent and threshold-dependent evaluation metrics.

### 7.1 ROC-AUC

The area under the receiver operating characteristic curve (ROC-AUC) measures the model's ability to rank positive cases above negative cases across classification thresholds.

### 7.2 Average Precision

Average Precision (AP) summarizes the precision-recall relationship across different thresholds. It is particularly relevant when disease-label prevalence is imbalanced.

### 7.3 Precision, Recall, and F1-score

Precision measures the proportion of predicted positive cases that are true positives.

Recall measures the proportion of actual positive cases correctly identified by the model.

F1-score is the harmonic mean of precision and recall.

Macro averages were calculated across the 14 finding categories, giving each category equal weight in the aggregate metric.

## 8. Classification Threshold Selection

Class-specific classification thresholds were selected using validation-set predictions by maximizing the F1-score for each disease category.

The selected validation thresholds were subsequently applied to the held-out test predictions to calculate threshold-dependent test metrics.

The test set was not used to optimize classification thresholds.

This procedure keeps threshold selection separate from final test evaluation.

## 9. Model Explainability Using Grad-CAM

Gradient-weighted Class Activation Mapping (Grad-CAM) was used to generate visual explanations of selected model predictions.

Grad-CAM uses gradients associated with a target class score to produce a coarse spatial activation map from convolutional feature representations.

The resulting activation maps were overlaid on selected chest radiographs to inspect image regions contributing to the model's target-class score.

Selected examples included disease-category samples and pneumonia false-negative cases.

### 9.1 Interpretation and Limitations

Grad-CAM maps represent relative model activation patterns. They do not establish that the model has identified a true pathological lesion.

The generated maps should not be interpreted as validated lesion localization, segmentation, or clinical evidence.

Visual explanations are exploratory and require further evaluation against expert annotations or validated localization methods.

## 10. Ethical and Clinical Considerations

This project is an independent research exercise using a publicly available research dataset.

The model has not undergone clinical validation and is not intended for patient diagnosis, treatment decisions, or replacement of professional radiological interpretation.

Raw radiographs and patient-identifying metadata are excluded from the public repository draft.

Additional clarification: Grad-CAM provides exploratory model activation visualizations and is not validated lesion localization or a substitute for expert-annotated localization assessment.
