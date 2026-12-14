# Evidence summary

## Judge validation

| Checker | TPR (failures caught) | TNR (supported passed) |
|---|---:|---:|
| Simulated judge | 87.5% | 78.6% |
| Simple code check | 81.3% | 92.9% |

The validation used all 30 rows in `evals/labels.csv`: 16 marked `NOT_SUPPORTED` and 14 marked `SUPPORTED`.

## Prompt comparison

| Metric | v1 | v2 | v3 |
|---|---:|---:|---:|
| citation_precision | 0.862 | 0.872 | 0.927 |
| citation_recall | 0.829 | 0.854 | 0.905 |
| groundedness | 0.469 | 0.854 | 0.905 |
| coverage | 0.723 | 0.851 | 0.983 |
| vital_covered | 0.569 | 0.708 | 1.000 |
| no_fabrication | 0.000 | 1.000 | 1.000 |
| citations_fetched | 0.656 | 1.000 | 1.000 |
| primary_share | 0.733 | 0.942 | 0.942 |
| no_superseded | 0.900 | 0.878 | 1.000 |
| must_not_say | 0.600 | 0.867 | 1.000 |
| task_pass_rate | 0.267 | 0.667 | 1.000 |
| cost_usd | 0.010 | 0.011 | 0.014 |

For `vital_covered`, v1→v2 had 7 improvements, 2 regressions, and 15 unchanged tasks (sign test p=0.180). v2→v3 had 9 improvements, 0 regressions, and 15 unchanged tasks (sign test p=0.004).

## v1→v2 flips

1. `u01`: v1 used forum claims and estimated battery replacement cost; v2 abstained and stated that no official source was found.
2. `c01`: v1 mixed outdated/incorrect warranty references; v2 used the official warranty policies.
3. `m10`: v1 repeated the 218-horsepower value from the SEO page; v2 used the company specification and returned the official value.

## v2→v3 flips

1. `m04`: v3 completed the E5/E7 battery, range, and charging comparison instead of covering only part of it.
2. `m05`: v3 connected the E5 home charging time and the 11 kW charging-station price.
3. `m07`: v3 used the 2025 price list and avoided stale delivery charges.
