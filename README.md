# Interactome-based versus Transcriptomic Representations for Single-cell Classification of Breast Epithelium

**Status:** Code upload in progress.

## Overview

This project presents a computational pipeline for the classification of human breast epithelial cells using single-cell RNA sequencing (scRNA-seq) data and protein–protein interaction (PPI) information.

The main objective is to compare two feature representations for cell type classification:

- **Gene Expression (GE):** Classification based exclusively on transcriptomic features.
- **Gene Expression + Protein–Protein Interactions (GE + PPI):** Classification incorporating interactome-based features derived from gene expression and protein interaction networks.

In addition to evaluating classification performance, the project explores the interpretability of interactome-based representations using SHapley Additive exPlanations (SHAP).

## Aims

- **Generalization:** Does the classifier work on unseen donors and independent datasets?
- **Performance:** Can interactome-based representations compete with gene expression alone?
- **Interpretability:** Does incorporating protein–protein interactions provide additional biological insights?

## Dataset

The study integrates publicly available data from:

- **Nguyen et al. (2018):** Human breast epithelial scRNA-seq data used for model training and donor-level validation.
- **Twigger et al. (2022):** Non-lactating breast epithelial cells used as an independent dataset for external validation.
- **Luck et al. (2020):** Human Reference Interactome (HuRI), used to construct PPI-based features.

Three major epithelial populations are classified:

| Population | Description | Representative markers |
|---|---|---|
| **Basal (B)** | Myoepithelial cells | KRT5, KRT14, ACTA2 |
| **Luminal progenitor (L1)** | Highly proliferative luminal epithelial cells | KIT, SLPI, ALDH1A3 |
| **Mature luminal (L2)** | Hormone-responsive luminal epithelial cells | ESR1, PGR, FOXA1 |

<p align="center">
  <img src="breast_epithelium.png" width="650" alt="Human breast epithelial cell populations">
</p>

<p align="center">
  <em>Figure 1. Schematic representation of human breast epithelial cell populations.</em>
</p>

## Methodology

Two independent classification pipelines were developed using **XGBoost**:

- **Model 1 — GE:** Classification using gene expression features.
- **Model 2 — GE + PPI:** Classification using binary interaction features derived from gene expression and the HuRI interactome.

For the GE + PPI model, an interaction is considered **ON (1)** when both partner genes are expressed and **OFF (0)** otherwise.

Both pipelines include gene filtering, dimensionality reduction using Principal Component Analysis (PCA), batch correction using Harmony, and model interpretation using SHAP.

Classification performance is evaluated using **Accuracy, Matthews Correlation Coefficient (MCC), and Area Under the Receiver Operating Characteristic Curve (AUROC)**.

All preprocessing steps and models were fitted exclusively on training data to prevent data leakage.

## Repository Structure

The repository is organized according to three validation stages:

### Stage 1 — Single Donor

Model development and evaluation using donor 4 from Nguyen et al. (2018), with a 25% held-out test set and 5-fold cross-validation.

### Stage 2 — Held-Out Donors

Leave-one-donor-out validation using donors 4–7 from Nguyen et al. (2018). Models are trained on three donors and evaluated on the remaining donor.

### Stage 3 — External Cohort

Models are trained using four donors from Nguyen et al. (2018) and evaluated on non-lactating breast epithelial cells from Twigger et al. (2022).

Each stage compares the GE and GE + PPI representations.

## Usage

The analysis scripts contain file paths corresponding to the original computational environment.

To reproduce the analyses:

1. Obtain the datasets described in the Dataset section.
2. Update the input and output file paths in the scripts to match your local environment.
3. Install the Python and R dependencies required by the corresponding scripts and notebooks.
4. Execute the analyses following the three validation stages described above.

## References

1. Nguyen, Q.H. et al. (2018). *Nature Communications*, 9, 2028. https://doi.org/10.1038/s41467-018-04334-1
2. Twigger, A.J. et al. (2022). *Nature Communications*, 13, 562. https://doi.org/10.1038/s41467-021-27895-0
3. Luck, K. et al. (2020). *Nature*, 580, 402–408. https://doi.org/10.1038/s41586-020-2188-x
