![Principal Component Analysis — Constrained Optimization and Dimensionality Reduction](figures/project_cover.png)

# Principal Component Analysis as a Constrained Optimization Problem

A mathematical and computational investigation of PCA, from the variance-maximization problem to numerical eigensolvers, dimensionality reduction, image reconstruction and nonlinear extensions.

**Technology stack:** Python · NumPy · scikit-learn · Jupyter Notebook

*The cover illustration is conceptual; the recorded Olivetti Faces experiment results and original plots appear below.*

## Overview

- Derive PCA using Lagrange multipliers and the unit-norm constraint.
- Implement power iteration from scratch and compare it with NumPy's symmetric eigensolver.
- Explore the trade-off between dimensionality and reconstruction quality using the Olivetti Faces dataset.
- Compare linear PCA and RBF-kernel PCA on nonlinear circular data.

## Approach

### Mathematical foundation

For centered data with covariance matrix Σ, the first principal direction solves:

$$
\max_{\mathbf{w}} \; \mathbf{w}^{\mathsf T}\Sigma\mathbf{w}
\quad \text{subject to} \quad \mathbf{w}^{\mathsf T}\mathbf{w}=1.
$$

The first-order stationarity condition gives the eigenvalue equation:

$$
\Sigma\mathbf{w}=\lambda\mathbf{w}.
$$

The maximum is the largest eigenvalue of the covariance matrix. Under the usual spectral-gap and initialization conditions, power iteration approximates the leading eigenvector by repeated matrix-vector multiplication and normalization.

Read the [Lagrangian derivation (PDF)](Lagrangian_Proof.pdf).

### Experiments

| Notebook | Method |
| --- | --- |
| [Power iteration](notebooks/power_iteration.ipynb) | Custom implementation, convergence analysis and validation against NumPy |
| [Face compression](notebooks/face_compressor.ipynb) | PCA, eigenfaces, explained variance and reconstructions at 5–50 components |
| [Kernel PCA](notebooks/Kernel_PCA.ipynb) | Comparison of linear PCA and an RBF-kernel projection on synthetic concentric circles |

## Results

| Experiment | Result |
| --- | --- |
| Symmetric 2 × 2 test matrix | Leading eigenvalue ≈ 4.618034; 42 iterations |
| Synthetic covariance matrix | Leading eigenvalue ≈ 1.284028; 10 iterations |
| Eigenvector comparison | Absolute cosine similarity ≈ 1.0 in both examples |
| Olivetti Faces | 400 grayscale images, 4,096 input features |
| Compression to 50 components | Approximately 87.33% of variance explained in the recorded experiment |

![Power iteration convergence on the covariance matrix](figures/power_iteration_convergence.png)

![Cumulative explained variance for Olivetti Faces](figures/face_explained_variance.png)

![Original circular data compared with linear and kernel PCA](figures/kernel_pca_comparison.png)

## Getting started

Requires Python 3 and the packages in `requirements.txt`.

```bash
git clone https://github.com/petatevik/Principal-Component-Analysis-as-a-Constrained-Optimization-Problem.git
cd Principal-Component-Analysis-as-a-Constrained-Optimization-Problem
python -m pip install -r requirements.txt
jupyter notebook
```

Open any notebook in the `notebooks/` directory and run its cells in sequence. The face-compression experiment downloads Olivetti Faces through scikit-learn on the first run. The power-iteration and circular-data examples use synthetic data. Recorded outputs and plots were extracted from the original notebooks rather than regenerated for this README.

## Repository contents

- [Mathematical proof](Lagrangian_Proof.pdf)
- [Original project archive](PCA%20as%20a%20Constrained%20Optimisation%20Problem.zip), including the original notebooks with outputs, final report and presentation.

## Notes

The notebooks above preserve the original code and explanatory cells, with output cells cleared for easier review. See the original report and slides for project context and contributor credits.
