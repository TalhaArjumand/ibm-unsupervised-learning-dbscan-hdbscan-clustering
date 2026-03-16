# DBSCAN vs HDBSCAN

## DBSCAN

- fixed density threshold
- can identify noise cleanly
- may merge regions when valid clusters have different densities

## HDBSCAN

- handles varying density better
- tends to recover more stable clusters
- usually more useful when the dataset has both dense and sparse valid regions

## Practical Use

DBSCAN is good for simpler density-based exploration. HDBSCAN is often the better choice when the structure of the data changes across the feature space.
