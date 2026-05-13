# PCA Analysis of Breast Cancer Gene Expression Data (GSE5325)

## 1. Objective

The objective of this project was to analyze breast cancer gene expression data using Principal Component Analysis (PCA) and reproduce the characteristic separation pattern shown in Figure 1 of the referenced Nature breast cancer primer.

The specific goals were:

- Extract expression values of **GATA3** and **XBP1** for all patient samples
- Visualize the relationship between these genes for ER+ and ER− breast cancer samples
- Apply PCA to identify dominant directions of variation
- Project the samples onto the first principal component (PC1)
- Reproduce the clustering pattern reported in the original study

---

## 2. Dataset Description

The dataset used in this project is **GSE5325**, obtained from the Gene Expression Omnibus (GEO).

Three files were provided:

### class.tsv
Contains the class labels for all patient samples:

- **1 → ER+ (Estrogen Receptor Positive)**
- **0 → ER− (Estrogen Receptor Negative)**

Sample distribution:

| Class | Count |
|------|------:|
| ER+  | 45 |
| ER−  | 60 |
| Total | 105 |

---

### filtered.tsv.gz
Contains the gene expression matrix.

Structure:

- Rows → patient samples
- Columns → gene probe IDs

Matrix size:

**105 × 16174**

---

### columns.tsv.gz
Contains mapping between probe IDs and gene names.

Relevant mappings:

| Gene | Probe ID |
|------|---------:|
| GATA3 | 4359 |
| XBP1  | 4404 |

---

## 3. Methodology

### Step 1: Data Loading

The class labels, gene expression matrix, and probe-to-gene mapping were loaded into memory using pandas.

The expression matrix consisted of 105 patient samples with expression values for 16,174 genes.

---

### Step 2: Gene Selection

From the full expression matrix, the expression values corresponding to the required genes were extracted:

- **GATA3**
- **XBP1**

This produced a 2-dimensional dataset where each patient sample was represented as:

\[
(GATA3,\ XBP1)
\]

---

### Step 3: Scatter Plot Visualization

A scatter plot was generated to visualize the relationship between GATA3 and XBP1 expression.

Plot configuration:

- X-axis → GATA3 expression
- Y-axis → XBP1 expression
- Black points → ER− samples
- Red points → ER+ samples

This visualization helps determine whether the two classes show visible clustering.

---

### Step 4: Principal Component Analysis (PCA)

PCA was performed on the 2-dimensional gene expression dataset.

The process included:

#### 4.1 Mean Centering

The data was centered by subtracting the mean expression vector:

\[
X_{centered} = X - \mu
\]

This ensures PCA captures variance around the center.

---

#### 4.2 Covariance Matrix Calculation

The covariance matrix was computed:

\[
C = \text{Cov}(X)
\]

Result:

\[
\begin{bmatrix}
2.0587 & 1.0972 \\
1.0972 & 1.8837
\end{bmatrix}
\]

Interpretation:

The positive covariance indicates that GATA3 and XBP1 tend to increase together.

---

#### 4.3 Eigendecomposition

The covariance matrix was decomposed into eigenvalues and eigenvectors.

Principal component directions obtained:

**PC1:**

\[
[-0.7347,\ -0.6784]
\]

**PC2:**

\[
[0.6784,\ -0.7347]
\]

These vectors are orthogonal, as expected in PCA.

---

#### 4.4 Variance Explained

The variance captured by each principal component was:

| Component | Variance Explained |
|---------|-------------------:|
| PC1 | 77.92% |
| PC2 | 22.08% |

Interpretation:

Most variation in the dataset is captured by PC1.

---

### Step 5: Projection onto PC1

Each sample was projected onto the first principal component using:

\[
X_{proj} = X \cdot PC1
\]

This reduced the 2D data into a 1D representation while preserving maximum variance.

---

## 4. Results

### Figure A: GATA3 vs XBP1 Expression

The scatter plot showed a clear difference between ER+ and ER− samples.

Observations:

- ER+ samples formed a relatively compact cluster
- ER− samples were more broadly distributed
- Higher GATA3 and XBP1 expression was associated with ER+ samples

This indicates that these biomarkers contain discriminatory information.

---

### Figure B: PCA Direction Visualization

The principal component directions were overlaid on the scatter plot.

Observations:

- PC1 aligned with the dominant direction of data spread
- PC2 captured orthogonal residual variation
- The PCA directions matched the expected geometry

This confirms correct PCA implementation.

---

### Figure C: Projection onto PC1

After projecting samples onto PC1:

- ER+ samples clustered within a narrower region
- ER− samples occupied a broader range
- Class separation became more apparent in one dimension

This demonstrates that PCA successfully captured biologically meaningful variation.

---

## 5. Interpretation

The analysis shows that GATA3 and XBP1 expression patterns differ between ER+ and ER− breast cancer samples.

Since PCA is an unsupervised method, it does not use class labels during computation.

The observed separation means that the underlying statistical structure in the gene expression data naturally reflects biological subtype differences.

In this case:

- **GATA3** is associated with luminal breast cancer biology
- **XBP1** is linked to estrogen receptor signaling

Therefore, PCA identifies this coordinated variation as the dominant component.

---

## 6. Comparison with Original Paper

The reproduced plots show patterns similar to the published figure.

Expected differences include:

- axis scaling differences
- normalization differences
- preprocessing variations
- slight changes in projection orientation (sign ambiguity in eigenvectors)

However, the important biological pattern was successfully reproduced:

- ER+ clustering
- ER− dispersion
- separation along PC1

---

## 7. Conclusion

This project successfully applied PCA to breast cancer gene expression data from GSE5325.

Key outcomes:

- Correct extraction of GATA3 and XBP1 expression
- Successful visualization of ER+ and ER− separation
- Accurate PCA implementation
- PC1 captured 77.92% of total variance
- Projection onto PC1 revealed meaningful class separation

This demonstrates how dimensionality reduction can reveal biologically relevant structure in gene expression datasets.

![alt text](image.png)