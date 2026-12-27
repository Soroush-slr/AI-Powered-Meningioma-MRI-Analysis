MENINGIOMA AI — PROJECT FLOWCHARTS
==================================

Files
-----
00_project_overview.svg / .png
  Combined overview of the two independent project tasks.

01_task1_segmentation.svg / .png
  Detailed workflow for the final 3D nnU-Net segmentation notebook.

02_task2_radiomics.svg / .png
  Detailed workflow for the final radiomics/classification notebook.

Recommended use
---------------
- Use SVG in GitHub README and presentations when vector quality is needed.
- Use PNG for LinkedIn, slides, and applications that do not support SVG.
- The diagrams are editable vector artwork. Open SVG files in Inkscape,
  Illustrator, Figma (import SVG), or a code editor.

Technical accuracy notes
------------------------
Task 1:
- Four separate 3D full-resolution nnU-Net v2 models are represented:
  T1c tumour, T2 tumour, ADC tumour, and FLAIR edema.
- The final notebook warm-starts fold-all training from fold-0 where available.
- Test inference prefers fold-all checkpoints and falls back to fold-0.
- False-positive control includes connected-component / size filtering and
  T1-anchored cross-sequence distance gating based on training-mask geometry.
- Test set has no reference masks; the notebook provides visual QA, not test
  Dice / HD95 / RVD evaluation.

Task 2:
- Radiomics features include shape, intensity, GLCM texture,
  relative-intensity, and location/depth descriptors.
- Full candidate pool is configured as 27 models.
- Model selection uses 4 repeats of 5-fold stratified CV.
- Three binary targets and one four-class histological variant target.
- Final models are fit on all labelled cases and produce template-aligned CSV.

Publication safety
------------------
These diagrams contain workflow descriptions only. They do not contain
patient images, IDs, labels, predictions, checkpoints, or submission files.
Check the competition's publication rules before making the code or any
underlying data-derived figures public.
