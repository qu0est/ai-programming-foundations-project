# AI Programming Foundations — Data Workflow Project

## Project Description

This project demonstrates a complete, reproducible data workflow using the New York City Airbnb 2019 dataset. It covers data ingestion, cleaning, exploratory analysis, and visualization using Python, Pandas, NumPy, Matplotlib, and Seaborn. The workflow is designed as a professional foundation for future machine learning and AI projects.

**Dataset:** [New York City Airbnb Open Data (2019)](https://www.kaggle.com/datasets/dgomonov/new-york-city-airbnb-open-data) — 48,895 listings across five boroughs with pricing, location, room type, and review data.

---

## How to Run the Project

### 1. Install dependencies

```bash
pip install -r requirements.txt
```

### 2. Open the notebook

```bash
jupyter notebook data_workflow.ipynb
```

Or open it in JupyterLab:

```bash
jupyter lab data_workflow.ipynb
```

### 3. Run all cells

Use **Kernel → Restart & Run All** to execute the notebook top-to-bottom and reproduce all outputs.

---

## Repository Structure

```
ai-programming-foundations-project/
├── data_workflow.ipynb        # Main analysis notebook
├── AB_NYC_2019.csv            # Dataset
├── requirements.txt           # Python dependencies
├── README.md                  # This file
└── module_summary.pdf         # Written report with citations
```

---

## Reflection Questions

### How would this workflow change for a machine learning project?

The core ingestion and cleaning steps would remain largely the same. For ML, additional preprocessing would be needed: encoding categorical variables (`room_type`, `neighbourhood_group`) into numeric form, scaling numeric features, and splitting the data into training, validation, and test sets. The EDA phase would expand to include feature correlation analysis and target variable analysis to guide feature selection.

### How would you prepare this dataset for a neural network?

Neural networks generally require all inputs to be numeric and normalized. The preparation steps would include one-hot encoding or embedding-layer treatment of categorical columns, min-max or z-score normalization of numeric features, and handling of the date column (`last_review`) — either converting it to a numeric elapsed-time feature or dropping it. Zero-variance and highly correlated features should be reviewed before training.

### Where could agentic AI automate parts of this workflow?

An agentic system could automate several stages: monitoring a data source for updated CSV exports and triggering ingestion automatically, selecting and applying cleaning strategies based on a profile of the incoming data, generating and saving visualization reports on a schedule, and flagging anomalies (e.g., price spikes or sudden shifts in listing counts) for human review. The modular function structure in this notebook is specifically designed to make those automation handoffs straightforward.

---

## Bias and Data Quality Reflection

Poor data cleaning choices in this dataset could introduce meaningful bias. Dropping all rows with missing review data (rather than filling with zero) would systematically remove new or inactive listings, skewing the dataset toward established hosts. Removing price outliers by a fixed dollar threshold rather than a percentile-based approach could disproportionately affect certain boroughs or room types. Any downstream ML model trained on an improperly cleaned version of this data risks learning patterns that reflect cleaning artifacts rather than true market dynamics.
