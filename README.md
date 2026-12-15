# Automated Feature Engineering Tutorial

A hands-on Jupyter notebook that shows how to generate features automatically from relational data with [Featuretools](https://www.featuretools.com) (Deep Feature Synthesis), using a small consumer-loans dataset.

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Featuretools](https://img.shields.io/badge/Featuretools-DFS-orange)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

## What you will learn

- Loading several related tables with pandas and inspecting them
- Creating a Featuretools `EntitySet`
- Registering each table (`clients`, `loans`, `payments`) as an entity, with its index and time-index columns

The notebook currently stops after the entities are created. Natural next steps are adding relationships (client → loans → payments) and running Deep Feature Synthesis (`ft.dfs`) to generate aggregate and transform features.

## Dataset

Three related CSV files in [`Datasets/`](Datasets):

| File | Columns | Description |
|------|---------|-------------|
| `clients.csv` | `client_id, joined, income, credit_score` | One row per client |
| `loans.csv` | `client_id, loan_type, loan_amount, repaid, loan_id, loan_start, loan_end, rate` | Loans taken by clients |
| `payments.csv` | `loan_id, payment_amount, payment_date, missed` | Payments made on each loan |

## Getting started

```bash
git clone https://github.com/thongvhoang/Automated-feature-engineering-tutorial.git
cd Automated-feature-engineering-tutorial
pip install pandas numpy jupyter
pip install -U featuretools
jupyter notebook Automated-feature-engineering-tutorial.ipynb
```

> The notebook uses the older Featuretools `entity_from_dataframe` API (versions before 1.0). If you use a newer release, replace those calls with `EntitySet.add_dataframe` or pin an older version, e.g. `pip install "featuretools<1.0"`.

## Repository structure

```
.
├── Automated-feature-engineering-tutorial.ipynb   # The tutorial
└── Datasets/
    ├── clients.csv
    ├── loans.csv
    └── payments.csv
```

## Author

**Thong Vo Hoang** – [@thongvhoang](https://github.com/thongvhoang)
