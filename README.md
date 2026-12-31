# Cardiovascular Health Data Mining

An exploratory study of cardiovascular health using NHANES 2017–2018 data and Apriori association rule mining.

## Authors

- Md Sharuf Hossain
- Khadiza Tul Kobra

## Research Overview

This project examines demographic, clinical, behavioral, and socioeconomic characteristics associated with reported cardiovascular conditions.

Twelve NHANES data components were integrated, producing 9,235 records. A subset of 2,000 imputed records was subsequently used for frequent pattern mining.

## Key Findings

- Higher median BMI and systolic blood pressure were observed among CVD-positive records.
- The median poverty-income ratio was lower among CVD-positive records.
- Association rules revealed strong co-occurrence among reported cardiovascular conditions.

## Exploratory Analysis

![Cardiovascular conditions](figures/cvd-condition-counts.png)

![Systolic blood pressure](figures/systolic-bp-by-cvd.png)

## Frequent Pattern Mining

![Frequent cardiovascular itemsets](figures/frequent-cvd-itemsets.png)

## Research Contributions

- **Md Sharuf Hossain:** Data integration, preprocessing, missing-value analysis, and exploratory analysis.
- **Khadiza Tul Kobra:** Feature engineering, transaction encoding, Apriori association mining, and report integration.

## Dataset

[NHANES 2017–2018 — CDC](https://wwwn.cdc.gov/nchs/nhanes/search/DataPage.aspx?Cycle=2017-2018)

## Reproducibility

Install the required Python packages:

    pip install pandas numpy matplotlib seaborn mlxtend jupyter

Download the required NHANES files into the health_data/ directory and open cardiovascular_health.ipynb.

## Research Report

See the [complete research report](REPORT.md) for methodology, results, interpretation, limitations, and references.

The findings are exploratory and do not establish causality or nationally representative disease prevalence.
