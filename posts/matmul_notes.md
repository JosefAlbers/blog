# Linear Algebra for RNNs & Rep Learning

## 1. Gram Matrix

Assume Data Matrix $X$ has shape $(d_{features}, n_{samples})$.

- Feature Covariance ($XX^T$): Shape $(d \times d)$.
    - Measures correlation between channels/features.
    - Used for Whitening (decorrelating features) and measuring feature redundancy.

- Sample Gram Matrix ($X^T X$): Shape $(n \times n)$.
    - Measures similarity between data points/tokens.
    - Uncentered: Measures Cosine Similarity (roughly). Angle relative to origin.
    - Centered ($H X^T X H$): Measures Variance/Covariance relative to the group mean.
    - Trace: $Trace(G_X \cdot G_Y)$ is the HSIC (Hilbert-Schmidt Independence Criterion) score, the core of CKA.

## 2. Whitening (Normalization)

Making the covariance matrix Identity ($I$) so all features have unit variance and 0 correlation.

- Cholesky ($LL^T = \Sigma$): $L^{-1}X$. "Square root" of covariance. Faster, numerically stable, triangular matrix.

- Eigendecomposition ($U \Lambda U^T = \Sigma$): $U \Lambda^{-1/2} U^T X$. Slower, but rotationally invariant (PCA-whitening).

## 3. Projections & The "Refusal" Direction

Using outer products to manipulate subspaces (e.g., representation engineering). Assume $r$ is a unit vector ($||r|| = 1$) representing a "direction" (e.g., a concept).

- The Projector ($P = rr^T$):
    - A rank-1 matrix.
    - $(rr^T)x$: Projects vector $x$ onto the line $r$.

- The Refusal Component ($rr^T W$):
    - Projecting the weights onto direction $r$.
    - Calculating how much of the output of $W$ lies in the direction of $r$.

- Orthogonal Projection ($I - rr^T$):
    - Removes the component of $r$ from a vector/matrix.
    - Used to "ablate" or erase specific directions from a model's representation space.

## 4. RNN Memory Updates: Hebbian vs. Delta Rule

Assume State $S$ is $(d_{out} \times d_{in})$, Key $k$ is $(d_{in} \times 1)$, Value $v$ is $(d_{out} \times 1)$.

### A. Hebbian Learning ("The Leaky Bucket")

- Formula: $S_t = \alpha S_{t-1} + v_t k_t^T$

- Mechanism: Pure Addition.
    - "Cells that fire together, wire together."
    - Accumulates correlations.Problem: Interference. If $k$ was previously associated with $v_{old}$, adding $v_{new}k^T$ results in a superposition ($v_{old} + v_{new}$). It cannot "overwrite".

### B. Delta Rule ("The Eraser")

- Formula: $S_t = S_{t-1} - \beta (S_{t-1} k_t - v_t) k_t^T$

- Rearranged (Geometric Form): $$S_t = S_{t-1} \underbrace{(I - \beta k_t k_t^T)}_{\text{Erasure}} + \underbrace{\beta v_t k_t^T}_{\text{Write}}$$

- Mechanism: Subtraction + Addition.
    - Minimizes error between actual output ($S k$) and target ($v$).

- Benefit: Overwriting. The term $(I - \beta k k^T)$ projects the state orthogonal to $k$, effectively erasing the old value associated with $k$ before writing the new one.

## 5. The Geometry of Forgetting (Householder)

- Householder Matrix: $H = I - 2uu^T$
    - Geometric Meaning: Refelects a vector across the plane perpendicular to $u$.
    - Preserves norm (energy), making it orthogonal.

- Generalized Forgetting: $M = I - \beta k k^T$
    - If $\beta = 1$: Projection. Completely flattens (erases) the dimension $k$.
    - If $\beta = 2$: Reflection. Mirrors the state (Householder).
    - If $\beta$ is small: Rotation/Decay. Gently rotates the state away from $k$.

## 6. Matrix Order of Operations

| Term | Order | Domain | Meaning |
| ---- | ----- | ------- | --- |
| $S (k k^T)$ | Rt Mult | Inp Space | Filters/updates the **Keys**. Finds columns in $S$ that react to $k$. Used in Delta Rule to erase specific memories. |
| $(k k^T) S$ | Lt Mult | Out Space | Filters/updates the **Values**. Projects all outputs of $S$ onto vector $k$. Usually incorrect for memory updates. |

## 7. Cheatsheet

- $XX^T$: Covariance (Features).
- $X^T X$: Gram/Kernel (Samples).
- $S + vk^T$: Hebbian (Add/Superposition).
- $S(I - kk^T) + vk^T$: Delta (Erase/Overwrite).
- Right Mult ($S A$): Acts on Columns (Input).
- Left Mult ($A S$): Acts on Rows (Output).
