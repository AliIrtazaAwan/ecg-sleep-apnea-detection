# PhysioNet Apnea-ECG Baseline (Subject-Disjoint CV)

Per-minute obstructive sleep apnea detection from single-lead ECG (RR intervals and QRS-amplitude ECG-derived respiration) on the PhysioNet Apnea-ECG v1.0.0 database (70 records, 31 inferred subjects, 34,271 scored minutes).

## Key Design Choices
- **Primary evaluation:** Subject-disjoint 5-fold `StratifiedGroupKFold` with subject-clustered bootstrap 95% confidence intervals.
- **Secondary evaluation:** Official Challenge 2000 split (`a`/`b`/`c` vs. `x`), explicitly flagged because 23/35 test records share a subject with the training set.
- **Baselines & ablations:** Logistic Regression and `HistGradientBoostingClassifier` (5-min context, 1-min, and 10-s windows) vs. a compact 30,113-parameter 1D-CNN.

## Files Included
- `sleep_apnea_detection.ipynb`: Complete Kaggle/Jupyter notebook (data loading, QRS/EDR feature extraction, CV training, bootstrap evaluation, plots, and LaTeX export).
- `RUN_REPORT.txt`: Summary metrics, fold splits, QRS agreement checks, and record-level failure cases.
- `cnn_official_split.keras`: Saved 1D-CNN model weights from the official-split run.
- `cv_predictions.csv` & `record_level_cnn.csv`: Per-minute CV predictions and record-level summary outputs.
- `apnea_macros.tex`, `apnea_rows_cv.tex`, `apnea_rows_official.tex`: LaTeX macros and table rows generated from the run.

## Caveats
- Subject IDs are inferred from anthropometrics plus merging `c05`/`c06`.
- Run-to-run variance exists across hardware/seed configurations; verify `RUN_REPORT.txt` against `apnea_macros.tex` before citing in a manuscript or application.
- Built as a reproducible PhD application baseline (TU/e vacancy ref. `2026/845` context), not a standalone peer-reviewed publication.
