# Heat-Aware Ensemble Learning for One-Month-Ahead Maximum Temperature and Humidity Forecasting in Bangladesh

## Project Overview

This project focuses on one-month-ahead forecasting of maximum temperature (Tmax) and humidity at weather stations across Bangladesh using machine learning and deep learning techniques.

The study investigates whether ensemble learning models can improve forecasting performance, particularly during unusually hot periods.

## Dataset

- **Source:** Bangladesh weather station data (BARC).
- **Coverage:** 24 weather stations.
- **Time Period:** 1961–2022.
- **Frequency:** Monthly.
- **Targets:** Maximum Temperature (Tmax) and Humidity.

The dataset used in this project is provided in `Preprocessed_Weather_Data_final.csv`.

## Methodology

The study evaluates several baseline, machine learning, and deep learning models.

The proposed heat-aware ensemble combines:

- Ridge Regression
- XGBoost
- LightGBM

The models are evaluated using temporal and spatial testing strategies. Additional analysis includes heatwave-focused evaluation and SHAP-based explainability.

## Repository Contents

| File | Description |
|---|---|
| `Main_Notebook_Final(1).ipynb` | Final experimental notebook |
| `Preprocessed_Weather_Data_final.csv` | Preprocessed weather dataset |

## How to Run

1. Download or clone this repository.
2. Open `Main_Notebook_Final(1).ipynb` using Google Colab or Jupyter Notebook.
3. Upload `Preprocessed_Weather_Data_final.csv` to the notebook environment if required.
4. Run the notebook cells in order.

## Research Objectives

- Forecast next-month maximum temperature and humidity.
- Compare machine learning and deep learning approaches.
- Evaluate forecasting performance during heatwave conditions.
- Improve interpretability using SHAP analysis.

## Authors

Research project on weather forecasting in Bangladesh.
