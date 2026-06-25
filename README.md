Principal Component Analysis (PCA) is a fundamental technique for dimensionality
reduction, data representation, and compression. In this project, PCA
is studied not only as a linear algebra method, but as a constrained optimisation
problem in which one seeks the direction that maximizes variance under a unit-norm
constraint. This formulation leads directly to the eigenvalue equation
for the covariance matrix, showing that principal components are eigenvectors and that
the first principal component corresponds to the largest eigenvalue.
The present part of the report develops the mathematical and algorithmic foundation
of the project. First, PCA is formulated as a constrained
optimisation problem. Then the Lagrangian method is used to derive
the eigenvector equation. Finally, the dominant eigenvector is computed
numerically using the power iteration algorithm implemented from scratch and
validated against NumPy’s eigendecomposition. These results establish
the theoretical and computational basis for the later experimental sections of the
project.
