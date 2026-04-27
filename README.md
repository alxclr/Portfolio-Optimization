# Portfolio Optimization – Data Challenge

This project was developed as part of a university Business course (DBA3713 in NUS). It explores quantitative portfolio construction and optimization using 30 years of U.S. industry return data (1986–2015) across 43 industries.

## Overview

We build and compare classical portfolio strategies — Equally Weighted (EWP), Global Minimum Variance (GMV), and Tangency (TAN) — and apply robust covariance estimation techniques to improve generalization. The core challenge is constructing a portfolio that performs well on future data we never had access to during development.

## Methodology

- **Data preprocessing**: computation of monthly excess returns across 43 U.S. industries
- **In-sample analysis**: construction and evaluation of classical portfolios (EWP, GMV, TAN, Market) using Sharpe ratio, expected return, volatility, and beta
- **Out-of-sample strategy selection**: 3-fold expanding-window cross-validation with 5-year non-overlapping test periods
- **Final portfolio**: an equal blend of the top 3 out-of-sample strategies (GMV-robust-LO, GMV-LO, TAN-robust-LO) — fully long-only and low-beta

## Data Challenge

The course culminates in a Data Challenge where each group submits their final portfolio weights, which are then evaluated and ranked against other groups on held-out data.

## Stack

Python · NumPy · Pandas · scikit-learn · Matplotlib
