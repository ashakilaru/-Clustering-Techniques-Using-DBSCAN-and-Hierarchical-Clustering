# Lab 5: Clustering Techniques Using DBSCAN and Hierarchical Clustering

This repository contains the Jupyter Notebook for Lab 5, which explores clustering on the Wine dataset using hierarchical clustering and DBSCAN.

## Purpose
The goal of this lab was to apply two core clustering methods, compare their behavior on the same standardized dataset, and interpret the resulting visualizations and evaluation metrics.

## Key Insights
- Hierarchical clustering with Ward linkage provides an interpretable dendrogram and a clear nested structure of how samples group together.
- DBSCAN is very sensitive to the choice of `eps` and `min_samples`; different parameter combinations change the number of clusters and the amount of noise detected.
- The notebook shows how clustering quality can be examined using dimensionality reduction, scatter plots, and metrics such as silhouette score, homogeneity, and completeness.

## Challenges and Decisions
The main challenge was tuning the DBSCAN parameters to find a configuration that produced meaningful clusters without excessive noise. The notebook also standardizes the features before clustering so that distance-based methods are applied fairly across variables.
