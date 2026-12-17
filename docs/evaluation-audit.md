# Evaluation and reproducibility audit

**Status:** Open — documentation-only review, December 17, 2026.

Inspected notebook and artifacts from main at commit a215c75d9b500c87b4cf61af0cdb5853f304075e. No code was changed, executed or retrained.

| ID | Severity | Finding | Recommended action |
| --- | --- | --- | --- |
| E1 | High | The testing generator and final classification report use the validation directory. No independent test set is demonstrated. | Reserve an untouched test set before training and model selection. |
| E2 | High | Sampling requests 1,000 images per class with an 80/20 split (expected 1,600/400), but saved generators report 6,325/1,592. Existing split folders are not cleared and copying skips existing destinations. This can retain stale files and create cross-split overlap on reruns. Actual overlap is not established because the data is absent. | Recreate splits from a manifest in empty folders; verify disjoint IDs and hashes. |
| E3 | High | Raw-pixel baselines and folder-based models use separate random splits. | Compare models on identical fixed splits. |
| E4 | Medium | No fixed seed for dataset sampling or splitting; slide/patient grouping is not established. | Record seeds and group by available source identifiers. |
| E5 | Medium | Feature extraction reassigns training_generator to a non-augmented generator; subsequent CNN cells may use it. | Separate feature, training and evaluation generators explicitly. |
| E6 | Medium | Pretrained backbones use generic rescaling; their expected preprocessing needs verification. | Use appropriate preprocessing for each backbone and validate inference parity. |
| E7 | Medium | ReduceLROnPlateau is referenced without a visible import; the notebook also references generated model files and a plot before they are produced. The saved execution order is inconsistent with cell order. | Fix imports, artifact paths and execution order; verify from a fresh kernel. |
| E8 | Medium | The optimizer decay argument and full-model checkpoint/weight loading depend on the Keras version. | Validate APIs in a recorded environment and use consistent save/load methods. |
| E9 | Medium | The conclusion calls non-cancerous the positive class, although the code maps cancerous to label 1. | Correct terminology and report class-wise recall and false negatives. |

## Evidence

- Notebook cells 5–7: sampling, copying and generator counts.
- Cells 10–20: raw-pixel and feature-extraction comparisons.
- Cells 31–39: transfer learning, fusion model, checkpointing and evaluation.
- Cells 41–44: prediction examples, classification report and conclusion.
- The committed training log records best validation accuracy 0.8895397782 at zero-based epoch 8, consistent with the notebook's 88.95% validation accuracy.
- The confusion counts in the notebook conclusion imply 134 missed positives out of 794 positive validation examples. They are historical values and have not been independently recalculated on data.

## Acceptance checklist

- [ ] Acquire and verify dataset provenance and access terms.
- [ ] Build reproducible train/validation/test manifests and clean output directories.
- [ ] Check duplicate and near-duplicate images, and source grouping where possible.
- [ ] Compare all models with consistent splits and clearly specified preprocessing.
- [ ] Fix notebook imports, artifact handling and execution order.
- [ ] Validate environment and model save/load behavior.
- [ ] Recompute ROC-AUC, confusion matrix, accuracy and class-wise precision/recall/F1 on an untouched test set.
- [ ] Analyze false negatives and document limitations without clinical claims.

The raw data and trained model are not present in the inspected repository. No claim of confirmed image-level leakage or independent generalization is made.
