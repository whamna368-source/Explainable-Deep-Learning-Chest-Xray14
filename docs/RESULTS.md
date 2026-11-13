# Results

## 1. Dataset Label Distribution

The training split of the NIH ChestX-ray14 dataset contains 78,566 images. The recorded positive-image counts for its 14 disease labels demonstrate substantial variation in training-set label frequency.

| Disease | Positive images |
|---|---:|
| Infiltration | 13849 |
| Effusion | 9433 |
| Atelectasis | 8175 |
| Nodule | 4425 |
| Mass | 4239 |
| Pneumothorax | 3768 |
| Consolidation | 3228 |
| Pleural_Thickening | 2379 |
| Cardiomegaly | 1888 |
| Emphysema | 1666 |
| Edema | 1630 |
| Fibrosis | 1156 |
| Pneumonia | 936 |
| Hernia | 158 |

These counts represent positive-label frequencies in the training split (78,566 images), not in the complete dataset or the held-out test split. The distribution is illustrated in Figure 1.

## 2. Overall Test Performance

The weighted DenseNet121 experiment achieved a macro ROC-AUC of **0.8209** and macro Average Precision (AP) of **0.2335**.

The unweighted experiment achieved a macro ROC-AUC of **0.7755** and macro AP of **0.1615**.

| Metric | Weighted experiment | Unweighted experiment |
|---|---:|---:|
| Macro ROC-AUC | 0.8209 | 0.7755 |
| Macro Average Precision | 0.2335 | 0.1615 |
| Macro Precision | 0.2630 | Not reported here |
| Macro Recall | 0.3864 | Not reported here |
| Macro F1-score | 0.3086 | Not reported here |

The threshold-dependent weighted metrics were calculated using classification thresholds selected on the validation set and then applied to the test set.

## 3. Per-Class Discrimination Performance

The following table compares ROC-AUC and Average Precision for each of the 14 disease labels. The per-disease ROC-AUC comparison is visualized in Figure 2, while the corresponding Average Precision comparison is shown in Figure 3.

| Disease | Weighted ROC-AUC | Weighted AP | Unweighted ROC-AUC | Unweighted AP | Test positives |
|---|---:|---:|---:|---:|---:|
| Atelectasis | 0.7913 | 0.3097 | 0.7547 | 0.2637 | 1673 |
| Cardiomegaly | 0.9170 | 0.3182 | 0.8797 | 0.2650 | 439 |
| Effusion | 0.8741 | 0.4909 | 0.8448 | 0.4355 | 1889 |
| Infiltration | 0.6927 | 0.3327 | 0.6820 | 0.3146 | 2931 |
| Mass | 0.8076 | 0.2681 | 0.7311 | 0.1411 | 722 |
| Nodule | 0.7417 | 0.1981 | 0.6496 | 0.1123 | 945 |
| Pneumonia | 0.7193 | 0.0348 | 0.7057 | 0.0279 | 209 |
| Pneumothorax | 0.8722 | 0.2798 | 0.7987 | 0.1762 | 725 |
| Consolidation | 0.7930 | 0.1426 | 0.7774 | 0.1295 | 730 |
| Edema | 0.8915 | 0.1596 | 0.8776 | 0.1353 | 374 |
| Emphysema | 0.9199 | 0.3789 | 0.7984 | 0.1088 | 454 |
| Fibrosis | 0.7946 | 0.0781 | 0.7440 | 0.0479 | 271 |
| Pleural_Thickening | 0.7926 | 0.1359 | 0.7310 | 0.0850 | 484 |
| Hernia | 0.8851 | 0.1421 | 0.8827 | 0.0188 | 27 |

The weighted experiment produced higher ROC-AUC and AP values for all 14 classes in this comparison. The largest ROC-AUC difference was observed for Emphysema (+0.1215).

These results describe a comparison between separate experimental runs. They do not establish that class weighting alone caused the observed differences.

## 4. Threshold-Based Classification Performance

Class-specific thresholds were selected using validation-set predictions by maximizing F1-score. The selected thresholds were subsequently applied to the test set.

| Disease | Threshold | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|
| Atelectasis | 0.6508 | 0.2799 | 0.5386 | 0.3684 |
| Cardiomegaly | 0.9219 | 0.3428 | 0.4396 | 0.3852 |
| Effusion | 0.6855 | 0.4724 | 0.5611 | 0.5129 |
| Infiltration | 0.5423 | 0.3123 | 0.5193 | 0.3901 |
| Mass | 0.7728 | 0.2748 | 0.3920 | 0.3231 |
| Nodule | 0.7343 | 0.2763 | 0.2582 | 0.2670 |
| Pneumonia | 0.8109 | 0.0627 | 0.0957 | 0.0758 |
| Pneumothorax | 0.7642 | 0.3299 | 0.4910 | 0.3947 |
| Consolidation | 0.6626 | 0.1611 | 0.4658 | 0.2394 |
| Edema | 0.8882 | 0.2013 | 0.3262 | 0.2490 |
| Emphysema | 0.8900 | 0.4161 | 0.5352 | 0.4682 |
| Fibrosis | 0.8758 | 0.1208 | 0.2140 | 0.1545 |
| Pleural_Thickening | 0.8167 | 0.1747 | 0.2397 | 0.2021 |
| Hernia | 0.9678 | 0.2571 | 0.3333 | 0.2903 |

No threshold was optimized using test-set labels.

## 5. Pneumonia Error Analysis

Pneumonia remained a challenging label for the weighted model.

- Test positive cases: 209
- ROC-AUC: 0.7193
- Average Precision: 0.0348
- Validation-selected threshold: 0.810915
- Test precision: 0.0627
- Test recall: 0.0957
- Test F1-score: 0.0758
- True positives: 20
- False negatives: 189
- False positives: 299
- True negatives: 15,983

The low recall indicates that most pneumonia-positive test cases were not detected at the selected threshold. This finding highlights the need for further investigation and improved sensitivity assessment.

## 6. Interpretation

The weighted experiment showed higher macro ROC-AUC and macro Average Precision than the unweighted experiment. It also showed higher per-class values for both metrics across all 14 labels.

However, the comparison should be interpreted cautiously because the experiments were separate runs and some weighted-training configuration details were not recovered. Further controlled experiments with multiple random seeds are required to determine the reproducibility and statistical reliability of these differences.

Average Precision is influenced by class prevalence. Therefore, its values should be interpreted in the context of the frequency of each disease label.

## 7. Limitations

- Evaluation was performed on the held-out NIH ChestX-ray14 test split; external validation was not conducted.
- The reported comparison is based on separate experimental runs.
- Multiple random-seed experiments and confidence intervals were not available.
- Some weighted-training details, including the exact loss configuration, class-weighting method, batch size, and training transforms, were not recovered.
- Pneumonia performance remained weak, particularly in terms of recall and AP.
- Grad-CAM visualizations are exploratory model-activation explanations, not validated lesion localization.
- The model has not undergone clinical validation and is not intended for independent clinical diagnosis.

## 8. Summary

The weighted DenseNet121 experiment demonstrated stronger recorded test-set discrimination metrics than the unweighted experiment. Nevertheless, class-specific weaknesses, incomplete reproducibility details, and the absence of external and clinical validation limit the conclusions that can be drawn.

All findings should be considered research results rather than evidence of clinical diagnostic performance.
