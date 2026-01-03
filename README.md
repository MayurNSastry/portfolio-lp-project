# Portfolio Optimization using LP, MAD, and CVaR

This project implements and compares multiple portfolio optimization models
on NIFTY 50 equity data, focusing on risk-aware decision making and
out-of-sample performance.

## Models Implemented
- Linear Programming (Mean Maximization)
- Mean Absolute Deviation (MAD)
- Conditional Value at Risk (CVaR)

## Methodology
- Long-only portfolios with full investment constraint
- Train–test split (80%–20%) for out-of-sample evaluation
- Hyperparameter (λ) sweeps to analyze efficient frontiers
- Backtesting using cumulative return, volatility, and downside risk

## Results
- CVaR-based optimization achieved the highest out-of-sample cumulative return
- Robust performance compared to variance and MAD-based models
- Demonstrates the effectiveness of downside-risk-aware optimization

## Repository Structure
- `data/`: Input datasets (returns, mean returns, covariance matrix)
- `notebooks/`: Jupyter notebooks for modeling and analysis
- `results/`: Plots and figures generated from experiments
- `report/`: Final project report (PDF)

## Tools & Libraries
- Python
- Pyomo
- NumPy, Pandas
- Matplotlib
- SCIP / GLPK solvers

## Author
Mayur N. Sastry
