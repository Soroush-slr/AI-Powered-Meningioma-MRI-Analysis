<div align="center">

# AI-Powered Meningioma MRI Analysis

### 3D Deep Learning Segmentation | Radiomics | Machine Learning | Medical AI

<p>
  <img src="https://img.shields.io/badge/Domain-Medical%20AI-blue" />
  <img src="https://img.shields.io/badge/Imaging-3D%20MRI-purple" />
  <img src="https://img.shields.io/badge/Segmentation-nnU--Net%20v2-green" />
  <img src="https://img.shields.io/badge/Classification-Radiomics-orange" />
  <img src="https://img.shields.io/badge/Environment-Google%20Colab-yellow" />
</p>

**An AI-driven framework for automated 3D meningioma segmentation and preoperative prediction of histopathological characteristics from multimodal MRI.**

</div>

---

## Overview

This project presents two complementary AI pipelines developed for a meningioma analysis challenge in medical imaging.

The framework combines **3D deep learning-based medical image segmentation** with **radiomics-driven machine learning classification** to extract meaningful imaging biomarkers and predict clinically relevant tumor characteristics from preoperative MRI scans.

The project consists of two major tasks:

### Task 1 — Automated 3D Meningioma Segmentation

Development of four modality-specific 3D nnU-Net v2 models to automatically segment:

- Tumor regions in T1-weighted contrast-enhanced MRI.
- Tumor regions in T2-weighted MRI.
- Tumor regions in ADC maps.
- Peritumoral edema in FLAIR MRI.

The segmentation pipeline also incorporates spatial preprocessing, connected-component analysis, cross-sequence consistency checks, false-positive reduction, and output geometry validation.

### Task 2 — Radiomics-Based Histopathological Prediction

Development of a machine learning framework to predict meningioma characteristics using quantitative features extracted from multimodal MRI images and pre-existing segmentation masks.

The pipeline addresses four prediction targets:

- WHO tumor grade: Grade 1 vs. Grade 2/3.
- Ki-67 proliferation index: Low vs. High.
- Brain invasion: Present vs. Absent.
- Histopathological variant: Four-class classification.

Unlike Task 1, this task uses the provided tumor and edema masks and does not require training another segmentation model.

---

## Project Highlights

| Component | Methodology | Main Output |
|---|---|---|
| 3D Segmentation | nnU-Net v2, 3D Full Resolution | 3D tumor and edema masks |
| Image Preprocessing | SimpleITK, NIfTI geometry handling | Standardized MRI volumes |
| Post-processing | Connected components and spatial fusion | Refined segmentation masks |
| Feature Extraction | Shape, intensity, texture and spatial radiomics | Quantitative imaging biomarkers |
| Feature Selection | Variance filtering, correlation filtering and statistical selection | Reduced feature space |
| Classification | Logistic Regression, SVM, Random Forest, Extra Trees | Histopathological predictions |
| Ensemble Learning | Cross-validation-driven model selection and soft voting | Final classification results |
| Model Evaluation | Dice, HD95, RVD, ROC-AUC, F1 and Balanced Accuracy | Performance reports |

---

---

# Project Architecture & Workflows

The following diagrams provide a visual overview of the proposed AI framework, including the overall project architecture, the 3D segmentation pipeline, and the radiomics-based classification workflow.

## 1. Overall Project Architecture

<p align="center">
  <img
    src="outputs/Meningioma_AI_Professional_Flowcharts/00_project_overview.svg"
    alt="Overall AI-Powered Meningioma MRI Analysis Architecture"
    width="100%"
  />
</p>

<p align="center">
  <em>Figure 1. Overall architecture of the proposed meningioma MRI analysis framework.</em>
</p>

---

## 2. Task 1 — 3D Meningioma Segmentation Workflow

<p align="center">
  <img
    src="outputs/Meningioma_AI_Professional_Flowcharts/01_task1_segmentation.svg"
    alt="3D Meningioma Segmentation Pipeline"
    width="100%"
  />
</p>

<p align="center">
  <em>Figure 2. Modality-specific 3D nnU-Net v2 segmentation pipeline for tumor and peritumoral edema.</em>
</p>

---

## 3. Task 2 — Radiomics-Based Classification Workflow

<p align="center">
  <img
    src="outputs/Meningioma_AI_Professional_Flowcharts/02_task2_radiomics.svg"
    alt="Radiomics-Based Histopathological Classification Pipeline"
    width="100%"
  />
</p>

<p align="center">
  <em>Figure 3. Radiomics feature extraction, feature selection, machine learning, and histopathological prediction workflow.</em>
</p>

---


# Task 1 — 3D Meningioma Segmentation

## 1.1 Objective

The goal of this task is to develop an automated 3D segmentation system capable of identifying meningioma tumor regions and surrounding peritumoral edema from four MRI sequences.

Each MRI sequence is handled by its own nnU-Net v2 3D full-resolution model.

## 1.2 Input Modalities and Segmentation Targets

| MRI Modality | Segmentation Target |
|---|---|
| T1 (Contrast-Enhanced) | Meningioma Tumor |
| T2 | Meningioma Tumor |
| ADC | Meningioma Tumor |
| FLAIR | Peritumoral Edema |

## 1.3 Methodology

The segmentation workflow consists of the following stages:

**1. Data Preparation**

- Loading 3D NIfTI images and reference segmentation masks.
- Checking image and mask dimensions, spacing, origin and orientation.
- Reorienting medical images into a consistent physical orientation.
- Resampling masks to match their corresponding MRI image grids.
- Converting non-background reference labels into binary segmentation masks.

**2. Dataset Construction**

- Building four independent nnU-Net datasets.
- Preparing modality-specific training images and segmentation labels.
- Running nnU-Net planning and preprocessing.
- Checking dataset integrity before model training.

**3. Model Training**

Four independent nnU-Net v2 models are trained using the 3D full-resolution configuration.

The final training workflow uses a fold-all strategy, initialized from previously trained fold-0 checkpoints whenever available. If those checkpoints are unavailable, the notebook can fall back to training from scratch.

**4. Model Inference**

- Running predictions on unseen test patients.
- Using test-time augmentation (TTA).
- Preferring final fold-all checkpoints when available.
- Retaining checkpoint fallbacks for sequences without a completed final model.

**5. Post-processing and False-positive Reduction**

Several post-processing strategies are implemented:

- Connected-component filtering.
- Removal of small or isolated components where appropriate.
- Cross-sequence spatial fusion.
- T1-based anatomical anchoring.
- Distance-based spatial gating.
- Modality-specific post-processing selection using validation evidence.

**6. Output Reconstruction and Quality Assurance**

- Resampling segmentation masks onto the original MRI grids.
- Preserving original image affine information.
- Validating output dimensions and voxel spacing.
- Checking integer-valued mask data.
- Generating patient-level visual quality-control overlays.
- Identifying suspicious volumes and low inter-sequence agreement.

## 1.4 Segmentation Evaluation

The segmentation workflow considers the following metrics:

| Metric | Purpose |
|---|---|
| Dice Score | Measures spatial overlap between prediction and reference mask |
| HD95 | Measures boundary discrepancies |
| RVD | Measures relative volume difference |

The notebook also implements an internal composite validation score to compare post-processing configurations:

$$
S = 100 \left(
0.70D +
\frac{0.20}{1 + HD95/20} +
\frac{0.10}{1 + |RVD|/30}
\right)
$$

Here, RVD is expressed as a percentage.

This internal score is used for model post-processing selection and should not be confused with an independently verified official leaderboard score.

---

# Task 2 — Radiomics-Based Histopathological Prediction

## 2.1 Objective

The second task focuses on predicting important meningioma pathological characteristics before surgery using quantitative MRI biomarkers.

The objective is to investigate the relationship between MRI-derived imaging features and histopathological characteristics.

The framework uses the segmentation masks supplied with the dataset to define tumor and edema regions of interest (ROIs).

## 2.2 Prediction Targets

| Target | Classification Type | Classes |
|---|---|---|
| WHO Grade | Binary | Grade 1 / Grade 2-3 |
| Ki-67 | Binary | Low / High |
| Brain Invasion | Binary | Absent / Present |
| Histopathological Variant | Multiclass | Meningothelial / Fibroblastic / Transitional / Others |

## 2.3 Radiomics Feature Extraction

A custom radiomics feature extraction pipeline is implemented using Python, NumPy, SciPy, SimpleITK and scikit-image.

The extracted features cover several complementary categories:

**Shape Features**
- Tumor volume.
- Surface area.
- Sphericity.
- Spatial extent.
- Elongation.
- Flatness.
- Number of involved slices.

**First-Order Intensity Features**
- Mean and standard deviation.
- Minimum and maximum intensity.
- Median and intensity percentiles.
- Interquartile range.
- Skewness and kurtosis.
- Energy and entropy.

**Texture Features**

Gray-Level Co-occurrence Matrix (GLCM) features are extracted across multiple in-plane directions, including:

- Contrast.
- Homogeneity.
- Energy.
- Entropy.
- Correlation.

**Relative Intensity Features**

MRI intensities are also examined relative to normal-appearing brain tissue to capture potentially meaningful differences between tumor regions and surrounding tissue.

**Spatial and Anatomical Features**

- Anterior-posterior tumor location.
- Left-right location.
- Distance from the midline.
- Tumor depth relative to the brain surface.
- Tumor-to-edema volume ratio.
- Edema presence.

Additional tumor-rim regions are extracted from T1 and T2 masks to investigate peritumoral imaging characteristics.

In the recorded execution, the training feature table contained 103 patients and 210 numerical predictors per patient.

## 2.4 Data Preprocessing and Feature Selection

The classification pipeline includes:

1. Missing-value imputation using median values.
2. Low-variance feature removal.
3. Correlation-based feature filtering.
4. Feature scaling and transformation.
5. Statistical feature selection using ANOVA F-statistics.
6. Class-weighted model training where appropriate.

The selected features and preprocessing transformations are incorporated into the machine learning pipelines to support consistent training and inference.

## 2.5 Machine Learning Models

Multiple machine learning algorithms are evaluated:

| Model | Purpose |
|---|---|
| Logistic Regression | Linear classification and regularized feature modeling |
| Elastic Net Logistic Regression | Combined L1/L2 regularization |
| Support Vector Machine | Nonlinear classification using RBF kernels |
| Random Forest | Ensemble tree-based classification |
| Extra Trees | Randomized decision-tree ensembles |
| Balanced Random Forest | Handling imbalanced classification targets |

The final candidate selection is performed separately for each prediction target.

**Ensemble Learning**

The framework evaluates different ensemble sizes and combinations using soft voting.

For binary targets, probability thresholds are selected using cross-validation-based procedures.

For multiclass prediction, class-level performance and class weighting are also investigated.

A grade-aware modeling strategy is additionally evaluated for Ki-67 and brain invasion.

## 2.6 Cross-Validation Strategy

Model comparison and selection use repeated stratified 5-fold cross-validation with four repetitions.

The cross-validation predictions are used to investigate:

- Model performance and stability.
- Ensemble size.
- Decision thresholds.
- Class weights.
- Target-specific model combinations.

After model selection, the selected final models are fitted using all available labeled patients.

The framework also includes diagnostics to compare training and test feature distributions and investigate potential feature shifts.

## 2.7 Classification Evaluation Metrics

**Binary Classification**

- ROC-AUC.
- Average Precision (AP).
- F1-score.
- Sensitivity.
- Specificity.
- Precision.
- Balanced Accuracy.
- Confusion Matrix.

**Multiclass Classification**

- Macro-F1.
- Micro-F1.
- Balanced Accuracy.
- Per-class Recall.
- Confusion Matrix.

---

# Validation Results

The following values are taken from the saved notebook execution outputs. They represent internal validation estimates, not independent test-set performance.

## Task 1 — Segmentation

The notebook's fold-0 validation run contained 21 validation cases for the sequences with available validation predictions.

| Sequence | Selected Strategy | Internal SeriesScore |
|---|---|---:|
| T1 | Connected-component filtering | 71.98 |
| T2 | Raw predictions | 59.36 |
| ADC | T1-anchored fusion + connected-component filtering | 66.65 |
| FLAIR | T1-guided spatial gating | Not available |

FLAIR did not have corresponding fold-0 validation predictions in the recorded execution, so a comparable validation score is not reported.

The final inference notebook also completed a format and geometry validation of 88 NIfTI mask files across 22 test patients, with no reported geometry or data-type errors.

## Task 2 — Classification

<details>
<summary><b>Cross-validation performance details</b></summary>

| Prediction Target | Patients Used | CV Score | Nested / Honest Score | ROC-AUC | F1 / Macro-F1 |
|---|---:|---:|---:|---:|---:|
| WHO Grade | 103 | 68.3 | 67.4 | 0.767 | 0.613 |
| Ki-67 | 97 | 58.2 | 58.2 | 0.736 | 0.444 |
| Brain Invasion | 103 | 56.3 | 53.2 | 0.721 | 0.462 |
| Histological Variant | 102 | 31.7 | 31.7 | — | 0.315 |

Additional Balanced Accuracy results:

| Target | Balanced Accuracy |
|---|---:|
| WHO Grade | 0.739 |
| Ki-67 | 0.697 |
| Brain Invasion | 0.775 |
| Histological Variant | 0.321 |

**Average cross-validation score:**

- Optimistic estimate: 53.6 / 100
- Nested / honest estimate: 52.6 / 100

</details>

**Important interpretation:**

The dataset contains a relatively small number of positive examples for some prediction targets, particularly Ki-67 and brain invasion. The minority classes in histopathological variant classification are also underrepresented.

Therefore, the reported results should be interpreted with consideration of dataset size, class imbalance and validation uncertainty.

The reported CV estimates do not establish clinical generalizability.

---

# Dataset Description

The project uses a multimodal preoperative meningioma MRI dataset.

The dataset includes:

- T1-weighted MRI.
- T2-weighted MRI.
- ADC maps.
- FLAIR MRI.
- Corresponding segmentation masks.
- Patient-level clinical and pathological information.

## Expected Dataset Structure

```text
Dataset/
│
├── MetaData.json
├── patients.csv
│
├── Patient001/
│   ├── data/
│   │   ├── ADC.nii.gz
│   │   ├── FLAIR.nii.gz
│   │   ├── T1.nii.gz
│   │   └── T2.nii.gz
│   │
│   └── label/
│       ├── ADC.nii.gz
│       ├── FLAIR.nii.gz
│       ├── T1.nii.gz
│       └── T2.nii.gz
│
├── Patient002/
│   └── ...
│
└── Patient100/
    └── ...
```

All medical images and reference masks are provided in compressed NIfTI format (`.nii.gz`).

The clinical table includes pathological information such as WHO grading, histopathological variant, brain invasion and recurrence.

---

# Repository Structure

```text
AI-Powered-Meningioma-MRI-Analysis/
│
├── notebooks/
│   ├── 01_task1_3d_nnunet_segmentation.ipynb
│   └── 02_task2_radiomics_classification.ipynb
│
├── outputs/
│   └── figures/
│       ├── task1_multimodal_overlay.png
│       ├── task1_training_curves.png
│       └── task2_cv_scores.png
│
├── requirements/
│
└── README.md
```
## Visual Results
### 3D Segmentation Results

<p align="center">
  <img src="outputs/Segmentation/1.png" width="100%" alt="Four-modality MRI segmentation quality-control output" />
</p>
### nnU-Net Training and Spatial Analysis

<p align="center">
  <img src="outputs/figures/03_task1_nnunet_training_progress.png" width="85%" alt="nnU-Net v2 training progress for T1, T2, ADC and FLAIR" />
</p>

<p align="center">
  <img src="outputs/figures/04_task1_spatial_gating_analysis.png" width="100%" alt="Spatial gating analysis" />
</p>

### Radiomics Classification Results

<p align="center">
  <img src="outputs/figures/05_task2_cv_scores.png" width="85%" alt="Task 2 cross-validation summary" />
</p>

<p align="center">
  <img src="outputs/figures/06_task2_classification_metrics.png" width="90%" alt="Task 2 target-wise classification metrics" />
</p>

The repository focuses on source notebooks, methodology documentation and publication-safe visual evidence.

Patient-level datasets, trained model checkpoints and competition submission files are intentionally excluded.

---

# Installation and Execution

## Environment

The notebooks were developed for Google Colab and use Google Drive for dataset and model storage.

**Task 1 — Segmentation**

Recommended environment:

- Google Colab with GPU acceleration.
- Python.
- PyTorch and CUDA.
- nnU-Net v2.
- SimpleITK.
- NiBabel.
- NumPy and Pandas.
- SciPy.
- Matplotlib and Seaborn.

The Task 1 notebook installs its main dependencies in the setup section.

**Task 2 — Radiomics Classification**

The classification pipeline can run on CPU and uses:

- Python.
- NumPy.
- Pandas.
- SciPy.
- SimpleITK.
- NiBabel.
- scikit-image.
- scikit-learn.
- imbalanced-learn (when available).

PyRadiomics is optional; the recorded execution uses the notebook's built-in radiomics feature extractor.

## Running Task 1

1. Open the Task 1 notebook in Google Colab.
2. Enable GPU acceleration.
3. Mount Google Drive.
4. Place the training archive (`dataset-9.zip`) in the configured Drive location.
5. Configure the test dataset directory (`Participants`).
6. Run the notebook sequentially.
7. Review training curves, prediction overlays and quality-control reports.
8. Retrieve the generated `prediction.zip`.

## Running Task 2

1. Open the Task 2 notebook in Google Colab.
2. Mount Google Drive.
3. Place the training archive (`dataset-9.zip`) in the configured location.
4. Configure the `Participants_Task2` directory.
5. Configure the organizer's Excel template if available.
6. Run feature extraction and model selection.
7. Review the cross-validation reports.
8. Retrieve `submission_task2.csv`.

Paths and configuration variables should be adjusted according to the local Google Drive structure.

---

# Output Formats

## Task 1 — Segmentation

The generated output structure follows the expected patient-level submission format:

```text
prediction/
│
├── T_Patient001/
│   └── predict/
│       ├── T1.nii.gz
│       ├── T2.nii.gz
│       ├── ADC.nii.gz
│       └── FLAIR.nii.gz
│
└── T_Patient002/
    └── ...
```

The output masks are reconstructed on the original image grids with corresponding spatial geometry.

## Task 2 — Classification

The classification pipeline generates:

```text
submission_task2.csv
```

The output contains:

- PatientID.
- WHO Grade prediction.
- Histopathological Variant.
- Brain Invasion prediction.
- Ki-67 group.
- Associated probabilities for the binary predictions.
- Submission-template fields.

The `Recurrence` field is populated with a constant value of zero to satisfy the provided submission template. It is not a trained prediction target in the current implementation.

---

# Technical Limitations and Future Improvements

Potential directions for future development include:

- Integration of segmentation uncertainty estimation.
- SHAP-based radiomics feature explainability.
- Feature-importance analysis for target-specific classifiers.
- Larger and more diverse multicenter MRI datasets.
- External validation on independent patient cohorts.
- More robust handling of rare histopathological classes.
- Improved calibration of classification probabilities.
- Further investigation of domain shift across imaging protocols.
- Integration of segmentation and radiomics outputs into a unified analysis workflow.

The current implementation does not generate validated SHAP, Grad-CAM or attention-map explanations.

---

# Scientific and Technical References

**nnU-Net**

Isensee, F., Jaeger, P. F., Kohl, S. A., Petersen, J., & Maier-Hein, K. H. (2021).

*nnU-Net: a self-configuring method for deep learning-based biomedical image segmentation.*

Nature Methods, 18, 203–211.

**Relevant Tools**

- [nnU-Net v2](https://github.com/MIC-DKFZ/nnUNet)
- [SimpleITK](https://simpleitk.org/)
- [NiBabel](https://nipy.org/nibabel/)
- [scikit-learn](https://scikit-learn.org/)
- [scikit-image](https://scikit-image.org/)

---

# Disclaimer

This project is an academic research prototype developed for medical imaging and machine learning research.

**It is not a medical device and is not intended for clinical diagnosis, treatment planning or independent clinical decision-making.**

All predictions require appropriate scientific validation and expert clinical review.

The competition dataset is not redistributed with this repository. Dataset access and usage must comply with the original organizers' terms and conditions.

---

<div align="center">

**Developed by [Soroush-slr](https://github.com/Soroush-slr)**

*Artificial Intelligence · Medical Imaging · Deep Learning · Radiomics*

</div>
