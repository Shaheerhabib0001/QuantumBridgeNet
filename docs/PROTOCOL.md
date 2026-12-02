# Experimental Protocol

This document describes, step by step, how the data split, the training runs and the analyses reported in the article were produced. The numerical settings are listed in `configuration/experiment_configuration.yaml`.

## 1. Leakage-free group split

1. **Scan.** Every image of the Kaggle dataset is listed with its class. The dataset is a Roboflow export, and file names of the form `<source>_jpg.rf.<hash>.jpg` identify augmented copies of one source photograph. All copies of a source photograph form one group (2,059 source photographs).
2. **Near-duplicate merging.** A 64-bit perceptual hash (DCT pHash) is computed for each image: the greyscale image is resized to 32 × 32, the 2-D DCT is taken, and the top-left 8 × 8 block is thresholded at its median. Within each class, groups that contain images within Hamming distance 6 of each other are merged with union-find, which gives 2,048 groups.
3. **Assignment.** Within each class, the groups are shuffled with the split seed (2026) and assigned greedily to the partition furthest below its target size (80/10/10 by image count). No group crosses partitions.
4. **Audit.** Every validation and test image is compared with all training images. Six images have a training neighbour within Hamming distance 10, and none within distance 6 (`data_split/split_cross_duplicates.csv`).

The resulting assignment of every image is given in `data_split/split.csv`.

## 2. Preprocessing and feature extraction

Images are resized (bilinear) to 224 × 224 (299 × 299 for InceptionV3) and normalised with the ImageNet mean and standard deviation. The encoders are ImageNet-pre-trained, frozen and kept in inference mode.

Each training image is encoded ten times, with a different random augmentation for each of the ten epochs. The augmentations are a horizontal flip, a vertical flip, a rotation, colour jitter and random greyscale, with the probabilities and ranges in the configuration file. In epoch *e*, every model receives augmented view *e*, so all models see identical inputs. Validation and test images are encoded once, without augmentation.

## 3. Training and model selection

All models share one protocol (Table 4 of the article):
- Adam with cosine annealing from 1e-3 to 5e-5, weight decay 1e-4 and batch size 16.
- Label-smoothed (ε = 0.05), class-weighted cross-entropy.
- A weighted random sampler with w_c = N / n_c.
- At most 10 epochs, with early stopping after 4 epochs without improvement in validation accuracy.

The checkpoint with the best validation accuracy is evaluated once on the test set. The seeds 42, 123 and 777 control the initialisation, the sampling order and the order of the augmented views. The low-data analysis additionally uses the seeds 2024 and 3407.

Each run is stored as one JSON file in `results/per_run.zip`, and its class probabilities for every validation and test image as one NPZ file in `results/per_image_predictions.zip`.

## 4. Statistical analysis

- Results are reported as mean ± standard deviation over seeds.
- 95% confidence intervals come from a two-level percentile bootstrap with 4,000 replicates. Each replicate draws a seed and then resamples the 425 test images.
- Each model is compared with QBN using McNemar's exact test on per-image correctness (one test per seed) and a paired t-test over seeds.
- The Holm–Bonferroni correction is applied across the comparisons.

## 5. Gradient scan (Section 4.7 and Fig. 10)

**Model.** For each width n ∈ {2, 4, 6, 8, 10, 12}, a hybrid model is built with:
- a genuine n-qubit PennyLane circuit as its branch (`default.qubit`, AngleEmbedding, StronglyEntanglingLayers of depth L = n, Pauli-Z expectation on every qubit);
- a classical bypass tanh(W_bypass f).

The circuit inputs are π · tanh(Linear₁₂₈₀→ₙ(f)). The circuit outputs and the bypass output are added and classified by Linear(n → 4) with the cross-entropy loss.

**Data and initialisation.**
- The batch is 16 encoder features from the test set. Class labels are drawn at random, because only gradients at initialisation are measured.
- 60 random initialisations are drawn for each width (PyTorch seed 1000·n + k, k = 0, …, 59).
- Circuit weights are drawn uniformly from [0, 2π); linear layers use the PyTorch default initialisation.

**Two different quantities are recorded.** They describe different gradient paths and are not a direct comparison of optimisation quality.

| Quantity | Gradient path | Definition | n = 2 | n = 12 | Ratio |
|---|---|---|---|---|---|
| Circuit-parameter gradient variance | Quantum branch | Variance over the 60 initialisations of ∂L/∂θ for one fixed circuit parameter (first rotation angle of the first layer on the first qubit) | 3.64 × 10⁻⁴ | 5.0 × 10⁻⁷ | 728-fold decrease |
| Squared bypass-weight gradient | Classical bypass | Per-parameter root-mean-square gradient of W_bypass, ‖∂L/∂W_bypass‖_F / √(1280 n), averaged over the 60 initialisations and then squared | 5.7 × 10⁻⁴ | 9.2 × 10⁻⁵ | 6.2-fold decrease |

The raw values of every initialisation are in `results/summaries/gradient_barren_plateau_scan.csv`, and the per-width summary is in `results/summaries/gradient_barren_plateau_summary.csv`. The summary stores the variance (first quantity) and the mean per-parameter bypass gradient before squaring (second quantity).

**During training.** The gradient norms of the circuit parameters (`gradnorm_branch`) and of the bypass weights (`gradnorm_bypass`) are logged in every epoch. They are part of the per-epoch history in each run file.

## 6. Video pipeline

150 frames are sampled uniformly from each video. Vehicles are detected with COCO-pre-trained YOLOv8n or Faster R-CNN (ResNet-50-FPN). Each box is padded by 5%, cropped, resized to 224 × 224 and classified by QBN. All stages are timed on the CPU.

No ground-truth vehicle annotations are available for the videos. The reported quantity is therefore the agreement between the QBN class and the detector's COCO class, which is not classification accuracy.
