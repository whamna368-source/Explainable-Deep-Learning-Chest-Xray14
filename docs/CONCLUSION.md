# Conclusion

This project evaluated a DenseNet121-based deep learning approach for multi-label classification of 14 findings in the NIH ChestX-ray14 dataset, with an additional exploratory assessment using Grad-CAM.

The weighted experiment achieved a macro ROC-AUC of 0.8209 and macro Average Precision of 0.2335, compared with 0.7755 and 0.1615, respectively, in the available unweighted experiment. Higher ROC-AUC and Average Precision values were observed for all 14 labels in the recorded comparison. These findings are encouraging, but do not establish that class weighting alone caused the improvement.

Performance varied substantially across disease labels. Pneumonia remained a particularly challenging class, with an Average Precision of 0.0348 and recall of 0.0957 at its validation-selected threshold. This demonstrates the importance of examining class-specific performance rather than relying exclusively on aggregate metrics.

Grad-CAM provided exploratory visualizations of model activations. These maps were not validated as lesion localization outputs and cannot establish diagnostic reasoning or clinical correctness.

The absence of external validation, incomplete recovery of some weighted-training details, and lack of multiple random-seed experiments limit the reproducibility and generalizability of the findings.

Future research should include fully documented controlled experiments, multiple random seeds, uncertainty estimation, investigation of low-performing labels, and external validation on independent data.

Overall, this work provides an exploratory evaluation of explainable multi-label chest X-ray classification. The results support further investigation but do not establish clinical validity or readiness for diagnostic use.
