# Walmart-inventory-optimization-using-XGBoost
An end-to-end Walmart inventory optimization project using the M5 dataset, combining SQL, Python, XGBoost demand forecasting, feature engineering, error analysis, safety stock and reorder-point calculations, and an interactive Power BI dashboard.

## Project Overview

This project uses the Walmart M5 dataset to forecast daily product sales and develop an inventory recommendation system.

The pipeline combines:
- Python
- Pandas
- XGBoost
- SQL
- Power BI

## Workflow

Raw Walmart Data
→ Data Cleaning
→ Feature Engineering
→ Demand Forecasting
→ Model Evaluation
→ Error Analysis
→ Safety Stock
→ Reorder Point
→ Power BI Dashboard

## Model Performance

| Metric | Score |
|---|---:|
| MAE | 0.9944 |
| RMSE | 1.9696 |

## Features

- Lag features
- Rolling demand statistics
- Calendar features
- SNAP indicators
- Event information
- Selling price
- Price changes

## Inventory Optimization

Predicted demand is combined with prediction uncertainty and a 7-day replenishment lead time to calculate:

- Safety stock
- Lead-time demand
- Reorder point
- Recommended inventory

## Dashboard

The Power BI dashboard provides:

- Actual vs predicted sales
- Forecast accuracy
- Inventory recommendations
- Store-level analysis
- Product-level error analysis

## Next Steps
Compare the XGBoost forecasting model with an ARIMA benchmark.
Evaluate both models using MAE and RMSE on the same validation period.
Analyze which approach performs better for different products and stores.
Further improve the inventory optimization strategy based on the model comparison.

## Dataset

This project uses the Walmart M5 Forecasting dataset.

Raw datasets are not included in this repository because of their size.

## Tools

Python | Pandas | NumPy | XGBoost | SQL | Power BI
