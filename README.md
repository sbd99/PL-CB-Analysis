# Premier League Central Back Analysis

A data-driven dissertation project analysing **Premier League central defenders** using possession-adjusted defensive metrics, unsupervised clustering, and Z-score ranking.

## Overview

Traditional defensive stats (tackles, interceptions, etc.) are biased toward low-possession teams whose defenders face more defensive actions simply due to having less of the ball. This project corrects for that bias and builds a fairer framework for evaluating central defenders.

## Analysis Pipeline

The notebooks should be run in the following order:

| # | Notebook | Description |
|---|---|---|
| 1 | `Possession Adjusted Defensive Actions.ipynb` | Normalises raw defensive metrics by each team's possession share |
| 2 | `Descriptive Analysis (Defensive).ipynb` | Descriptive statistics and visualisations across 5 defensive categories |
| 3 | `Z Scores.ipynb` | Standardises metrics via Z-scores and produces a composite Defensive Index |
| 4 | `GMM_cluster.ipynb` | Applies Gaussian Mixture Model clustering to identify 5 defender archetypes |
| 5 | `Case Studies (Player Comparisons).ipynb` | Radar chart comparisons of elite defenders (Saliba, Gabriel, Van Dijk) |

## Data

All data is sourced from [FBref](https://fbref.com) and covers the **2023/24 Premier League season**. Raw and processed CSVs are stored in the `Data/` directory.

| File | Description |
|---|---|
| `Central_Defenders_Dataset.csv` | Main dataset of CB-eligible players |
| `Defensive_Z_Scores.csv` | Output from Z Scores notebook |
| `Passing_Stats_with_Per_90_Metrics.csv` | Per-90 passing metrics |
| `player_defensive_stats.csv` | Raw player defensive stats |
| `player_possession_stats.csv` | Raw player possession stats |

## Setup

### 1. Clone the repository
```bash
git clone https://github.com/<your-username>/PL_CB_Analysis.git
cd PL_CB_Analysis
```

### 2. Create a virtual environment (optional but recommended)
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter
```bash
jupyter notebook
```

## Key Methods

- **Possession Adjustment (PADA)**: Scales defensive volume metrics by `(1 - team_possession%)` to normalise for defensive opportunity
- **Z-Score Standardisation**: Converts all metrics to a common scale; a composite Defensive Index is the mean across all Z-scores
- **Gaussian Mixture Models (GMM)**: Soft clustering (5 components) to assign defenders to archetypes with probabilities; BIC used for model selection
- **PCA**: 2D visualisation of the clustering solution

## Requirements

- Python 3.10+
- See `requirements.txt` for package versions
