# Recorded experiment environments

The versions below are recorded in the original run identity files and archived XAI configuration. They are observations, not a claim that every package build is available via pip.

| Component | Archived augmentation (ARC-01) | Matched ablation/robustness (MAT-01) |
|---|---|---|
| Python | 3.13.18 | 3.13.18 |
| NumPy | 2.1.3 | 2.1.3 |
| pandas | 2.2.3 | 2.2.3 |
| OpenCV (cv2.__version__) | 5.0.0 | 4.14.0 |
| scikit-learn | 1.6.1 | 1.6.1 |
| scikit-image | 0.25.2 | 0.25.2 |
| Albumentations | 2.0.8 | 2.0.8 |
| joblib | 1.6.0 | 1.6.0 |

Archived XAI additionally recorded SciPy 1.16.3 and LIME 0.2.0.1; NumPy, scikit-learn, scikit-image and OpenCV agree with ARC-01.

The exact package versions for matplotlib and scikit-optimize were not captured in these run identities. The specific OpenCV package/distribution/build identifiers are also unavailable from these JSON files; the table reports the imported cv2 version, not guessed PyPI versions. `requirements.txt` lists common recorded dependencies and other imports; the SciPy and LIME pins come from the XAI environment only. It is not an independent reproduction certificate. Use distinct runtimes for archived XAI and matched robustness. The original scripts check environment versions and should not have those checks bypassed.

The development bundle DEV-01 predates ARC-01; do not infer its exact environment from ARC-01. The matching dataset identities and differing OpenCV environment establish provenance; they do not by themselves isolate OpenCV as the causal source of the different accuracies.
