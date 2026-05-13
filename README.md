# A/B Analysis

Jupyter notebook for statistical A/B test analysis using BigQuery data and Python.

## Overview

The notebook queries session, event, order, and account data from BigQuery, then runs **z-test for proportions** across multiple metrics and segments to determine statistical significance of A/B test results.

## Metrics Analyzed

- `add_payment_info`
- `add_shipping_info`
- `begin_checkout`
- `new account`

All metrics are measured as **conversion rates** relative to total sessions.

## Segmentation

Analysis is performed at three levels:

| Level | File |
|---|---|
| Total (all users) | `AB_analysis.csv` |
| By device | `AB_analysis_by_device.csv` |
| By continent (Americas, Europe, Asia) | `AB_analysis_by_continent.csv` |

## Output Columns

Each CSV includes: `conversion_rate_group1`, `conversion_rate_group2`, `metric_change`, `z_stat`, `p_value`, `is_significant` (p < 0.05).

## Requirements

- Google Colab (with authenticated BigQuery access)
- `google-cloud-bigquery`, `pandas`, `numpy`, `statsmodels`
