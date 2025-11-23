# VOO.IV's-Top-15-Holdings-2025-

Repository for exploring the top 15 holdings of the Vanguard S&P 500 ETF (VOO) and visualising their return correlations using Pearson’s method. This serves as a simple starting point for understanding correlation structure in equity portfolios.

## Overview

The included Colab notebook (`VOO_Vanguard_S&P_500_.ipynb`) performs the following:

- Loads the top 15 holdings of VOO (as of 2025).
- Downloads historical price data over a selected period.
- Computes daily returns.
- Calculates the Pearson correlation matrix.
- Plots the correlation matrix as a heatmap.

## Colab Notebook

Open the notebook in Google Colab:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nodonut6311/VOO.IV-s-Top-15-Holdings-2025-/blob/main/VOO_Vanguard_S&P_500_.ipynb)

## Getting Started

Clone the repository:

```bash
git clone https://github.com/nodonut6311/VOO.IV-s-Top-15-Holdings-2025-.git
cd VOO.IV-s-Top-15-Holdings-2025-
```
## Requirements

- Python 3.x
- pandas
- numpy
- matplotlib
- seaborn
- yfinance

  
Install dependencies:
```bash
pip install pandas numpy matplotlib seaborn yfinance
```

## Notes

Holdings can be updated manually if VOO’s top constituents change.
Time periods can be adjusted to review how correlations behave under different market conditions.
