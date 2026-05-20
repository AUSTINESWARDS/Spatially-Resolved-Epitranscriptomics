
# Spatially Resolved Epitranscriptomics of Stress: A Mouse Brain Landscape

## Project Overview

This repository presents a computational framework for investigating
**A-to-I RNA editing landscapes** in the mouse brain under chronic
stress conditions. By integrating high-resolution **spatial
transcriptomics** with epitranscriptomic analysis, this project
characterizes the spatial distribution of RNA editing events and
identifies stress-responsive molecular signatures across distinct
anatomical brain regions.

The study focuses on how chronic stress may reshape post-transcriptional
regulation in the mouse brain. In particular, it examines whether A-to-I
RNA editing changes occur uniformly across the brain or show
region-specific patterns linked to different neuroanatomical domains.

## Key Scientific Objectives

- **Spatial Segmentation**: Apply `spCLUE` and the `Leiden` algorithm to
  partition mouse brain tissue into transcriptionally and anatomically
  meaningful spatial domains.
- **Epitranscriptomic Quantification**: Construct high-dimensional
  matrices of edited Inosine/Guanosine (G) and unedited Adenosine (A)
  counts for candidate A-to-I RNA editing sites.
- **Differential Editing Analysis**: Use a Generalized Linear Model
  (GLM) framework through `DESeq2` to identify stress-induced editing
  changes while controlling for underlying gene expression shifts.
- **Spatial Interpretation**: Map stress-responsive editing sites back
  to anatomical domains and chromosomal locations to explore
  region-specific vulnerability.

------------------------------------------------------------------------

## Repository Structure

``` text
├── data/                               # Structured data repository
│   ├── raw/                            # Original Visium feature-barcode matrices and spatial metadata
│   └── processed/                      # Processed files, including clustered AnnData and filtered sites
│
├── results/                            # Curated output files
│   ├── DESeq2_Results/                 # Differential editing statistics per cluster
│   └── Plots/                          # Publication-quality visualizations
│
├── scripts/                            # Computational workflow
│   ├── 1.1_spCLUE_leiden.ipynb         # Spatial domain identification and quality control
│   ├── 1.2_matrix_1.ipynb              # G/A pseudo-allele count matrix construction
│   ├── 1.3_filter1.ipynb               # Quality filtering based on coverage and replicate thresholds
│   ├── 1.4_DESeq2_input.ipynb          # Matrix restructuring for statistical modelling
│   ├── 2.1_DESeq2_CwithS.r             # Core differential editing test using interaction Wald test
│   ├── 2.2_Volcano_Plot.ipynb          # Volcano plot visualization of significant editing sites
│   ├── 2.3_Significant_Filter.ipynb    # Prioritization of high-confidence differential sites
│   └── 2.4_after_DESeq2_barplot.ipynb  # Comparative cluster-level statistics
│
├── environment.yml                     # Conda environment specification
├── AI_Declaration.md                   # Declaration of AI-assisted development
└── README.md                           # Project documentation
```

------------------------------------------------------------------------

## Getting Started

### 1. System Requirements

This pipeline uses a hybrid computational environment combining **Python
3.8+** and **R 4.1+**. The main Python-based analyses are used for
spatial transcriptomic processing, matrix construction, filtering, and
visualization, while the R-based component is used for statistical
modelling through `DESeq2`.

### 2. Installation

To reproduce the computational environment, clone the repository and
create the Conda environment using the provided `environment.yml` file.

``` bash
# Clone the repository
git clone https://github.com/XiahanHua/Spatial-Epitranscriptomics-Stress.git

# Enter the project directory
cd Spatial-Epitranscriptomics-Stress

# Create the Conda environment
conda env create -f environment.yml

# Activate the environment
conda activate sp_epitranscriptomics_env
```

------------------------------------------------------------------------

## Workflow Overview

The computational workflow is organized into two main stages.

### Stage 1: Spatial Domain Construction and Matrix Preparation

The first stage focuses on defining anatomical spatial domains and
preparing allele count matrices for downstream statistical analysis.

1.  `1.1_spCLUE_leiden.ipynb`  
    Performs unsupervised spatial domain segmentation using spCLUE and
    the Leiden algorithm.

2.  `1.2_matrix_1.ipynb`  
    Extracts edited G and unedited A counts from candidate A-to-I RNA
    editing sites.

3.  `1.3_filter1.ipynb`  
    Applies strict quality control filtering to remove low-coverage and
    low-confidence editing sites.

4.  `1.4_DESeq2_input.ipynb`  
    Converts filtered allele count matrices into a format suitable for
    DESeq2-based statistical modelling.

### Stage 2: Differential Editing Analysis and Visualization

The second stage identifies stress-responsive RNA editing events and
visualizes their spatial and statistical patterns.

1.  `2.1_DESeq2_CwithS.r`  
    Implements a Negative Binomial Generalized Linear Model to test the
    interaction between experimental condition and nucleotide type.

2.  `2.2_Volcano_Plot.ipynb`  
    Generates volcano plots to visualize significant differential RNA
    editing events.

3.  `2.3_Significant_Filter.ipynb`  
    Filters and prioritizes high-confidence stress-responsive editing
    sites.

4.  `2.4_after_DESeq2_barplot.ipynb`  
    Produces comparative bar plots summarizing differential editing
    patterns across spatial domains.

------------------------------------------------------------------------

## Statistical Framework

A major challenge in RNA editing analysis is distinguishing true editing
changes from changes caused by overall gene expression differences. To
address this issue, this project applies a Generalized Linear Model
based on the Negative Binomial distribution.

The model tests whether the ratio between edited and unedited alleles
changes significantly under stress conditions:

``` text
Count ~ Condition + Type + Condition:Type
```

In this design:

- `Condition` represents the experimental group, such as stress or
  control.
- `Type` represents the nucleotide state, including edited G and
  unedited A.
- `Condition:Type` is the interaction term used to identify true
  differential RNA editing events.

This interaction-based design helps separate biochemical editing changes
from simple transcriptional abundance changes.

------------------------------------------------------------------------

## Reproducibility and Documentation

This project follows reproducible research principles to ensure that the
analytical process can be inspected, validated, and repeated.

- **Version-controlled workflow**: Scripts are organized according to
  execution order, from spatial segmentation to differential editing
  analysis.
- **Environment specification**: The `environment.yml` file records the
  computational dependencies required to reproduce the analysis.
- **Intermediate files**: Processed data files are provided where
  appropriate to support modular validation without requiring users to
  rerun the entire upstream pipeline.
- **Code documentation**: Analytical scripts include comments explaining
  both technical operations and biological reasoning behind parameter
  choices.
- **AI declaration**: The `AI_Declaration.md` file documents the use of
  AI-assisted support during project development and writing.

------------------------------------------------------------------------

## Expected Outputs

The pipeline generates several types of outputs:

- Spatial domain clustering results
- Filtered A-to-I RNA editing site matrices
- DESeq2 differential editing results
- Volcano plots showing significant editing changes
- Bar plots comparing stress-responsive editing sites across brain
  regions
- Summary files for high-confidence differential editing loci

------------------------------------------------------------------------

## Project Metadata

- **Author**: Xiahan Hua
- **Project**: BIO319 Computational Artifact
- **Institution**: School of Advanced Technology, Xi’an
  Jiaotong-Liverpool University
- **Research Area**: Spatial Transcriptomics, Epitranscriptomics, RNA
  Editing, Bioinformatics
- **Main Technologies**: 10x Genomics Visium, spCLUE, Leiden clustering,
  DESeq2, Python, R

------------------------------------------------------------------------

## Keywords

Spatial Transcriptomics; Epitranscriptomics; A-to-I RNA Editing; Chronic
Stress; Mouse Brain; ADAR; DESeq2; Generalized Linear Model;
Bioinformatics
