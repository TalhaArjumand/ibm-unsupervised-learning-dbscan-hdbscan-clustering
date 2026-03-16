# Clustering Trading Mapping

Density-based clustering is useful in trading as a research layer rather than a direct entry model.

## Strong Use Cases

- detect unusual market states
- discover recurring setup families
- identify low-density outlier setups
- create cluster or regime features for later supervised models

## Why HDBSCAN Is Interesting

Markets often have uneven density in feature space. HDBSCAN can preserve valid sparse structure better than fixed-density DBSCAN.

## Practical Recommendation

Use clustering to understand your setup space and market regimes, then feed those insights into supervised models later.
