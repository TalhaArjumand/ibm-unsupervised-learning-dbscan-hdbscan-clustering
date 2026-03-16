# Runbook

## Create a virtual environment

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Launch the notebook

```bash
jupyter notebook
```

Open `Comparing-DBScan-HDBScan-v1.ipynb` and run the notebook from top to bottom.

## Expected Workflow

- load the StatCan facilities dataset
- filter to museums
- clean coordinate fields
- run DBSCAN
- run HDBSCAN
- compare cluster counts, noise points, and spatial coherence
