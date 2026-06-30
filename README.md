# The Effect of Sugar Tax: Analysis

A Python analysis of how beverage prices changed in Berkeley, California after the city introduced its sugar-sweetened beverage tax in 2015 — built on the data and research design from Silver et al. (2017).

## Overview

In March 2015, Berkeley became the first U.S. city to implement a tax on sugar-sweetened beverages. This project explores store-level price data collected before and after the tax took effect, asking two main questions:

- Did prices for taxed beverages rise relative to untaxed ones, and were those changes statistically significant?
- Did the price increase differ by store type (large supermarkets, small supermarkets, pharmacies, gas stations)?

The notebook works through the full pipeline: cleaning and typing the raw data, building frequency and summary tables, visualizing price changes by store type, running paired and unpaired t-tests to check significance, and tracking average prices over time with a second dataset.

## Tools used

- **pandas / numpy** — data cleaning, reshaping, and aggregation (pivot tables throughout)
- **seaborn / matplotlib** — bar charts and time series visualizations
- **pingouin** — t-tests for comparing price changes across groups

## Repository structure

```
the-effect-of-sugar-tax-analysis/
├── The effect of a sugar tax analysis.ipynb   # Main analysis notebook
├── requirements.txt                            # Python dependencies
├── data/
│   ├── Dataset Project 3.xlsx                  # Store-level price survey
│   └── public_use_weighted_prices2.dta         # Monthly average price panel
└── README.md
```

## Getting started

1. Clone the repo:
   ```bash
   git clone https://github.com/Bonelesscow1/the-effect-of-sugar-tax-analysis.git
   cd the-effect-of-sugar-tax-analysis
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Open the notebook:
   ```bash
   jupyter notebook "The effect of a sugar tax analysis.ipynb"
   ```

## Data

This analysis uses two datasets, both included in the `data/` folder:

- **`Dataset Project 3.xlsx`** — store-level price observations for taxed and untaxed beverages across store types in Berkeley, collected in December 2014, June 2015, and March 2016.
- **`public_use_weighted_prices2.dta`** — monthly average beverage prices by month, location (Berkeley vs. non-Berkeley), and tax status, originally sourced from the [Global Food Research Program](https://www.globalfoodresearchprogram.org/wp-content/uploads/2021/10/Berkeley_data.zip).

## Key results

- Average prices for taxed beverages rose more than untaxed beverages between December 2014 and June 2015, with the effect concentrated in large supermarkets.
- Paired t-tests confirm the price increase for taxed beverages in large supermarkets is statistically significant (p < 0.001).
- The difference between taxed and untaxed price changes (≈1.02 cents/oz) is also statistically significant (p = 0.002), consistent with the tax being passed through to shelf prices.

## Source & credits

Data and research design: Silver, L.D. et al. (2017), *Changes in Prices, Sales, Consumer Spending, and Beverage Consumption One Year After a Tax on Sugar-Sweetened Beverages in Berkeley, California, US*, PLOS Medicine. [https://doi.org/10.1371/journal.pmed.1002283](https://doi.org/10.1371/journal.pmed.1002283)

Project structure adapted from CORE Econ's *Doing Economics* (Empirical Project 3), reimplemented here using pandas pivot tables and seaborn rather than the original crosstab/lets-plot approach.
