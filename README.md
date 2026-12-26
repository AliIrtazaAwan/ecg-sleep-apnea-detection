[README.md](https://github.com/user-attachments/files/36858730/README.md)
<img width="843" height="412" alt="apnea_examples" src="https://github.com/user-attachments/assets/28c9d5b3-d4da-4567-8596-ac8bcf6e7bd5" />
<img width="428" height="432" alt="apnea_roc" src="https://github.com/user-attachments/assets/21bfee93-71f5-4d04-b94e-12ffffb0f2ae" />
<img width="416" height="432" alt="apnea_record_level" src="https://github.com/user-attachments/assets/7ef8f4ca-8d57-402f-b9de-ddb6c544eb6d" />


# Sleep Apnea Detection from Single-Lead ECG

Per-minute sleep apnea detection from a single-lead ECG, using RR intervals and QRS-amplitude ECG-derived respiration (EDR), on the PhysioNet [Apnea-ECG database](https://physionet.org/content/apnea-ecg/1.0.0/) (70 overnight recordings, 31 subjects, 34,271 scored minutes).

The main evaluation tests on **subjects never seen in training**, because minutes from the same person and night are strongly correlated and a minute-level random split would overstate performance.

![ROC curves, subject-disjoint cross-validation](images/apnea_roc.png)

## Pipeline

1. **QRS detection.** Band-pass filtering, squared slope, moving average, a locally adaptive threshold, T-wave rejection and parabolic peak interpolation. Agreement with the database's reference annotations: median sensitivity **0.999**, median PPV **0.995**.
2. **Beat series.** RR intervals and peak-to-peak QRS amplitude (EDR), with physiologically implausible beats removed, resampled to 3 Hz.
3. **Models.**
   - **1D CNN** (30,113 parameters, TensorFlow/Keras) on a 5-minute window of the two series, centred on the scored minute.
   - **Logistic regression** and **gradient boosting** on 120 engineered time- and frequency-domain features, as baselines.
   - **Ablations** with 1-minute and 10-second windows, to measure how much context the task needs.
4. **Evaluation.** Subject-disjoint 5-fold `StratifiedGroupKFold`, early stopping on held-out training subjects, a decision threshold fixed at 0.5 in advance, and 95% confidence intervals from 1,000 bootstrap resamples of **subjects**.

## Results

### Primary: subject-disjoint 5-fold cross-validation (all 70 recordings)

| Model | Accuracy | Sensitivity | Specificity | F1 | AUC |
|---|---|---|---|---|---|
| Logistic regression | 0.874 [0.845, 0.904] | 0.813 [0.740, 0.871] | 0.912 [0.876, 0.946] | 0.831 [0.775, 0.870] | 0.942 [0.923, 0.960] |
| Gradient boosting | 0.853 [0.798, 0.895] | 0.726 [0.589, 0.821] | 0.932 [0.906, 0.956] | 0.790 [0.699, 0.848] | 0.936 [0.911, 0.956] |
| **1D CNN** | **0.877** [0.835, 0.915] | **0.821** [0.698, 0.912] | 0.912 [0.878, 0.942] | **0.836** [0.756, 0.888] | 0.934 [0.896, 0.965] |
| Gradient boosting, 1-min window | 0.777 [0.709, 0.830] | 0.601 [0.454, 0.720] | 0.885 [0.860, 0.910] | 0.673 [0.545, 0.755] | 0.858 [0.803, 0.898] |
| Gradient boosting, 10-s window | 0.604 [0.541, 0.672] | 0.357 [0.287, 0.433] | 0.755 [0.693, 0.819] | 0.407 [0.328, 0.474] | 0.590 [0.522, 0.655] |

Always predicting the majority class gives an accuracy of 0.619. The CNN and the feature-based models perform similarly (paired difference in AUC, CNN minus logistic regression: −0.008 [−0.033, +0.015]).

**Context matters.** For gradient boosting, shortening the window from 5 minutes to 10 seconds, the length of a standard paper rhythm strip, lowers AUC by 0.346 [0.291, 0.398].

### Recording level (cross-validation, apneic = AHI ≥ 5)

| Model | Apneic recordings detected | Non-apneic recordings cleared | Apnea min/h, MAE | Correlation |
|---|---|---|---|---|
| Logistic regression | 44 / 47 | 20 / 23 | 5.1 | 0.92 |
| Gradient boosting | 44 / 47 | 18 / 23 | 6.4 | 0.86 |
| 1D CNN | 43 / 47 | 17 / 23 | 5.1 | 0.90 |

![Predicted vs labelled apnea minutes per hour, one point per recording](images/apnea_record_level.png)

### Secondary: official Challenge 2000 split (train a/b/c, test x)

| Model | Accuracy | Sensitivity | Specificity | AUC |
|---|---|---|---|---|
| Logistic regression | 0.887 | 0.841 | 0.915 | 0.955 |
| Gradient boosting | 0.878 | 0.802 | 0.924 | 0.945 |
| **1D CNN** | **0.898** | **0.901** | 0.897 | **0.966** |

Reported for comparison with published work only: 23 of the 35 test recordings come from subjects who also appear in the training set, so this split is not a test on new patients.

## What the model sees

RR-interval and QRS-amplitude changes around an apnea minute (left) and a normal minute (right). The scored minute is shaded.

![Example input windows](images/apnea_examples.png)

## Files

| File | Contents |
|---|---|
| `sleep_apnea_detection.ipynb` | Full pipeline: data download, QRS detection, features, training, bootstrap evaluation, figures |
| `RUN_REPORT.txt` | Complete log of the run: folds, QRS agreement, all metrics, worst recordings |
| `cv_predictions.csv` | Per-minute cross-validated predictions for every model |
| `record_level_cnn.csv` | Per-recording summary for the CNN |
| `cnn_official_split.keras` | Trained CNN from the official-split run |
| `apnea_macros.tex`, `apnea_rows_*.tex` | Results exported for LaTeX |
| `images/` | Figures |

## Reproduce

Open the notebook on Kaggle or Jupyter with internet access. Missing PhysioNet files are downloaded automatically from the public S3 bucket. The full run takes about 7.5 minutes on Kaggle.

## Notes

- The database provides no subject identifiers. Subjects are inferred from identical age, sex, height and weight, and records c05 and c06 are merged because they are the same recording shifted by 80 seconds.
- The weakest recordings and their per-minute accuracy are listed in `RUN_REPORT.txt`.

## Author

Ali Irtaza · [aliirtaza618@gmail.com](mailto:aliirtaza618@gmail.com) · Related work: [ECG image digitization](https://github.com/AliIrtazaAwan/ecg-image-digitization)
