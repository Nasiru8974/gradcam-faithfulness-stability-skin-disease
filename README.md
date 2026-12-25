# Faithfulness and Stability of Grad-CAM Explanations in Skin-Disease Classification

## Overview

This repository provides supporting research materials for a study evaluating the faithfulness and stability of Gradient-weighted Class Activation Mapping (Grad-CAM) explanations in skin-disease classification.

The study investigates three convolutional neural network (CNN) architectures:

- EfficientNetB0
- ResNet50
- DenseNet121

Explanation faithfulness was evaluated using deletion and insertion experiments, while explanation stability was examined under controlled image transformations.

The repository contains experimental results, statistical analyses, duplicate-screening records, figures, and a Jupyter Notebook documenting the experimental configuration and validation procedures.

## Dataset

The study uses the **Skin Disease Dataset** published by Prashant Kumar Mishra (`pacificrm`) on Kaggle:

https://www.kaggle.com/datasets/pacificrm/skindiseasedataset

The source dataset is listed under the **Creative Commons CC0 1.0 Universal Public Domain Dedication**.

Although the original dataset contains 22 disease categories, this study focuses on five classes:

- Acne
- Eczema
- Psoriasis
- Tinea
- Vitiligo

The original test partition contained 448 images. Cross-partition near-duplicate screening identified 14 test images associated with near-duplicate matches in the training or validation partitions. These images were excluded, resulting in a duplicate-screened evaluation subset of 434 images.

### Final evaluation subset

| Class | Number of images |
|---|---:|
| Acne | 65 |
| Eczema | 111 |
| Psoriasis | 87 |
| Tinea | 101 |
| Vitiligo | 70 |
| **Total** | **434** |

The labels supplied with the source dataset were used as reference labels. Independent dermatologist verification of the images and labels was not performed as part of this study.

## Duplicate screening

A custom 64-bit difference hash (dHash) procedure was used to identify potential near-duplicate images across dataset partitions.

The procedure involved:

1. Converting images to grayscale.
2. Resizing images to 9 × 8 pixels.
3. Generating 64-bit difference hashes using Pillow and NumPy.
4. Comparing hashes using Hamming distance.
5. Treating a Hamming distance of 8 or less as a candidate near-duplicate match.

A Hamming distance of zero represents an exact hash match.

The screening identified 30 candidate image pairs grouped into 28 duplicate groups. Fourteen test images were excluded from the final evaluation subset.

The duplicate-audit files and the list of excluded images are provided in the `data/` directory.

Perceptual hashing is a screening method and cannot guarantee the identification of every visually similar image.

## Experimental methodology

### Grad-CAM generation

Grad-CAM explanations were generated for 434 images using the three CNN architectures, producing 1,302 model-image explanations.

The selected target convolutional layers were:

| Architecture | Target layer | Heatmap resolution |
|---|---|---|
| EfficientNetB0 | `efficientnetb0` | 7 × 7 |
| ResNet50 | `resnet50` | 7 × 7 |
| DenseNet121 | `densenet121` | 7 × 7 |

The resulting heatmaps were resized to 224 × 224 pixels for image-level perturbation experiments.

The target class for each explanation was the class predicted by the corresponding model for the original image.

### Deletion-based faithfulness

Two perturbation approaches were evaluated:

**Grey replacement**

Selected image regions were replaced with a constant intensity value of 127.5.

**Gaussian-blur masking**

Selected image regions were modified using Gaussian-blur masking with a 31 × 31 kernel and sigma value of 0.

Five deletion levels were evaluated: 10%, 20%, 30%, 40%, and 50% of the 7 × 7 spatial heatmap cells.

Three region-selection strategies were compared:

- High activation
- Low activation
- Random selection

Five random repetitions were used for each image, model, and deletion level.

The corrected Gaussian-blur results are provided in `Blur_Deletion_434_FIXED.csv`. This file should be used instead of the earlier `Blur_Deletion_434.csv` file.

### Insertion-based faithfulness

Insertion experiments evaluated changes in model confidence as image regions were progressively restored according to Grad-CAM activation levels.

High-activation, low-activation, and random region-selection strategies were evaluated. Random selection used five repetitions.

Image-level insertion results and associated statistical summaries are included in the repository.

### Explanation stability

Explanation stability was evaluated under three image transformations:

- Brightness increase of 10%.
- Contrast increase of 10%.
- Gaussian noise with a normal-distribution scale of 5.0.

Spearman rank correlation and structural similarity index measure (SSIM) were used to assess consistency between original and transformed Grad-CAM explanations.

Prediction consistency was also examined.

### Statistical analysis

The repository includes descriptive statistics, paired statistical comparisons, multiple-comparison corrections, robustness analyses, and image-level results.

Statistical significance should be interpreted in the context of the experimental design and the limitations of perturbation-based explanation evaluation.

## Reproducibility notebook

The repository includes the following Jupyter Notebook:

`GradCAM_Faithfulness_Stability_Reproducibility.ipynb`

The notebook documents:

- Experimental environment and software configuration.
- Dataset and experimental path configuration.
- Dataset validation and duplicate-screening checks.
- Model checkpoint availability and prediction-output verification.
- Grad-CAM heatmap validation.
- Faithfulness result-file validation.
- Explanation-stability result validation.
- Statistical results validation.
- Final reproducibility audit.

**Important reproducibility limitation:** The notebook validates the availability, structure, and consistency of the saved experimental outputs. It does not independently regenerate the complete Grad-CAM, deletion, insertion, and stability experiments from the original images.

Full regeneration requires access to the original dataset, trained model checkpoints, and the corresponding experiment-generation procedures.

## Repository structure

```text
gradcam-faithfulness-stability-skin-disease/
│
├── README.md
│
├── GradCAM_Faithfulness_Stability_Reproducibility.ipynb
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

*Note: The directory structure above describes the main research materials. Individual supplementary filenames may differ.*

## Software environment

The experiments and subsequent validation work used Python and the following principal libraries:

| Software | Version |
|---|---|
| Python | 3.13.18 |
| TensorFlow | 2.22.0 |
| NumPy | 2.4.6 |
| Pandas | 2.2.3 |
| OpenCV | 5.1.0 |

Other libraries used in the experimental workflow include:

- Matplotlib
- SciPy
- scikit-learn
- Statsmodels
- Pillow
- scikit-image

The original experiments were conducted using Google Colab and Google Drive. The notebook contains configurable paths that should be adapted to the researcher's environment.

## Data and reproducibility notes

- The final evaluation results are based on the duplicate-screened subset of 434 images.
- The repository contains CSV results, duplicate-audit records, statistical analyses, and figures rather than the original skin photographs.
- Original trained model checkpoints are not included.
- The corrected Gaussian-blur deletion file is identified by the suffix `_FIXED`.
- The source dataset should be obtained from its original Kaggle page.
- Original Google Colab file paths are environment-specific and should be adapted before running the experiments.
- The notebook performs validation of saved outputs but does not constitute a complete independent rerun of all experiments.

## Intended use and limitations

These materials are provided to support transparency, inspection, and further research on the faithfulness and stability of visual explanations in skin-disease classification.

The results should not be interpreted as evidence that Grad-CAM highlights clinically validated disease features. The experiments assess explanation behaviour relative to the evaluated models and perturbation procedures.

The study does not establish clinical diagnostic validity or dermatologist-confirmed interpretability.

## Dataset citation

Mishra, P. K. (n.d.). *Skin Disease Dataset*. Kaggle.

https://www.kaggle.com/datasets/pacificrm/skindiseasedataset

## Licence

The source dataset is listed as CC0 1.0 Universal Public Domain Dedication. This statement refers to the source dataset's declared licence and does not automatically establish the licensing status of every third-party item or research contribution in this repository.

## Contact

For questions concerning the experimental materials, please use the GitHub repository's Issues section.
