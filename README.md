# Solar Power Generation Prediction

Predicting the AC power output of two solar power plants from weather sensor data, and comparing how well the same models perform on each plant.

## Overview

For each plant, inverter readings are summed per timestamp and merged with the weather sensor data. Three regression models then predict `AC_POWER` from:

- `IRRADIATION`
- `AMBIENT_TEMPERATURE`
- `MODULE_TEMPERATURE`

## Project Structure

```
├── code-base/
│   ├── plant_1.ipynb
│   ├── plant_2.ipynb
│   └── plant_comparison.ipynb
└── data-set/
    └── solar-panel/
        ├── Plant_1_Generation_Data.csv
        ├── Plant_1_Weather_Sensor_Data.csv
        ├── Plant_2_Generation_Data.csv
        └── Plant_2_Weather_Sensor_Data.csv
```

## Method

1. Keep only daylight rows (`IRRADIATION > 0`).
2. In the comparison notebook, keep only timestamps where all 22 inverters reported.
3. Split chronologically: first 80% for training, last 20% for testing.
4. Cross-validate on the training set with `TimeSeriesSplit` (5 folds).
5. Evaluate on the test set using R² and MAE.

## Results

From `plant_comparison.ipynb`:

| Plant | Model | CV R² | Test R² | Test MAE |
|---|---|---|---|---|
| 1 | Linear Regression | 0.982 | 0.983 | 781 |
| 1 | Polynomial (degree 2) | 0.987 | **0.992** | **457** |
| 1 | Gradient Boosting | 0.986 | 0.991 | 492 |
| 2 | Linear Regression | 0.722 | 0.698 | 2246 |
| 2 | Polynomial (degree 2) | 0.813 | **0.781** | 1479 |
| 2 | Gradient Boosting | 0.784 | 0.773 | **1392** |

## Key Findings

- Plant 1 output is highly predictable from weather data alone.
- Plant 2 is noticeably harder to predict with the same features and models. It includes some periods of high irradiation with near-zero power output.
- The degree 2 polynomial model achieves the best R² on both plants.

## Getting Started

```bash
git clone https://github.com/Bwar3am/Solar-Power-Generation.git
cd Solar-Power-Generation
pip install pandas matplotlib scikit-learn jupyter
cd code-base
jupyter notebook
```

> **Note:** The notebooks use Windows-style paths. On Linux or macOS, replace `\` with `/` in the file paths.

## Tech Stack

Python, pandas, scikit-learn, Matplotlib, Jupyter
