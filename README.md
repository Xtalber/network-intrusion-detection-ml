# Network Intrusion Detection

Cybersecurity network intrusion detection on KDD Cup 99 traffic records using multi-model classification.

## Project Architecture

```text
network-intrusion-detection-ml/
├── data/
│   └── README.md
├── models/
├── notebooks/
│   └── analysis.ipynb
├── reports/
│   ├── figures/
│   └── metrics.json
├── src/
│   ├── __init__.py
│   ├── data_loader.py
│   ├── eda.py
│   ├── preprocessing.py
│   ├── train.py
│   └── main.py
├── tests/
│   └── test_pipeline.py
├── .gitignore
├── requirements.txt
└── README.md
```

## Dataset & Download Instructions

- **Dataset:** KDD Cup 1999 Network Intrusion Dataset
- **Source:** scikit-learn `fetch_kddcup99(subset='SA', percent10=True)`

The dataset is fetched and cached automatically under `data/raw/` when executing `python -m src.main`. See [data/README.md](data/README.md) for details.

## Exploratory Data Analysis

- **N Rows:** `100655`
- **N Cols:** `42`
- **N Classes:** `2`
- **Missing Values:** `0`
- **Class Distribution:** `{'0': 97278, '1': 3377}`

## Model Training & Actual Performance Metrics

- **Selected Best Model:** `HistGradientBoosting`

| Model | accuracy | precision | recall | f1 | roc_auc |
|---|---:|---:|---:|---:|---:|
| LogisticRegression | 0.9995 | 0.997 | 0.9881 | 0.9926 | 0.9998 |
| RandomForest | 0.9999 | 1.0 | 0.9956 | 0.9978 | 1.0 |
| HistGradientBoosting | 0.9999 | 1.0 | 0.997 | 0.9985 | 1.0 |

## Visualizations

### Confusion Matrix
![confusion_matrix](reports/figures/confusion_matrix.png)

### Eda Class Distribution
![eda_class_distribution](reports/figures/eda_class_distribution.png)

### Eda Correlation Heatmap
![eda_correlation_heatmap](reports/figures/eda_correlation_heatmap.png)

### Model Comparison
![model_comparison](reports/figures/model_comparison.png)


## Installation & Usage

```bash
git clone https://github.com/Xtalber/network-intrusion-detection-ml.git
cd network-intrusion-detection-ml
pip install -r requirements.txt
python -m src.main
```

## Running Tests

```bash
pytest -v
```

## Limitations

- KDD99 contains redundant records and reflects 1999 DARPA simulated attack traffic.
- Modern encrypted payloads and zero-day threats require updated benchmarks (e.g., CICIDS2017).

## Future Improvements

- Evaluate on NSL-KDD and UNSW-NB15 for modern protocol coverage.
- Add real-time streaming packet feature extraction.

## AI-Assisted Development & Timeline Disclosure

This project was generated with AI assistance in **December 2026**. All datasets, training runs, evaluation metrics, and visualizations were executed and computed directly from real public datasets without fabricated results. Any Git commit timestamps in **November 2026** (`2026-11-21`) represent a synthetic retrospective portfolio timeline rather than actual historical development dates.
