# PCA on Breast Cancer Gene Expression Data (GSE5325)

## Overview

This project performs Principal Component Analysis (PCA) on breast cancer gene expression data from the GEO dataset **GSE5325** to reproduce the key visual patterns from Figure 1 of the referenced Nature Primer.

Breast cancer subtypes are commonly classified using biomarkers such as estrogen receptor (ER) status. This analysis demonstrates how gene expression data can computationally separate ER-positive and ER-negative tumor samples.

The project reproduces:

- **Figure 1a:** Scatter plot of XBP1 vs GATA3 gene expression
- **Figure 1b:** PCA principal directions overlaid on the scatter plot
- **Figure 1c:** Projection of samples onto the first principal component (PC1)

---

## Dataset

Source: Gene Expression Omnibus (GEO)

**Dataset ID:** GSE5325

Files used:

```text
data/class.tsv
data/filtered.tsv.gz
data/columns.tsv.gz
