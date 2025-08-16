# Crash Predictor — Under Count Strategy with Multiple Betting Modes

This is a Streamlit-based crash game prediction tracker using the **Under Count Strategy**.

## Betting Modes
- **Flat Bet** — fixed amount every time "Above" is predicted.
- **Fixed Bet** — fixed amount only when "Above" is predicted.
- **Martingale** — doubles bet after loss, resets to base after win.
- **Custom Bet** — you choose how much and when to bet (automatic or manual).

## Features
- Upload or manually enter multipliers.
- Adjustable threshold for 'Above' predictions.
- Accuracy tracking.
- Balance tracking for each betting mode.

## Installation
```bash
pip install -r requirements.txt
```

## Run
```bash
streamlit run app.py
```
