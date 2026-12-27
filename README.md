# AI-Powered-Meningioma-MRI-Analysis
3D MRI Segmentation · Radiomics-Based Histopathology Prediction
This repository documents two complementary Deep-learning workflows developed for the **AI in Healthcare** meningioma challenge:

1. **Task 1 — 3D MRI segmentation:** modality-specific 3D nnU-Net v2 models for tumour segmentation in contrast-enhanced T1, T2 and ADC, and peritumoral-edema segmentation in FLAIR.
2. **Task 2 — Radiomics-based classification:** handcrafted MRI features and machine-learning ensembles for predicting WHO grade, Ki-67 group, brain invasion and histological variant.

The project is organised around reproducible notebooks, methodology notes, evaluation evidence and publication-safe architecture diagrams.
The original dataset, patient-level predictions, model checkpoints and submission files are intentionally excluded.

## At a glance

| Workstream | Input | Output | Main method |
|---|---|---|---|
| **Task 1 — Segmentation** | 3D T1, T2, ADC and FLAIR MRI | Tumour masks (T1/T2/ADC) and edema mask (FLAIR) | Four modality-specific 3D nnU-Net v2 pipelines |
| **Task 2 — Radiomics** | MRI volumes and organiser-provided ROI masks | WHO grade, Ki-67 group, brain invasion, histological variant | Shape, intensity, texture/GLCM and spatial features + model ensembles |



## Architecture

### Task 1 — 3D MRI segmentation

![Task 1 segmentation architecture](<img width="2400" height="1600" alt="01_task1_segmentation" src="https://github.com/user-attachments/assets/01dcd68e-b63a-445d-8fe8-fc1c683ec634" />
)


### Task 2 — Radiomics-based classification

![Task 2 radiomics architecture](<img width="2400" height="1600" alt="02_task2_radiomics" src="https://github.com/user-attachments/assets/d304c0ab-1b33-4a00-9fc1-c50ee93c42e1" />
)
