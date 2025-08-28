#  Adversarial Attacks on Trading Strategy Robustness

This project implements a **quantitative backtesting framework** for evaluating the robustness of trading strategies under various **adversarial scenarios**. The goal is to test how a simple strategy like EMA crossover behaves when subjected to manipulated or stressed versions of the market data — simulating real-world anomalies and edge cases.

---

##  Key Objectives

- Evaluate strategy performance across **simulated market adversities**
- Identify **failure modes** or stress points using statistical testing
- Visualize **equity curve divergence** under manipulated conditions

---

## Features

### 1. EMA Crossover Strategy Backtest
- Executes a simple **EMA(9)-EMA(21) crossover** strategy
- Logs all trades (entry, exit, PnL)
- Works across all manipulated scenario CSVs

### 2. Adversarial Market Manipulations
- `path_reversed`: Reverses price chronology
- `crash_injection`: Injects price crashes randomly
- `gap_injection`: Inserts fake price gaps
- `volatility_x2`: Doubles the volatility
- `noise_0.5pct`: Adds Gaussian noise
- `trend_inversion`: Inverts directional trends
- `flatline_blocks`: Inserts flat, illiquid regions

### 3. Quantitative Summary Metrics
- Total PnL, Win Rate, Number of Trades
- Avg Win, Avg Loss
- Profit Factor
- Max Drawdown

>  Sharpe & Calmar ratios were excluded due to unrealistic results on short-term datasets.

### 4. Equity Curve Visualization
- Plots all equity curves across scenarios
- Helps visualize divergence from baseline

### 5. Statistical Significance Testing
- `Paired t-test` & `Mann-Whitney U test` for PnL significance
- Validates if scenario deviation is statistically meaningful
- Handles `NaN` and `zero variance` cases safely

