# Stochastic Interest Rate Modelling and Prediction
### Cox-Ingersoll-Ross Model — Finance Club, IIT Roorkee (Open Projects 2026)

---

## Overview

This project implements the **Cox-Ingersoll-Ross (CIR)** stochastic short-rate model on real historical yield curve data. The core challenge: given only the **3-Month yield** on any test day, reconstruct the full yield curve up to **2 Years** maturity using a model calibrated on historical data.

---

## Repository Structure

```
cir-yield-curve-modelling/
├── data/
│   ├── train_data.csv        ← Historical yields (all 9 maturities) for calibration
│   ├── test_data.csv         ← Full test set (ground truth)
│   └── test_data_3M.csv      ← Test input — 3M yield only (prediction input)
│
├── CIR_Yield_Curve.ipynb     ← Main submission notebook (run top to bottom)
├── README.md
└── requirements.txt
```

---

## How to Run

### Option 1: Local Jupyter
```bash
pip install -r requirements.txt
jupyter notebook CIR_Yield_Curve.ipynb
```
Run all cells top to bottom (`Cell → Run All`).

### Option 2: Google Colab
1. Upload this repo folder to Google Drive
2. Open `CIR_Yield_Curve.ipynb` in Colab
3. Mount Drive if needed and adjust data paths to point to the `data/` folder
4. `Runtime → Run all`

---

## What the Notebook Does

| Section | Content |
|---------|---------|
| 1 | Setup & imports |
| 2 | Data loading & exploratory analysis |
| 3 | Data cleaning (missing values, outliers, positivity) |
| 4 | CIR model math + Python implementation |
| 5 | Kalman Filter calibration of (κ, θ, σ) |
| 6 | Base CIR prediction & out-of-sample R² evaluation |
| 7 | Two-factor extension design (CIR + slope correction) |
| 8 | Extension calibration, prediction & evaluation |
| 9 | Critical analysis & limitations |

---

## Evaluation Metric

$$R^2 = 1 - \frac{\text{MSE}_{\text{model}}}{\text{MSE}_{\text{baseline}}}$$

Computed on the **flattened** prediction array across all test days and all 5 maturities (3M, 6M, 9M, 1Y, 2Y).  
Baseline = per-maturity training mean (naïve constant predictor).  
Target: **R² > 0.85** on at least one model.

---

## Data Format

| Column | Maturity |
|--------|---------|
| ZC025YR | 3 Months |
| ZC050YR | 6 Months |
| ZC075YR | 9 Months |
| ZC100YR | 1 Year |
| ZC200YR | 2 Years |
| ZC500YR | 5 Years |
| ZC1000YR | 10 Years |
| ZC2000YR | 20 Years |
| ZC3000YR | 30 Years |

Yields are in decimal format (e.g., `0.0491` = 4.91%).

---

## References

- Cox, J.C., Ingersoll, J.E., & Ross, S.A. (1985). *A Theory of the Term Structure of Interest Rates.* Econometrica.
- Brigo, D. & Mercurio, F. (2006). *Interest Rate Models — Theory and Practice.* Springer.
- Longstaff, F.A. & Schwartz, E.S. (1992). *Interest Rate Volatility and the Term Structure.* Journal of Finance.
- Nelson, C.R. & Siegel, A.F. (1987). *Parsimonious Modeling of Yield Curves.* Journal of Business.