# Discussion

## 1. Principal Findings

This study investigated a DenseNet121-based multi-label classification approach for 14 findings in the NIH ChestX-ray14 dataset. The recorded weighted experiment achieved a macro ROC-AUC of 0.8209 and macro Average Precision (AP) of 0.2335, compared with 0.7755 and 0.1615, respectively, in the unweighted experiment.

The weighted experiment also produced higher ROC-AUC and AP values for all 14 labels in the available comparison. These findings indicate stronger recorded discrimination and precision-recall performance in that experiment. However, they should be interpreted as an observed comparison rather than proof that class weighting alone caused the improvement.

## 2. Class Imbalance and Model Performance

The training split showed substantial variation in the frequency of disease labels. In its recorded label-frequency table, Infiltration had 13,849 positive images, whereas Hernia had 158. Such differences are important when interpreting multi-label classification results. The training-split distribution is illustrated in Figure 1.

Rare labels provide fewer positive examples for model learning and evaluation. Their estimated performance may also be less stable because the test set contains relatively few positive cases. For example, the Hernia test subset contained only 27 positive images.

Average Precision is prevalence-sensitive. Consequently, AP values should be interpreted alongside the positive frequency of each label and should not be treated as prevalence-independent measures.

## 3. Weighted and Unweighted Experiment Comparison

The weighted experiment had a macro ROC-AUC difference of +0.0454 and a macro AP difference of +0.0720 relative to the unweighted experiment. The largest recorded ROC-AUC improvement was for Emphysema (+0.1215). Per-disease ROC-AUC and Average Precision comparisons are presented in Figures 2 and 3, respectively.

The consistent direction of the observed differences across all 14 labels is encouraging. Nevertheless, the experiments were separate runs, and some details of the weighted training configuration were not recovered. Differences in training conditions or stochastic variation may therefore contribute to the observed results.

A controlled comparison using identical data partitions, documented training procedures, multiple random seeds, and appropriate uncertainty estimates would be needed to isolate the effect of class weighting.

## 4. Threshold-Dependent Performance

The weighted experiment achieved macro precision of 0.2630, macro recall of 0.3864, and macro F1-score of 0.3086 using class-specific thresholds selected on validation data.

These metrics depend on the selected operating thresholds. A threshold that increases sensitivity may also increase false-positive predictions, while a more conservative threshold may miss positive cases. Therefore, threshold selection should reflect the intended evaluation objective and should be performed without using test labels.

The thresholds in this project were selected using validation predictions and then applied to the held-out test set. This separation helps avoid direct test-set threshold tuning.

## 5. Pneumonia as a Challenging Label

Pneumonia remained a notable weakness. The weighted model achieved ROC-AUC of 0.7193 and AP of 0.0348 for this label. At the selected threshold, test recall was 0.0957 and F1-score was 0.0758. The model missed 189 of the 209 positive test cases.

This result demonstrates that overall macro metrics can conceal important class-specific weaknesses. A model with acceptable aggregate discrimination may still perform poorly for an individual finding. Class-specific sensitivity, precision, prevalence, and error patterns must therefore be examined before drawing conclusions about practical utility.

## 6. Model Interpretability and Grad-CAM

Grad-CAM was used to generate exploratory visualizations of regions that contributed to selected model predictions. These visualizations can support qualitative inspection of model behaviour and help identify cases that merit further investigation.

However, Grad-CAM activation maps are not validated lesion localization or segmentation outputs. Without expert-annotated localization references and a dedicated localization evaluation, the maps cannot establish that the model attended to the correct anatomical or pathological region.

Accordingly, the Grad-CAM results should be interpreted as exploratory explanations of model activation rather than evidence of clinical reasoning or diagnostic correctness.

## 7. Reproducibility and Generalizability

The patient-wise data partitioning audit found no patient overlap between the training, validation, and test partitions. This reduces the risk of leakage caused by the same patient's images appearing across different partitions.

Nevertheless, evaluation on a held-out partition from the same dataset does not establish generalization to other hospitals, imaging systems, patient populations, or acquisition protocols. External validation was not performed.

Some weighted-training details were not recovered, including the exact loss configuration, class-weighting method, batch size, and training transforms. Multiple random-seed experiments and confidence intervals were also unavailable. These gaps limit independent reproduction and the strength of comparative conclusions.

## 8. Implications for Future Research

Future work should prioritize the following:

- Repeat weighted and unweighted experiments under controlled and fully documented conditions.
- Evaluate multiple random seeds and report uncertainty estimates.
- Investigate low-performing labels, particularly Pneumonia.
- Examine class-specific threshold strategies and their precision-recall trade-offs.
- Conduct external validation using an independent dataset.
- Evaluate Grad-CAM against expert-annotated regions if localization claims are to be investigated.
- Recover and document the complete preprocessing and training pipeline.

## 9. Overall Interpretation

The recorded results suggest that the weighted DenseNet121 experiment performed better than the available unweighted experiment on the reported test metrics. However, incomplete training documentation, separate experimental runs, class-specific weaknesses, and the absence of external validation prevent strong claims about causal benefit, generalizability, or clinical readiness.

The project should therefore be regarded as an exploratory research evaluation of multi-label chest X-ray classification, not as a clinically validated diagnostic system.
