# Feature Fusion, Robustness, and XAI Auditing for Paperboard Dent Classification

Research code and experimental provenance for the paperboard dent classification study. The study evaluates Sobel-HOG, geometry and deformation features with RBF-SVM and PSO tuning, synthetic robustness and an archived XAI audit.

**Artifact status:** The original checkpoint archive is publicly available in [GitHub Release v1.0.0](https://github.com/naniksusanti26-crypto/packaging-defect-detection/releases/tag/v1.0.0) (source snapshot commit `7ed2a88e979ca3567c89e95f532531ba42317201`).

- **Download:** [packaging_defect_checkpoints.zip](https://github.com/naniksusanti26-crypto/packaging-defect-detection/releases/download/v1.0.0/packaging_defect_checkpoints.zip)
- **Archive size:** 253,458,236 bytes.
- **Archive SHA-256:** `eb7941ea7eff43ec4478767db13cd5d27faa09b0f850a66ebe296d6ff88cd574`.
- **Contents:** 26 original checkpoint files (one development bundle and 25 fold-specific checkpoints), 17 supporting files and one archive-member checksum inventory. GitHub's displayed asset SHA-256 matches the locally verified archive; all 26 checkpoint hashes match [CHECKPOINT_MANIFEST.csv](CHECKPOINT_MANIFEST.csv).
- The archive includes derived feature matrices, dataset metadata, fold assignments and evaluation outputs, but not the original image files.

## Where to start

- [Experiment provenance and FN/FP reconciliation](EXPERIMENT_PROVENANCE.md).
- [Exact checkpoint manifest](CHECKPOINT_MANIFEST.csv): run ID, model group, fold, feature dimension, archive-relative member, SHA-256, C and gamma where applicable, manuscript linkage.
- [Recorded experiment environments](ENVIRONMENTS.md); [common dependencies](requirements.txt).
- [Computational notebook (public code-only copy)](Packaging_defect_detection.ipynb).
- Archived XAI source: [original Python script](scripts/XAI_Augmentasi_SHAP_LIME_Satu_Blok%20%283%29.py), associated [configuration](config/ARCHIVED_XAI_CONFIG.json), and [source checksums](SOURCE_CHECKSUMS.csv).
- [Audit tables](audit/): verification of saved OOF predictions, archived XAI cases, robustness FN/FP, and matched clean consistency.

## Data and protocol

500 JPG images (250 dented and 250 normal), five packaging brands. Label 0 is normal and 1 is dented. The original image dataset is not publicly released; requests for access may be directed to the corresponding author and are subject to author approval. The raw images are not part of the public repository or release archive. Set the dataset path in each relevant notebook block or script; preserve original relative names, labels, file order and bytes when reproducing an archived run. The evaluation is exploratory at image level because physical packaging-unit identifiers were not recorded. Views of one unit may cross folds; this is not independent-object/brand validation.

Recorded matched protocol: 5 outer stratified folds, 3 inner folds, outer seed 42, four augmentation attempts per training image, 30 PSO candidate evaluations per outer fold. Validation and clean testing use original images. Hyperparameters and scaling are selected within the training partition. See source and manuscript for specifics.

## Run the appropriate stage, not all cells consecutively

Notebook cells are numbered from 1 in the table below (JSON index plus 1), not Colab execution counters.

| Notebook cell(s) | Purpose | Model/output |
|---|---|---|
| 1–6 | dataset inspection, feature baselines and optimizer development, model bundle | DEV-01 |
| 7–13 | exploratory XAI without augmentation | historical, not the XAI reported in current manuscript |
| 14 | archived full fusion without/with augmentation | ARC-01A/B |
| 15 | upload and execute the separate archived augmented XAI source | XAI-01 using ARC-01B |
| 16 | matched three-representation ablation | MAT-01A/B/C |
| 17 | robustness on saved matched models | ROB-01 |
| 18 | diagnostic score comparison | diagnostic only |

The public notebook preserves the original cell source and Google Colab/Drive paths, but all execution outputs and display state have been removed to avoid redistributing source-image displays. Original outputs are retained by the authors and the numerical audit evidence is supplied separately in audit/. Correct the dataset/location variables in a working copy before execution. A retraining run may not yield the archived checkpoint identities. To audit the published results rather than train new models, load the stored model/scaler and original feature cache for the corresponding run, preserving the exact paths and data identities.

For XAI, obtain the original ARC-01B checkpoint files, `manifest_dataset.csv`, `konfigurasi_dan_identitas.json` and `fitur_asli.joblib` for run `7730ea45d2bbf782585b`. Access to the original images is required for image-based XAI and is subject to author approval. Run the original Python script via notebook cell 15, or in a separate Colab runtime using recorded archived versions. If the script prompts for a run directory, select the exact archived ID above, not the matched run; alternatively set its `RUN_DIR` in a local working copy and set `DATASET_DIR`. Do not modify the preserved source file or bypass version/identity checks.

For robustness, use the 15 MAT-01 fold checkpoints, run `6101598814839cfe08c6`, `ablasi_tiga_representasi_v1/protokol.json`, its original feature cache and, subject to author approval, the original images in the matched environment. Run notebook cell 17 with the exact run ID and correct dataset path. It uses a fixed classifier/scaler and no retraining. Verify the folder exists before launching; do not accept fallback to an unrelated run.

Archived XAI does not explain the matched robustness models. The archive documentation should be consulted before interpreting any score or figure.

## Model files and verification

Download the release archive linked above and extract it preserving archive member paths. Compare each model file's SHA-256 to the manifest before using it. Do not load untrusted joblib/pickle files: only load the author's verified artifacts. Source paths in the original scripts may need to be pointed at the extracted run directories; no scientific preprocessing or model changes are needed for this mapping. Dataset identities and feature caches are included in the published archive; access to original images is separate and is subject to author approval.

## Limitations

The audit establishes consistency of predictions from the original checkpoint/feature pairs and clear separation of archived and matched results. It does not establish identical results under arbitrary library versions, independent physical-object validation, or an improvement caused solely by the OpenCV version.
