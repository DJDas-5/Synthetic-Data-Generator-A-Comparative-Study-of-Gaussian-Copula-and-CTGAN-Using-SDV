# Synthetic Data Generator: A Comparative Study of Gaussian Copula and CTGAN Using SDV

## Overview
This minor project compares two synthetic tabular data generation methods provided by the Synthetic Data Vault (SDV): **Gaussian Copula** and **CTGAN**. The experiments use a fictional student-record dataset and evaluate how closely the generated data preserves the statistical properties and relationships found in the original data.

## Models
- **Gaussian Copula:** A statistical synthesizer that models distributions and relationships between columns using a Gaussian copula.
- **CTGAN:** A generative adversarial network designed for tabular data, including categorical and imbalanced columns.

## Project workflow
1. Load and inspect the sample student dataset.
2. Configure metadata for the tabular dataset.
3. Train Gaussian Copula and CTGAN synthesizers.
4. Generate synthetic records from each synthesizer.
5. Compare real and synthetic numerical and categorical distributions.
6. Evaluate column-shape quality, missing-value differences, correlation preservation, diagnostic scores, and runtime.
7. Export synthetic datasets, evaluation tables, and visualizations.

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
│   ├── baseline_model_comparison.csv
│   ├── enhanced_model_comparison.csv
│   ├── feature_level_metrics.csv
│   ├── correlation_error_summary.csv
│   ├── missingness_comparison.csv
│   ├── sdv_column_shape_quality_details.csv
│   └── sdv_column_pair_trend_details.csv
├── .gitignore
├── README.md
└── requirements.txt
```

## Dataset
The bundled sample contains **600 fictional student records** with eight columns:
- `Age`
- `Branch`
- `Attendance_Percent`
- `Study_Hours_Per_Day`
- `Previous_Semester_Score`
- `Internship`
- `CGPA`
- `Placement_Status`

The demonstration data includes missing values in selected columns so that missing-value handling and comparison can be demonstrated. It is not real student information.

## Setup
The notebook was prepared for **Python 3.11** and **SDV 2.2.0**.

Create and activate a virtual environment:

```bash
python -m venv .venv
```

**Windows (PowerShell):**
```powershell
.venv\\Scripts\\Activate.ps1
```

**macOS / Linux:**
```bash
source .venv/bin/activate
```

Install dependencies and launch Jupyter:

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
jupyter notebook
```

Open `notebooks/synthetic_data_generator.ipynb` and run the cells in order. The notebook is the main entry point for reproducing the experiment.

## Evaluation
The project includes:
- numerical distribution comparison using KS distance;
- categorical proportion comparison using total variation distance;
- missing-value-rate difference;
- numerical correlation error;
- SDV quality and diagnostic scores;
- column-shape quality and column-pair trend details; and
- model training and sampling runtime.

The notebook contains the plots and visual outputs for these comparisons. The CSV files in `results/` contain the corresponding tabular evaluation outputs.

## Limitations
- The bundled dataset is fictional demonstration data; results should not be presented as findings from real student records.
- Scores and runtime are specific to the included sample, synthesizer settings, random seed, and execution environment.
- SDV quality and diagnostic scores measure aspects of similarity and validity; they are **not privacy guarantees**.
- This project does not implement a formal privacy-risk assessment or a downstream machine-learning utility experiment.
- Before processing a real dataset, obtain the required permission and remove direct identifiers.

## Project team
- Divya Jyoti Das
- Soumya Ranjan Pradhan
- Aman Ahemad Khan
- Chidananda Sahoo

## Technologies
Python · Jupyter Notebook · SDV 2.2.0 · Gaussian Copula · CTGAN · pandas · NumPy · Matplotlib
