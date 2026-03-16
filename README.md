# IBM Unsupervised Learning DBSCAN HDBSCAN Clustering

This repository contains the IBM clustering lab notebook comparing DBSCAN and HDBSCAN on museum-location data from Statistics Canada.

## Contents

- `Comparing-DBScan-HDBScan-v1.ipynb`: completed notebook with filled exercise cells
- `requirements.txt`: package versions used in the lab
- `RUNBOOK.md`: quick setup and execution notes
- `LEARNING_SUMMARY.md`: compact summary of the lab
- `CLUSTERING_TRADING_MAPPING.md`: clustering concepts mapped to an ICT/SMC-style trading system
- `EXERCISE_NOTES.md`: short notes on the lab exercises
- `DBSCAN_VS_HDBSCAN.md`: direct comparison of the two clustering approaches
- `notes/`: unit-by-unit notes

## Lab Goal

Compare DBSCAN and HDBSCAN clustering on real geographic data and observe how each model handles cluster density and noise.

## Core Workflow

1. Load the StatCan facilities dataset.
2. Filter the data to museums only.
3. Extract and clean latitude and longitude coordinates.
4. Scale the coordinates appropriately.
5. Fit DBSCAN and inspect the resulting clusters and noise.
6. Fit HDBSCAN and compare how it handles varying density.
7. Plot both results on a Canada basemap.
