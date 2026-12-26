<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MOHAMMED-GHANIM-SIDDIQUI/MOHAMMED-GHANIM-SIDDIQUI/main/assets/churn-dark.svg"><img src="https://raw.githubusercontent.com/MOHAMMED-GHANIM-SIDDIQUI/MOHAMMED-GHANIM-SIDDIQUI/main/assets/churn-light.svg" width="100%" alt="Customer Intelligence. Customer segments, churn risk and expected spend."></picture>

# Customer Intelligence Platform

A Streamlit dashboard that groups customers into segments, estimates churn risk, predicts next-month spend and suggests a follow-up action for each customer. It uses synthetic data.

## Features

- Customer segments using KMeans
- Churn probability with adjustable low, medium and high thresholds
- Next-month spend prediction and revenue at risk
- Filters by country, segment, risk, age and predicted spend
- Scoring for a single customer or an uploaded CSV, with column mapping
- Download of the scored results

## How it works

```mermaid
flowchart TD
    A["Customer Profile Data"] --> C["Feature Engineering"]
    B["Transaction Data"] --> C
    C --> D["Customer Modeling Table"]
    D --> E["Customer Segmentation"]
    D --> F["Churn Prediction"]
    D --> G["Revenue Forecasting"]
    E --> H["Customer Actions Table"]
    F --> H
    G --> H
    H --> I["Business Rules"]
    I --> J["Streamlit Dashboard"]
    K["Manual Entry / CSV Upload"] --> L["Scoring Workflow"]
    L --> J
```

## Setup

```bash
git clone https://github.com/MOHAMMED-GHANIM-SIDDIQUI/customer-intelligence-platform.git
cd customer-intelligence-platform
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py
```

To run the pipeline without the app, use `python run_pipeline.py`.

## Project structure

```text
customer-intelligence-platform/
├── app.py                         # Streamlit UI, dashboard layout, filters, scoring workflows
├── run_pipeline.py                # CLI runner for the analytics pipeline
├── requirements.txt               # Runtime dependencies
├── CASE_STUDY_DS.ipynb            # Original case-study notebook
├── README.md                      # Project documentation
└── src/
    └── customer_analytics/
        ├── __init__.py
        ├── config.py              # Shared configuration, feature lists, sample sizes
        ├── data_generation.py     # Synthetic customer and transaction data generation
        ├── evaluation.py          # Classification and regression metrics
        ├── features.py            # Customer-level feature engineering
        ├── modeling.py            # Churn and spend model training
        ├── pipeline.py            # End-to-end orchestration and scored actions
        └── segmentation.py        # Customer segmentation workflow
```

## Limitations

- The models are trained on synthetic data, so the scores are only for demonstration.
- There are no automated tests or model monitoring yet.

This project started as a case-study notebook, which is still included as `CASE_STUDY_DS.ipynb`.
