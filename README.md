# 📊 Performance Reporting Dashboard

An interactive R Shiny dashboard for investment fund performance analytics, risk analysis, and retirement planning. Built for South African-focused portfolios with support for both traditional funds and hedge funds.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Data Requirements](#data-requirements)
- [Running the App](#running-the-app)
- [Dashboard Tabs](#dashboard-tabs)
- [Key Functions](#key-functions)
- [Dependencies](#dependencies)
- [Notes & Known Issues](#notes--known-issues)

---

## Overview

This dashboard provides a comprehensive suite of investment performance reporting tools for portfolio managers and analysts. It ingests monthly return data from Excel files and delivers interactive visualisations, risk metrics, and Monte Carlo simulations through a `shinydashboard` interface.

---

## Features

- **Traditional Fund Performance** — Cumulative & annual returns, Sharpe ratio, alpha vs. MSCI World, TER display
- **Hedge Fund Performance** — Sortino & Calmar ratios, drawdown analysis, category-level filtering (RIF funds)
- **Portfolio Blending** — Custom two-fund blend with configurable weights and rebalancing frequency; Max Sharpe and Minimum Volatility optimal weight suggestions
- **Risk Analysis** — GBM-simulated max drawdown probability density, historical drawdowns, 1-year and horizon rolling returns, parallel Monte Carlo via `doParallel`
- **Benchmark Analysis** — Multi-benchmark comparison, rolling 1-year performance, tracking error, information ratio, and annualised returns summary table
- **Sharpe Ratio Analysis** — Expanding and rolling window Sharpe ratios with 68% and 95% confidence intervals via `SharpeR`
- **Retirement Ruin Probability** — Monte Carlo simulation of portfolio ruin across 4%–8% withdrawal rates with inflation escalation

---

## Project Structure

```
.
├── app.R                              # Entry point — launches the Shiny app
├── global.R                           # Data loading, library imports, global objects
├── ui.R                               # Dashboard UI layout (shinydashboard)
├── server.R                           # Server-side reactive logic and plot rendering
├── Asset_Class_Returns_Data.xlsx      # Benchmark and index return data
├── HNA_Excel_20250501.xlsx            # Hedge fund return data (Funds + Returns sheets)
└── [Amity Performance Reporting Monthly.xlsx]  # Traditional fund return data (not included)
```

> **Note:** The traditional fund Excel file (`Amity Performance Reporting Monthly.xlsx`) is not included in this repository. See [Data Requirements](#data-requirements).

---

## Prerequisites

- **R** ≥ 4.1.0
- **RStudio** (recommended)

---

## Installation

1. Clone or download this repository:
   ```bash
   git clone https://github.com/your-username/performance-reporting-dashboard.git
   cd performance-reporting-dashboard
   ```

2. Open R or RStudio and install all required packages:
   ```r
   install.packages(c(
     "shiny", "shinydashboard", "shinycssloaders", "DT",
     "PerformanceAnalytics", "xts", "zoo", "timeSeries",
     "ggplot2", "reshape2", "dplyr", "lubridate",
     "readxl", "xlsx", "quantmod",
     "SharpeR", "MKinfer",
     "doParallel", "foreach",
     "PortfolioAnalytics", "quadprog", "fPortfolio",
     "stringdist", "rugarch", "MASS",
     "grid", "gridExtra", "scales", "viridis",
     "tidyr", "tibble", "pracma",
     "kdevine", "simukde", "LSMRealOptions",
     "Benchmarking", "NMOF", "deaR", "restriktor"
   ))
   ```

3. Place all required Excel data files in the **same directory** as `app.R`, `global.R`, `ui.R`, and `server.R`.

---

## Data Requirements

All Excel files must reside in the **app's root directory**.

### `Asset_Class_Returns_Data.xlsx`
Contains monthly returns for market indices and benchmarks. The app expects:
- Row 8, Column 2 to contain the start date in `"Month Year"` format (e.g., `"Jan 2000"`)
- A row labelled `"Unclassified"` after which return data begins
- Columns including (among others):
  - `CPI (Headlin syn + Urban Areas` — used as the risk-free rate proxy
  - `MSCI World NR USD`, `FTSE/JSE All Share Capped TR ZAR`, `FTSE EPRA Nareit Global REITs NR USD`
  - SOFR/LIBOR, ALBI, listed property, EM indices

### `HNA_Excel_20250501.xlsx`
Two sheets are required:

| Sheet | Columns |
|---|---|
| `Funds` | `Fund.ID`, `Fund.Name`, `Fund.Type`, `Category` |
| `Returns` | `Fund.ID`, `Date`, `Return` |

QIF/Qualified Investor funds are automatically excluded. Near-duplicate fund names are deduplicated using Jaro-Winkler string distance (`threshold = 0.1`).

### Traditional Fund File *(not included)*
Expected filename: `Amity Performance Reporting Monthly.xlsx`
- Row 8, Column 3 to contain the start date
- A row labelled `"Unclassified"` after which return data begins
- First data row after `"Unclassified"` is treated as the **TER (Total Expense Ratio)** row

---

## Running the App

In RStudio, open any of `app.R`, `ui.R`, or `server.R` and click **Run App**, or run from the console:

```r
shiny::runApp("path/to/your/app/directory")
```

Alternatively, from the app directory:

```r
library(shiny)
runApp()
```

---

## Dashboard Tabs

### Traditional Fund Performance
Select a fund and date range from the sidebar. Displays:
- Total Expense Ratio (TER)
- CAPM Alpha vs. MSCI World (annualised, CPI as risk-free rate)
- Key metrics table: annualised return, volatility, Sharpe ratio, max drawdown
- Cumulative and annual return plots

### Hedge Fund Performance
Select from RIF-filtered hedge funds. Displays:
- Sortino and Calmar ratios
- Key performance metrics table
- Cumulative returns, annual returns, and historical drawdowns

### Portfolio Blending
Blend two traditional funds with configurable weights and rebalancing frequency. Compares against a selected ASISA benchmark and CPI target. Also displays optimal weights for:
- **Max Sharpe Ratio** portfolio
- **Minimum Volatility** portfolio

### Risk Analysis
Select a traditional fund or 50/50 blended portfolio. Configure the simulation horizon (years) and number of Monte Carlo simulations. Displays:
- GBM-simulated max drawdown probability density (with historical max drawdown as dashed vertical line)
- Max drawdown probability table by drawdown range
- Historical drawdowns filtered to the selected horizon
- 1-year and horizon-length rolling returns

### Benchmark Analysis
Compare a selected fund or blended portfolio against multiple benchmarks simultaneously over a custom date range. Displays:
- Cumulative and annual returns vs. benchmarks
- Rolling 1-year performance
- Annualised returns summary table
- Tracking error and information ratio per benchmark

### Sharpe Ratio Analysis
Plots expanding-window and rolling-window Sharpe ratios for a selected fund or blended portfolio, with 68% and 95% confidence intervals. Uses CPI as the risk-free rate.

### Retirement Ruin Probability
Monte Carlo simulation of retirement portfolio survival. Configure:
- Fund selection, initial principal, time horizon, number of simulations, inflation rate
- Simulates ruin probabilities across 4%, 5%, 6%, 7%, and 8% initial withdrawal rates with annual inflation escalation

---

## Key Functions

| Function | Location | Description |
|---|---|---|
| `simulate_withdrawal()` | `server.R` | Parallel Monte Carlo retirement ruin simulation across multiple withdrawal rates |
| `performance_appraisal()` | `server.R` | Computes and returns cumulative and annual return ggplots for any xts input |
| `calculate_sharpe_ratios()` | `server.R` | Expanding and rolling Sharpe ratios with confidence intervals using `SharpeR::as.sr()` |
| `gbm_simulated_risk()` | `server.R` | GBM-based max drawdown simulation using `MKinfer::rmaxdd()` |
| `comp.construct()` | `global.R` | Constructs median or mean composite return series by fund category |
| `remove_unwanted_funds()` | `global.R` | Filters QIF/Qualified Investor funds by name pattern |
| `remove_duplicates()` | `global.R` | Deduplicates near-identical fund names via Jaro-Winkler clustering |
| `filter_rif_columns()` | `global.R` | Retains only RIF/Retail Hedge Fund columns from the hedge fund dataset |
| `rmaxdd()` | `global.R` | Placeholder max drawdown sampler (simplified GBM approximation) |

---

## Dependencies

| Package | Purpose |
|---|---|
| `shiny`, `shinydashboard`, `shinycssloaders` | App framework and UI |
| `PerformanceAnalytics` | Return, risk, and drawdown metrics |
| `xts`, `zoo`, `timeSeries` | Time-series data structures |
| `SharpeR` | Statistical inference on Sharpe ratios |
| `MKinfer` | `rmaxdd()` for max drawdown simulation |
| `ggplot2`, `reshape2` | Visualisation |
| `doParallel`, `foreach` | Parallel Monte Carlo simulation |
| `readxl`, `xlsx` | Excel file I/O |
| `lubridate` | Date parsing and arithmetic |
| `stringdist` | Fuzzy name deduplication |
| `PortfolioAnalytics`, `quadprog` | Portfolio optimisation |
| `dplyr`, `tidyr`, `tibble` | Data wrangling |

---

## Notes & Known Issues

- **Data file paths** — All Excel files must be in the same directory as the app scripts. Absolute paths hardcoded in `Performance_Reporting_Example_Script_2` (e.g., `C:/Users/WiehanDul/...`) are for standalone script use only and are not used by the Shiny app.

- **`rmaxdd()` approximation** — The `rmaxdd` function in `global.R` is a simplified placeholder that approximates max drawdown distribution using a normal distribution scaled by horizon. It does not implement a true Brownian motion max drawdown distribution. Replace with `MKinfer::rmaxdd()` directly if it is available in your installed version.

- **Traditional fund file** — The file `Amity Performance Reporting Monthly.xlsx` is proprietary and excluded from this repository. Without it, the Traditional Fund, Portfolio Blending, Benchmark Analysis, Sharpe Ratio, and Retirement Planning tabs will not render data.

- **`global.R` debug calls** — The final lines of `global.R` include diagnostic calls (`str()`, `head()`, `summary()`, `colnames()`) referencing objects that may not exist at load time (e.g., `returns_xts_input_clean`, `returns_xts`, `hna_returns_xts`). These will produce warnings on startup but do not affect app functionality.

- **Parallel processing** — The retirement simulation uses `doParallel` and detects available cores automatically (`detectCores() - 1`). On machines with a single core, it falls back to one core. Cluster cleanup (`stopCluster()`) is called after each simulation run.

- **CPI as risk-free rate** — South African CPI is used as the risk-free rate proxy throughout (Sharpe, Sortino, alpha calculations). This is consistent with local multi-asset fund reporting conventions.
