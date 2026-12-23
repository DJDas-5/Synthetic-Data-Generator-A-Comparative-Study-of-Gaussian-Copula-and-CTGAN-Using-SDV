# Synthetic Data Generator: A Comparative Study of Gaussian Copula and CTGAN Using SDV

<div align="center">

**7th Semester Minor Project**

![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white)
![SDV](https://img.shields.io/badge/SDV-2.2.0-2E8B57)
![Jupyter](https://img.shields.io/badge/Notebook-Jupyter-orange?logo=jupyter&logoColor=white)

*Generating and evaluating synthetic tabular data with two SDV synthesizers.*

</div>

---

## Project overview

This project compares **Gaussian Copula** and **CTGAN**, two synthesizers available in the Synthetic Data Vault (SDV) ecosystem. Both models are trained using the same tabular dataset. Their generated records are evaluated against the source data using distribution similarity, correlation preservation, missing-value patterns, SDV quality and diagnostic scores, and runtime.

> **Dataset note:** The included student-record dataset contains 600 fictional demonstration records. It is not real student information. Synthetic data is not automatically anonymous or privacy-safe.

## Project workflow

1. Load the input CSV or generate the built-in fictional student dataset.
2. Inspect data types, missing values, descriptive statistics, and correlations.
3. Detect SDV metadata.
4. Train Gaussian Copula and CTGAN.
5. Generate synthetic records using both models.
6. Compare distributions, correlations, quality scores, diagnostics, and runtime.
7. Export synthetic datasets, evaluation tables, and graphs.

## Dataset

The demonstration dataset has 600 records and eight features:

| Feature | Description |
|---|---|
| `Age` | Student age |
| `Branch` | Academic branch |
| `Attendance_Percent` | Attendance percentage |
| `Study_Hours_Per_Day` | Daily study hours |
| `Previous_Semester_Score` | Previous semester score |
| `Internship` | Internship status |
| `CGPA` | Cumulative grade point average |
| `Placement_Status` | Placement status |

Missing values are included in selected columns to demonstrate data inspection and missingness comparisons.

## Evaluation metrics

| Metric | Meaning | Better direction |
|---|---|---|
| SDV Quality Score | Statistical similarity of the generated table | Higher |
| SDV Diagnostic Score | Structural validity checks | Higher |
| Numerical KS Distance | Difference between numerical distributions | Lower |
| Categorical TV Distance | Difference between category proportions | Lower |
| Missing-rate Difference | Difference in missing-value percentages | Lower |
| Correlation Error | Difference between numerical correlation matrices | Lower |
| Runtime | Model training and sampling time | Context-dependent |

## Results from the included run

The results below are from the supplied notebook execution on the fictional demo dataset. They describe this run only and are not universal performance claims.

| Measure | Gaussian Copula | CTGAN |
|---|---:|---:|
| SDV quality score | 96.34% | 73.91% |
| SDV diagnostic score | 100.00% | 100.00% |
| Mean numerical KS distance ↓ | 0.0413 | 0.3797 |
| Mean categorical TV distance ↓ | 0.0194 | 0.0567 |
| Mean missing-rate difference (pp) ↓ | 0.125 | 0.125 |
| Mean absolute correlation error ↓ | 0.0328 | 0.1673 |
| Training time in recorded run | 0.27 sec | 7.23 sec |

For this particular run, Gaussian Copula obtained a higher SDV quality score and lower measured distribution and correlation errors, and trained faster. These results may change with the dataset, preprocessing, model settings, random seed, and hardware.

## Visual results

The following figures are included in `results/figures/`.

### Feature distributions

**Numerical feature distributions**

![Numerical feature distributions](results/figures/numerical_distributions.png)

**Categorical feature distributions**

![Categorical feature distributions](results/figures/categorical_distributions.png)

### Quality and empirical errors

**SDV quality and diagnostic scores**

![SDV quality and diagnostic scores](results/figures/sdv_quality_diagnostic_scores.png)

**Column-shape quality by feature**

![Column-shape quality heatmap](results/figures/column_shape_quality_heatmap.png)

**Empirical distribution and relationship errors**

![Empirical error comparison](results/figures/empirical_error_comparison.png)

### Correlation and missingness

**Numerical correlation matrices**

![Numerical correlation matrices](results/figures/correlation_matrices.png)

**Absolute correlation-error heatmaps**

![Correlation error heatmaps](results/figures/correlation_error_heatmaps.png)

**Missing-value rate comparison**

![Missingness comparison](results/figures/missingness_comparison.png)

### Runtime

![Model runtime comparison](results/figures/runtime_comparison.png)

## Repository structure

```text
.
├── data/
│   ├── sample_student_records.csv
│   ├── synthetic_data_gaussian_copula.csv
│   └── synthetic_data_ctgan.csv
├── notebooks/
│   └── synthetic_data_generator.ipynb
├── results/
│   ├── evaluation CSV files
│   └── figures/
├── .gitignore
├── README.md
└── requirements.txt
```

## Installation and usage

**Tested environment:** Python 3.11 and SDV 2.2.0.

Clone the repository:

```bash
git clone https://github.com/DJDas-5/Synthetic-Data-Generator-A-Comparative-Study-of-Gaussian-Copula-and-CTGAN-Using-SDV.git
cd Synthetic-Data-Generator-A-Comparative-Study-of-Gaussian-Copula-and-CTGAN-Using-SDV
```

Create and activate a virtual environment:

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

macOS / Linux:

```bash
source .venv/bin/activate
```

Install the dependencies and launch Jupyter:

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
jupyter notebook
```

Open `notebooks/synthetic_data_generator.ipynb` and run the cells from top to bottom.

### Use your own dataset

In the notebook's **Project configuration** cell, set `CSV_PATH` to your CSV file, for example:

```python
CSV_PATH = "data/my_dataset.csv"
```

Review `EXCLUDE_COLUMNS` and exclude direct identifiers where appropriate. Only use data you have permission to process.

## Limitations and responsible use

- The bundled dataset is fictional demonstration data; the results must not be presented as findings from real student records.
- Scores are specific to this sample and recorded run. Re-run the notebook for another dataset or configuration.
- Runtime depends on hardware and software environment.
- Quality and diagnostic scores are not privacy guarantees. This project does not implement a formal privacy-risk assessment or a downstream machine-learning utility experiment.
- Obtain permission and remove direct identifiers before processing any real dataset.

## Project team

- Divya Jyoti Das
- Soumya Ranjan Pradhan
- Aman Ahemad Khan
- Chidananda Sahoo

## Technologies

Python · Jupyter Notebook · SDV 2.2.0 · Gaussian Copula · CTGAN · pandas · NumPy · Matplotlib
