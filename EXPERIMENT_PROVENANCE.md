# Experiment provenance — Paperboard dent classification

Manuscript: *Feature Fusion, Robustness, And XAI Auditing for Paperboard Dent Classification*.

## Separation of experiments

| ID | Run ID | Scope | Manuscript |
|---|---|---|---|
| DEV-01 | 20261028_104514_088534 | archived exploratory feature and optimizer comparisons, a single serialized bundle | Section 3.1, Tables 3–4 |
| ARC-01A | 7730ea45d2bbf782585b | full fusion (909), no augmentation, five outer-fold model–scaler pairs | Section 3.2, Table 5 |
| ARC-01B | 7730ea45d2bbf782585b | full fusion (909), augmentation, five outer-fold model–scaler pairs | Section 3.2, Table 5 |
| XAI-01 | ca62b514adb6dc73 | exact grouped Shapley, grouped/image LIME and sampling stability; uses ARC-01B only | Sections 3.3–3.4, Tables 6–7, Figures 2–5 |
| MAT-01A | 6101598814839cfe08c6 | matched augmented Sobel-HOG (900) | Section 3.5, Table 8 |
| MAT-01B | 6101598814839cfe08c6 | matched augmented Sobel-HOG + geometry (906) | Section 3.5, Table 8 |
| MAT-01C | 6101598814839cfe08c6 | matched augmented full fusion (909) | Section 3.5, Table 8 |
| ROB-01 | 6101598814839cfe08c6 / uji_ketahanan_v2_audit | fixed-model synthetic robustness, uses MAT-01A–C only | Section 3.6, Table 9 |

The group IDs above are documentation labels. The run IDs are original identifiers. `CHECKPOINT_MANIFEST.csv` lists 26 entries (one development bundle and 25 fold-specific checkpoints); it does not imply that DEV-01 contains a single SVM. The manifest records SHA-256 hashes from the original files, not retrained models. The archive members are available in [GitHub Release v1.0.0](https://github.com/naniksusanti26-crypto/packaging-defect-detection/releases/tag/v1.0.0), asset [packaging_defect_checkpoints.zip](https://github.com/naniksusanti26-crypto/packaging-defect-detection/releases/download/v1.0.0/packaging_defect_checkpoints.zip). The release asset SHA-256 (`eb7941ea7eff43ec4478767db13cd5d27faa09b0f850a66ebe296d6ff88cd574`) matches the locally verified archive. All 26 checkpoint hashes match the manifest; the original image files are not included.

## Reconciliation of OOF errors

| Experiment | TP | TN | FN | FP | Accuracy (%) |
|---|---:|---:|---:|---:|---:|
| ARC-01A | 212 | 235 | 38 | 15 | 89.40 |
| ARC-01B | 225 | 231 | 25 | 19 | 91.20 |
| MAT-01A | 225 | 231 | 25 | 19 | 91.20 |
| MAT-01B | 225 | 232 | 25 | 18 | 91.40 |
| MAT-01C | 222 | 233 | 28 | 17 | 91.00 |

OOF counts cover 500 images (250 dented, 250 normal). The author-side audit loaded all 25 original fold-specific checkpoint/model–scaler pairs, computed predictions with the corresponding stored feature matrix, and recovered all OOF predictions exactly; maximum absolute decision-score differences were zero in that audit. The outer test indices were identical. No retraining or raw-image re-extraction was performed for that particular verification. The two run identities have identical ordered dataset entries, including image SHA-256 and class labels. Their recorded configurations differ only in OpenCV version (5.0.0 vs 4.14.0). That finding does not causally attribute the 0.20 percentage-point accuracy difference to OpenCV.

## XAI case mapping and source verification

| Archived case | Outer fold | Dataset manifest index | Archived decision score | MAT-01C case | MAT-01C decision score |
|---|---:|---:|---:|---|---:|
| TP | 5 | 113 | +0.161309 | FN | -0.090211 |
| TN | 5 | 262 | -1.427355 | TN | -1.375172 |
| FN | 1 | 151 | -0.310241 | FN | -0.298833 |
| FP | 1 | 264 | +0.029192 | TN | -0.034326 |

Signs are decision scores, not probabilities. The two category changes demonstrate why archived XAI cannot be attributed to the matched model. The original script `scripts/XAI_Augmentasi_SHAP_LIME_Satu_Blok (3).py` has file SHA-256 `1a06482f8479d7ce1dbb0df742c7c56869fa0c0aa5fc8b4c9fe9a62c7f8837b2`. Its internal XAI source hash is `eec78e6dd390430699abeb51dc14ef03df35183fdbda1af826a5cc656913d25c` (distinct from the whole-script file hash). The five model hashes in `config/ARCHIVED_XAI_CONFIG.json` match ARC-01B in the checkpoint manifest, and hashing the original XAI configuration reproduces XAI ID `ca62b514adb6dc73`.

The archived grouped Shapley attribution describes 20 selected OOF cases using 8 training-background images per case and 10 feature groups. Image-level LIME and five-seed stability use four cases. These observations are exploratory and not causal evidence for matched-model robustness.

## Robustness consistency

The clean robustness OOF predictions were compared by representation, fold and dataset index with stored matched checkpoints. All 15 combinations agreed on every class prediction. The maximum absolute decision-score difference was 1.246260e-5. Earlier diagnostic re-extraction (~0.00117) remains separately documented in the manuscript; bitwise cross-environment score identity is not claimed.

| Representation | Clean FN | Clean FP | Blur sigma 1.5 FN | Blur sigma 1.5 FP |
|---|---:|---:|---:|---:|
| MAT-01A | 25 | 19 | 51 | 9 |
| MAT-01B | 25 | 18 | 51 | 9 |
| MAT-01C | 28 | 17 | 48 | 8 |

The robustness run evaluated clean plus seven separate synthetic conditions and did not retrain/tune the models. See the CSVs in `audit/` and the source notebook. The audit is not external validation, object-level generalization, or a claim of a fully reproduced end-to-end training run. See the manuscript's dataset limitation and data availability statements.
