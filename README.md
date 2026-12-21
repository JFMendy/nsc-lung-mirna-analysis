# Lung Cancer miRNA Expression Analysis

## Project overview

This project investigates microRNA (miRNA) expression patterns in lung cancer samples compared with normal controls using publicly available Gene Expression Omnibus (GEO) data.

The objective is to identify differentially expressed miRNAs, explore their potential as candidate biomarkers, and investigate their biological relevance using reproducible bioinformatics workflows in R.

**Dataset:** GSE61741  
**Platform:** GPL9040  
**Data type:** miRNA microarray expression data

## Project objectives

- Retrieve and organize public GEO expression data.
- Perform data quality control and exploratory data analysis.
- Identify differentially expressed miRNAs.
- Explore potential biomarker candidates.
- Investigate biological pathways and functional associations.
- Evaluate suitable statistical and machine-learning approaches where justified.

## Technologies

- R and RStudio
- Bioconductor
- GEOquery
- limma
- tidyverse
- ggplot2
- renv
- Git and GitHub

## Reproducibility

The project uses `renv` to manage R package dependencies. Analysis scripts and environment configuration are maintained in this repository.

## Scientific note

The GEO metadata currently distinguishes samples using the labels "lung cancer" and "normal". The specific cancer histology will be verified against the original study before assigning an NSCLC-specific classification.

## Project status

The project is under development. Data acquisition and initial quality-control workflows have been established. Further differential expression, biomarker, and functional analyses are planned.
