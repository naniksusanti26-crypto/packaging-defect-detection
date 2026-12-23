# Packaging Defect Detection using Computer Vision, Optimized SVM, and XAI

This repository contains the implementation of a computer vision, machine learning, and Explainable AI (XAI) pipeline for detecting and interpreting defects (such as dents) in packaging images.

## Dataset Structure

The dataset consists of **500 packaging images** balanced across two classes (`250 defect` and `250 non defect`). To run the notebook, organize your dataset directory as follows:

```text
dataset/
├── defect/
│   └── *.jpg
└── non defect/
    └── *.jpg
```

*(Note: Due to file size constraints, the image dataset is not included in this repository. Update the `DATASET_PATH` variable in the first code cell to point to your local or Google Drive dataset directory).*

## Methodology

The experimental pipeline in `Packaging_defect_detection.ipynb` is organized into four main stages:

1. **Dataset Inspection:** Validates class distribution, image formats, original resolutions, readability, and byte-level duplicate detection.
2. **Feature Extraction & Baseline Evaluation (Experiment 1 & 1B):**
   * Extracts **Geometry** (6 features: area, perimeter, major axis length, extent, solidity, convexity), **Deformation** (3 features: maximum curvature, peak-to-valley difference, concave-convex ratio), **HOG** (900 features), and **Sobel-HOG** (900 features).
   * Evaluates 8 feature combinations using an RBF-kernel **Support Vector Machine (SVM)** with 5-fold Stratified Cross-Validation and Nested Cross-Validation (`StandardScaler` fitted strictly within training folds).
3. **Hyperparameter Optimization Comparison (Experiment 2):**
   * Compares default SVM against **Grid Search**, **Bayesian Optimization (BO)**, and **Particle Swarm Optimization (PSO)** under an identical 30-candidate evaluation budget using 5x3 Nested Cross-Validation.
4. **Explainable AI (XAI) Analysis:**
   * Applies **SHAP (SHapley Additive exPlanations)** and **LIME (Local Interpretable Model-agnostic Explanations)** to interpret feature contributions and decision boundaries for both global and local predictions.

## Requirements

* Python 3.x
* `numpy`, `pandas`, `matplotlib`
* `opencv-python` (`cv2`)
* `scikit-image`
* `scikit-learn`
* `scikit-optimize` (`skopt`)
* `shap`, `lime`

## Usage

1. Click the **Open in Colab** badge at the top of `Packaging_defect_detection.ipynb`, or clone this repository locally.
2. Set `DATASET_PATH` in the first cell to the path containing your `defect` and `non defect` image folders.
3. Run the cells sequentially.
