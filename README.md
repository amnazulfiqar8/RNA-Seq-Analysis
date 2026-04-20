# RNA-Seq-Analysis
# Overview

This project demonstrates the preprocessing of single-cell RNA sequencing (scRNA-seq) data generated using 10x Genomics technology. The workflow was implemented on the Galaxy Platform following the official training tutorial.

The objective of this project is to process raw sequencing data into a clean, filtered gene expression matrix suitable for downstream analysis.

# Objectives
Understand the preprocessing workflow for 10x scRNA-seq data
Perform quality control and filtering
Generate a gene-cell count matrix
Prepare data for downstream analysis (e.g., clustering, visualization)
# Tools & Platform
Galaxy Platform (web-based analysis environment)
RNA STARsolo (alignment and quantification)
Scanpy (conceptual downstream analysis framework)
# Dataset

The dataset used in this tutorial is a publicly available 10x Genomics single-cell RNA-seq dataset provided within the Galaxy training material.

# Workflow Steps
1. Data Upload

Raw FASTQ files were uploaded into the Galaxy workspace using the upload tool.

2. Quality Control

Initial quality assessment of sequencing reads was performed to evaluate read quality and detect potential issues.

3. Reference Genome Preparation

A reference genome and annotation file were selected from Galaxy’s built-in datasets to support read alignment.

4. Read Alignment and Quantification

Reads were aligned to the reference genome using STARsolo, which also generated gene expression counts for each cell.

Outputs generated:

Gene-barcode matrix
Cell metadata
Alignment statistics
5. Filtering and Quality Control

Low-quality cells and genes were filtered based on:

Number of detected genes per cell
Total counts per cell
Mitochondrial gene expression percentage

This step ensures removal of:

Dead or damaged cells
Doublets
Low-quality sequencing artifacts
6. Generation of Expression Matrix

A cleaned and filtered gene expression matrix was generated, which serves as the input for downstream analysis.

# Results
High-quality gene expression matrix obtained
Low-quality cells removed
Dataset ready for downstream analysis such as clustering, dimensionality reduction, and visualization
# Future Work
Perform dimensionality reduction (PCA, UMAP)
Cluster cell populations
Identify marker genes
Visualize cell types using Scanpy
# Reference

Galaxy Training Network Tutorial:
scRNA-seq Preprocessing (10x Genomics)

# Conclusion

This project successfully demonstrates preprocessing of 10x scRNA-seq data using the Galaxy platform. The workflow converts raw sequencing data into a structured and high-quality dataset suitable for biological interpretation and advanced single-cell analysis.
