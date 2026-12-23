# Synthetic Data Generator: A Comparative Study of Gaussian Copula and CTGAN Using SDV

## Overview
This minor project compares two synthetic tabular data generation methods provided by the Synthetic Data Vault (SDV): Gaussian Copula and CTGAN. The experiments use a fictional student-record dataset and evaluate how closely generated data preserves the statistical properties and relationships found in the original data.

## Models
- **Gaussian Copula:** A statistical synthesizer that models data distributions and relationships using a Gaussian copula.
- **CTGAN:** A generative adversarial network designed for tabular data, including categorical and imbalanced columns.

## Project workflow
1. Load and inspect the sample student dataset.
2. Configure metadata for the tabular dataset.
3. Train Gaussian Copula and CTGAN synthesizers.
4. Generate synthetic records from each synthesizer.
5. Compare real and synthetic distributions, categorical proportions, and numerical correlations.
6. Evaluate column-shape quality and other diagnostic / comparison metrics.
7. Export synthetic datasets, metric tables, and visualizations.

## Repository contents
- `notebooks/` — Jupyter notebook containing the experiment and analysis.
- `data/` — fictional sample data and generated synthetic datasets.
- `results/tables/` — CSV evaluation outputs.
- `results/figures/` — comparison plots and heatmaps.
- `requirements.txt` — Python dependencies.

## Setup
Create and activate a Python virtual environment, then install dependencies:

```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate

pip install -r requirements.txt
```

Open the notebook with Jupyter:

```bash
jupyter notebook
```

Run the notebook cells in order. The notebook is the main entry point for reproducing the experiment.

## Evaluation
The project includes visual and tabular comparisons such as:
- numerical and categorical distribution comparisons;
- correlation matrices and correlation-error heatmaps;
- column-shape quality scores;
- missing-value-rate comparison;
- empirical distribution / relationship error comparison;
- runtime comparison; and
- SDV quality and diagnostic scores.

Metric values depend on the dataset, synthesizer settings, and execution environment. Refer to the included result CSVs and notebook outputs for the experiment-specific values.

## Dataset and limitations
The included student-record dataset is fictional demonstration data, not real student information. Results on synthetic or demonstration data should not be treated as evidence of performance on real institutional datasets. Synthetic data is not automatically privacy-safe; a dedicated privacy-risk evaluation is needed before any sensitive-data use.

## Team
Add the project team members, faculty guide, institution, and semester details here as required by your department.

## License
No license has been selected for this repository yet.
