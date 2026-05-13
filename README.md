# A/B Analysis

Statistical A/B test analysis using BigQuery + Python (z-test for proportions).

## Metrics

`add_payment_info`, `add_shipping_info`, `begin_checkout`, `new account` — measured as conversion rates relative to sessions.

## Output

| Segment | File |
|---|---|
| Total | `AB_analysis.csv` |
| By device | `AB_analysis_by_device.csv` |
| By continent | `AB_analysis_by_continent.csv` |

Results include conversion rates, metric change %, z-stat, p-value, and significance flag (p < 0.05).

## Requirements

Google Colab with BigQuery access · `google-cloud-bigquery` · `pandas` · `numpy` · `statsmodels`
