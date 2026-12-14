# AIDE2107 Term Project – Hotel Booking Cancellation Pipeline

An end-to-end AI pipeline on the *Hotel Booking Demand* dataset: extract, clean, model, explain, and check for fairness, privacy and security.

## Team

| Name | Student number |
|---|---|
| Muhammed TAŞDEMİR | 5003240012 |
| Selim Can KİRLİ | 5003240008 |

## Dataset

* **Hotel Booking Demand** – Antonio, N., de Almeida, A. & Nunes, L. (2019). *Hotel booking demand datasets.* Data in Brief, 22, 41–49. https://doi.org/10.1016/j.dib.2018.11.126
* Licence: CC BY 4.0
* Two files: `H1.csv` (resort hotel, 40,060 bookings) and `H2.csv` (city hotel, 79,330 bookings), 31 columns each.
* Task: binary classification – predict `IsCanceled`.
* Sensitive variable: `Country` (guest nationality).

## How to run

1. Download `H1.csv` and `H2.csv` from the article's supplementary material and put them in `downloads/`.
2. Open the notebooks in order (locally with Jupyter or on Google Colab):

| Notebook | Step |
|---|---|
| `notebooks/01_extract.ipynb` | Task 1 – copy raw files to `data/raw/`, profile |
| `notebooks/02_transform.ipynb` | Task 2 – clean to `data/staging/`, build `data/curated/` |
| `notebooks/03_model.ipynb` | Task 3 – baseline vs. better model |
| `notebooks/04_explain.ipynb` | Task 4 – SHAP / permutation importance |
| `notebooks/05_ethics.ipynb` | Task 5 – fairness, k-anonymity |

On Colab, clone the repository first (see the first cell of each notebook).

## Repository structure

```
data/raw/        original files, unchanged (checked with SHA-256)
data/staging/    cleaned data
data/curated/    final table for the model
downloads/       put the downloaded files here (not committed)
notebooks/       Colab notebooks
docs/            data_profile.md, datasheet.md, model_card.md, threat_map.md
prompts.md       AI use log
```
