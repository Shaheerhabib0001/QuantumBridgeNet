# QuantumBridgeNet (QBN): Reproducibility Materials

This repository accompanies the article

> S. Habib, M. U. G. Khan and T. Waheed, *A Hybrid Framework for Object Recognition using Quantum Computing and Deep Learning*, submitted to the *International Journal of Computational Intelligence Systems* (Springer Nature).

It contains the leakage-free data split, the preprocessing and augmentation settings, the model and training configuration, the random-seed procedure, and every per-run result file behind the tables and figures of the article.

## Source code availability

The source code of QuantumBridgeNet is part of the first author's PhD thesis at the University of Engineering and Technology, Lahore. The thesis is in progress under the supervision of Prof. Dr. Muhammad Usman Ghani Khan and Dr. Talha Waheed. For this reason the source code is confidential and is not included in this public repository.

The source code can be made available confidentially to the journal's Editor and reviewers, on request to the corresponding author, for the sole purpose of verifying the reported results.

Everything else needed to check the reported numbers is included below. That covers the exact split, the configuration, the seeds, the per-run metrics, the per-image test predictions and the analysis summaries.

## Repository contents

| Path | Content |
|---|---|
| `data_split/split.csv` | One row per image (4,245 rows): relative file path, class label, source-photograph identifier, 64-bit DCT perceptual hash, group identifier and partition (`train`, `val`, `test`) |
| `data_split/split_summary.json` | Image, source and group counts; per-class partition sizes; merge and audit thresholds; leakage audit |
| `data_split/split_cross_duplicates.csv` | Validation and test images that have a training image within Hamming distance 10 (audit only) |
| `configuration/experiment_configuration.yaml` | Preprocessing, augmentation, encoders, training hyperparameters, model-selection rule, seeds and statistical procedure |
| `docs/PROTOCOL.md` | Step-by-step description of the split generation, preprocessing, training protocol, gradient analysis and statistical tests |
| `results/per_run.zip` | One JSON file per training run (232 runs): configuration, per-epoch history (including gradient norms), best epoch, validation and test metrics |
| `results/per_image_predictions.zip` | One NPZ file per run: class probabilities and true labels for every validation and test image (used for McNemar tests, bootstrap confidence intervals and ROC curves) |
| `results/summaries/` | Aggregated tables: mean ± s.d. over seeds, per-seed accuracy, per-class metrics, robustness, computational cost, low-data analysis, gradient scan and Proposition 1 diagnostics |
| `results/video_pipeline/` | Per-video, per-frame and per-object results of the detector–classifier pipeline |

## Experiment identifiers

| ID | Experiment | Article |
|---|---|---|
| E2 | QBN and the HQCNN baselines (ResNet18, ResNet50, InceptionV3) | Tables 5–7, Figs. 6–9 |
| E3 | Encoder-matched classical controls (bypass-only, QDL-only, classical residual head, parameter-matched MLP, linear probe) | Table 8 |
| E4 | Genuine PennyLane circuits on the same encoder (4 and 8 qubits, with and without the bridge, depolarising-noise variant) | Table 8 |
| E8 | Single-component ablations | Table 9 |
| E11 | Weighted sampler and class-weighted loss (2 × 2 design) | Table 10 |
| LD / E12 | Low-data analysis (2%, 5%, 10% and 25% of the training set, five seeds) | Section 4.4 |
| Gradient scan | Circuit-parameter and bypass-weight gradients at initialisation, 2–12 qubits | Section 4.7, Fig. 10 |
| E9 | Robustness to image perturbations | Section 4.8, Fig. 11 |
| E10 | Computational cost | Section 4.9, Table 11 |
| E6 | End-to-end detector–classifier video pipeline | Section 4.10, Table 12, Figs. 12–13 |

Run files are named `<experiment>__<model>__s<seed>.json`; low-data runs are named `LD__f<percentage>__<model>__s<seed>.json`.

## Video identifiers

| Article | Result file name | Resolution | Duration |
|---|---|---|---|
| V1 | `video` | 1280 × 720 | 180 s |
| V2 | `Cars Moving On Road Stock Footage - Free Download` | 640 × 360 | 24 s |
| V3-LQ | `SampleVideo_LowQuality` | 1920 × 1080 | 42 s |
| V3-HQ | `Sample_Video_HighQuality` | 1920 × 1080 | 42 s |

No ground-truth vehicle annotations were available for the videos. The video results therefore report the agreement between the QBN class and the detector's COCO class, not classification accuracy.

## Dataset

The images are from the public Kaggle dataset *Vehicle Dataset (4 Classes [Bus, Car, Bike, Truck])* by K. Weerasinghe (version 1, MIT licence):
<https://www.kaggle.com/datasets/kavishanweerasinghe/vehicle-dataset-4-classesbus-car-bike-truck>.

The images themselves are not redistributed here. The paths in `data_split/split.csv` have the form `<class>/<original file name>`; the class `motorcycle` corresponds to the dataset's Bike class, and the original file names are unchanged.

## Citation

If you use these materials, please cite the article above. The full reference will be added here after publication.

## Copyright

© 2026 The authors. All rights reserved. The materials in this repository may be used to verify and discuss the results of the article.
