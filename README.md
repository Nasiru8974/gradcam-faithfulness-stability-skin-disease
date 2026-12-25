# Faithfulness and Stability of Grad-CAM Explanations in Skin-Disease Classification

## Overview

This repository contains supporting research data, image-level experimental results, statistical analyses, and figures for a study evaluating the faithfulness and stability of Gradient-weighted Class Activation Mapping (Grad-CAM) explanations in skin-disease classification.

The experiments examine three convolutional neural network architectures:

- EfficientNetB0
- ResNet50
- DenseNet121

The study evaluates explanation faithfulness using deletion and insertion experiments and explanation stability using image transformations.

## Dataset

The study uses the **Skin Disease Dataset** published by Prashant Kumar Mishra (`pacificrm`) on Kaggle:

https://www.kaggle.com/datasets/pacificrm/skindiseasedataset

The dataset is listed under the **Creative Commons CC0 1.0 Universal Public Domain Dedication**.

Although the original dataset contains 22 disease categories, this study focuses on five classes:

- Acne
- Eczema
- Psoriasis
- Tinea
- Vitiligo

The original test partition contained 448 images. A cross-partition near-duplicate screening procedure identified 14 test images associated with near-duplicate matches in the training or validation partitions. These 14 images were excluded, resulting in a duplicate-screened evaluation subset of 434 images.

### Final evaluation subset

| Class | Number of images |
|---|---:|
| Acne | 65 |
| Eczema | 111 |
| Psoriasis | 87 |
| Tinea | 101 |
| Vitiligo | 70 |
| **Total** | **434** |

The dataset labels supplied with the source dataset were used as reference labels. This repository does not claim independent dermatologist verification of the images or labels.

## Duplicate screening

A custom 64-bit difference hash (dHash) procedure was used to identify potential near-duplicate images across data partitions.

The procedure involved:

1. Converting images to grayscale.
2. Resizing images to 9 × 8 pixels.
3. Generating 64-bit difference hashes using Pillow and NumPy.
4. Comparing hashes using Hamming distance.
5. Treating a Hamming distance of 8 or less as a candidate near-duplicate match.

A Hamming distance of zero represents an exact hash match.

The duplicate-audit files and the list of the 14 excluded test images are provided in the `data/` directory.

Perceptual hashing is a screening method and cannot guarantee identification of every visually similar image.

## Experimental methodology

### Grad-CAM generation

Grad-CAM explanations were generated for 434 images using the three model architectures, producing 1,302 model-image explanations.

The selected convolutional layers were:

| Architecture | Target layer | Heatmap resolution |
|---|---|---|
| EfficientNetB0 | `efficientnetb0` | 7 × 7 |
| ResNet50 | `resnet50` | 7 × 7 |
| DenseNet121 | `densenet121` | 7 × 7 |

The heatmaps were resized to 224 × 224 pixels for image-level perturbation experiments.

The target class for each explanation was the class predicted by the corresponding model for the original image.

### Deletion-based faithfulness

Two perturbation approaches were evaluated:

- **Grey replacement:** selected image regions were replaced with a constant intensity of 127.5.
- **Gaussian-blur masking:** selected regions were modified using Gaussian-blur masking with a 31 × 31 kernel.

Five deletion levels were evaluated: 10%, 20%, 30%, 40%, and 50% of the 7 × 7 spatial heatmap cells.

Three region-selection strategies were compared:

- High activation
- Low activation
- Random selection

Five random repetitions were used for each image, model, and deletion level.

The corrected Gaussian-blur results are provided in `Blur_Deletion_434_FIXED.csv`. This file should be used instead of the earlier `Blur_Deletion_434.csv` file.

### Insertion-based faithfulness

Insertion experiments evaluated changes in model confidence as image regions were progressively restored according to Grad-CAM activation levels.

Image-level insertion AUC results and related summaries are included in the repository.

### Explanation stability

Explanation stability was evaluated under three image transformations:

- Brightness increase of 10%.
- Contrast increase of 10%.
- Gaussian noise with a normal-distribution scale of 5.0.

Spearman rank correlation and structural similarity (SSIM) were used to assess explanation consistency. Prediction consistency was also examined.

### Statistical analysis

The repository includes descriptive statistics, paired comparisons, statistical tests, robustness analyses, and relevant image-level results.

Statistical significance should be interpreted in the context of the experimental design and the limitations of perturbation-based explanation evaluation.

## Repository structure

```text
GITHUB_RESEARCH_PACKAGE/
│
├── README.md
│
├── data/
│   ├── excluded_test_images_14.csv
│   ├── Exact_dHash_Cross_Split_Candidates.csv
│   └── Duplicate_Group_Summary.csv
│
├── faithfulness_results/
│   ├── GradCAM_434.csv
│   ├── Grey_Deletion_434.csv
│   ├── Blur_Deletion_434_FIXED.csv
│   ├── Insertion_434.csv
│   └── Image-level and summary results
│
├── stability_results/
│   ├── Stability_434.csv
│   ├── Stability_Descriptives_434.csv
│   └── Statistical and class-wise results
│
├── classification_results/
│   └── Classification metrics
│
├── statistical_analysis/
│   └── Statistical tests, diagnostics and audit reports
│
└── figures/
    ├── faithfulness/
    ├── stability/
    └── classification/
```

## Data and reproducibility notes

- The evaluation results are based on the duplicate-screened subset of 434 images.
- The repository contains CSV results, audit records, and figures rather than the original skin photographs.
- Original trained model checkpoints are not included.
- The corrected Gaussian-blur deletion file is identified by the suffix `_FIXED`.
- The source dataset should be obtained from its original Kaggle page.
- File paths from the original Google Colab environment are not portable and should not be treated as download links.

## Intended use

These materials are provided to support transparency, inspection, and further research on the faithfulness and stability of visual explanations in skin-disease classification.

The results should not be interpreted as evidence that Grad-CAM highlights clinically validated disease features. The experiments assess explanation behaviour relative to the evaluated models and perturbation procedures.

## Dataset citation

Mishra, P. K. (n.d.). *Skin Disease Dataset*. Kaggle.

https://www.kaggle.com/datasets/pacificrm/skindiseasedataset

## Licence

The source dataset is listed as CC0 1.0 Universal Public Domain Dedication. This statement refers to the source dataset's declared licence and does not automatically establish the licensing status of every third-party item or research contribution in this repository.

## Contact

For questions concerning the experimental materials, please use the GitHub repository's Issues section.
