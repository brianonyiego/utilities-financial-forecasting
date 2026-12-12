# Utilities Financial Forecasting

Machine learning analysis of electricity and utilities companies: financial performance, ESG exploration and next-year forecasts.

## Overview

This project takes a company-year panel of electricity and utilities firms, cleans it, engineers financial features, and trains regression models to predict key financial indicators. It produces diagnostic figures and next-year forecasts for each company.

## Targets Predicted

- Total Assets (US$ bn)
- Total Debt (US$ bn)
- Revenue (US$ bn)
- Net Income (US$ bn)

## Workflow

1. Load and clean the data (duplicate checks, ESG label normalisation, numeric coercion)
2. Engineer features: debt-to-assets, net profit margin, yearly changes, and 1- and 2-year lags
3. Explore the data: missingness, distributions, trends, correlations, ESG grades
4. Train and compare Random Forest, Extra Trees and Ridge Regression
5. Evaluate on held-out companies (MAE, RMSE, R²)
6. Diagnose models: actual vs predicted, residuals, permutation importance
7. Forecast next year and visualise results

## Repository Contents

| File | Description |
|---|---|
| `utilities_prediction_analysis.ipynb` | Main notebook containing the full pipeline |
| `README.md` | Project documentation |

## Getting Started

### Requirements

- Python 3.9+
- pandas, numpy, matplotlib, seaborn, scikit-learn, openpyxl, jupyter

### Installation

```bash
pip install pandas numpy matplotlib seaborn scikit-learn openpyxl jupyter
```

### Usage

1. Place your dataset (for example `utilities_panel_clean.xlsx`) in a `data/` folder.
2. Open `utilities_prediction_analysis.ipynb`.
3. Edit the configuration cell:

```python
FILE_PATH  = "data/utilities_panel_clean.xlsx"
SHEET_NAME = "Sheet1"
OUTPUT_DIR = "results"
```

4. Run all cells from top to bottom.

## Expected Data Format

One row per company per year, with these columns:

| Column | Type |
|---|---|
| Company | text |
| Industry | text |
| Year | integer |
| ESG Grade | text (optional, missing values allowed) |
| Total Assets (US$ bn) | numeric |
| Total Debt (US$ bn) | numeric |
| Revenue (US$ bn) | numeric |
| Net Income (US$ bn) | numeric |

## Outputs

Saved to the output folder:

- Cleaned dataset and missing-values report
- Model performance table and test-set predictions
- Next-year financial forecasts
- Figures: trends, correlations, model comparison, actual vs predicted, residuals, feature importance, forecast charts

## Methodology Notes

- Models are validated by holding out entire companies, so scores reflect performance on unseen firms.
- Lag features use exact previous calendar years only; missing values are not filled with zero.
- Forecasts cover one year ahead.

## Limitations

- With a small panel, R² can be low or negative and may vary with the random split.
- Models are untuned and use only lagged financials, company and industry.
- Treat forecasts as exploratory, not as investment advice.

## Future Improvements

- Hyperparameter tuning and cross-validation
- Prediction intervals
- Macroeconomic and ESG score features
- Multi-year recursive forecasting

## License

MIT
