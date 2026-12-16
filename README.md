# Monte Carlo Risk Analysis of a Business Case in R

## Question
A 10-year investment has a positive base-case NPV. How likely is it to lose money once capex overruns, slow ramp-up, demand growth and price drift are treated as uncertain and correlated, which input drives the risk, and how much can we trust the answer?

## Key findings
*(Fill in from your own run — see `reports/report.qmd`.)*

## What is in it
- Simulated history of 80 past projects and 15 years of market data from KNOWN distributions
- Messy raw files: $-thousand units, "3.2 months" and "14 weeks" text, percentages with and without signs, unfinished projects, duplicates, with a cleaning log
- Distribution fitting written from scratch: lognormal, gamma (maximum likelihood via `uniroot`), normal, and Spearman-based Gaussian-copula correlations
- Correlated Monte Carlo of NPV: mean, probability of loss, percentiles and expected shortfall, versus the deterministic base case and versus ignoring correlation
- Comparison with the TRUE distribution's risk (500,000 draws)
- Tornado-style sensitivity, bootstrap of the parameter uncertainty and mitigation scenarios using common random numbers

## Tools
R, dplyr, tibble, Quarto.

## Reproduce
```r
install.packages(c("dplyr", "tibble", "knitr"))
source("R/00_simulate_data.R"); source("R/01_clean_explore.R")
source("R/02_monte_carlo.R"); source("R/03_sensitivity_and_uncertainty.R")
# then render reports/report.qmd
```

## Project structure
```
R/            functions and numbered scripts 00-03
data/raw/     simulated project and market history
data/clean/   cleaned data and results (.rds)
reports/      report.qmd
```

## Limitations
Simulated history; parametric marginals and Gaussian copula; four uncertain inputs; no project/market cross-correlation.
