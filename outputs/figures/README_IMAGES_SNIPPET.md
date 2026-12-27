Add the PNG files in this folder to your repository under `outputs/figures/`, then paste this section into `README.md`:

```markdown
## Visual Results

### 3D Segmentation Results

<p align="center">
  <img src="outputs/figures/01_task1_multimodal_segmentation_patient006.png" width="100%" alt="Four-modality MRI segmentation quality-control output" />
</p>

<p align="center">
  <img src="outputs/figures/02_task1_multicase_prediction_overlays.png" width="100%" alt="Multi-patient segmentation overlays" />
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
```

Note: Images 01–04 are exports/compositions of saved Task 1 notebook visuals. Images 05–06 are newly plotted from the exact Task 2 metric table saved in the notebook; they are internal cross-validation results, not independent test-set results or official leaderboard scores.
