# Predicting Flight Arrival Delays Before Departure

## Dependencies

Use Python 3.11 or 3.12 in a fresh environment. From the repository root, run

```bash
python -m pip install jupyter scikit-learn==1.6.1 pandas==2.2.3 numpy==2.4.6 kagglehub pyarrow matplotlib seaborn threadpoolctl
```

## Data

`setup.ipynb` downloads [2025 U.S. flight records from Kaggle](https://www.kaggle.com/datasets/a7madmostafa/us-flight-delays-2025-bts-on-time-performance) into `raw/` and saves cleaned data in `processed/`.

## Reproduce the paper

Run these commands locally in order with the default notebook settings.

```bash
jupyter nbconvert --to notebook --execute --ExecutePreprocessor.timeout=-1 setup.ipynb
jupyter nbconvert --to notebook --execute --ExecutePreprocessor.timeout=-1 experiments_70_15_15.ipynb
```

The second notebook creates the monthly 70/15/15 split if missing and saves the tables, figures, and `summary.json` in `results_monthly_70_15_15/`. The other notebooks are optional.

## File responsibilities

| Notebook | Team members |
| --- | --- |
| `setup.ipynb` | Bruno Cassani, Max Zhang, Martin Jang |
| `experiments_70_15_15.ipynb` | Bruno Cassani |
| `Experiments.ipynb` | Bruno Cassani, Max Zhang, Jack Whalen |
| `Data_Visualizations.ipynb` | Martin Jang, Bruno Cassani |
| `LogisticRegression_v2.ipynb` | Jack Whalen, Bruno Cassani |
| `DecisionTree_NeuralNet.ipynb` | Max Zhang |
