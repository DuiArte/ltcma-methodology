# 02 · Risk model

*As of model built 2026-12-13.*

## Volatility: two estimates

| Estimate | How it is built | Column |
|---|---|---|
| 15-year | Standard deviation of the last 15 years of monthly log returns, annualised (× √12). | `volatility_15y_pct` |
| Blended | Volatility from a Ledoit-Wolf-shrunk covariance of monthly returns, blended 50/50 in variance with a long-history volatility for the 11 assets that have one; the other 13 use the shrunk estimate alone. | `volatility_blended_pct` |

The base-case Sharpe ratio in `capital_market_assumptions.csv` is (base-case expected return −
the cash expected return of 3.30%) ÷ the 15-year volatility.

| Asset | 15-year | Blended | Long history blended in |
|---|---:|---:|:---:|
| US LargeCap | 13.87% | 13.34% | yes |
| US SmallCap | 18.84% | 19.18% | no |
| Mexico Eq | 22.54% | 21.82% | no |
| Brazil Eq | 31.69% | 31.05% | no |
| China Eq | 22.37% | 22.70% | no |
| Japan Eq | 13.93% | 16.45% | yes |
| UK Eq | 15.06% | 16.05% | yes |
| France Eq | 17.57% | 17.24% | yes |
| EM Eq | 17.02% | 18.75% | yes |
| DM exUS Eq | 14.37% | 15.35% | yes |
| US Cash TBill | 0.56% | 3.38% | yes |
| US Treas Interm | 6.23% | 7.52% | yes |
| US Treas Long | 13.01% | 15.13% | yes |
| US TIPS | 5.02% | 5.99% | no |
| US IG Corp | 7.44% | 7.92% | yes |
| US HighYield | 6.98% | 7.66% | no |
| EM USD Sov | 9.31% | 9.66% | no |
| EM Local Debt | 10.84% | 10.82% | no |
| Global Agg exUS | 4.03% | 5.34% | no |
| Mexico Govt Local | 15.13% | 14.69% | no |
| US REITs | 16.69% | 16.85% | no |
| Global REITs exUS | 15.95% | 15.42% | no |
| Commodities | 17.31% | 17.28% | no |
| Gold | 16.30% | 18.86% | yes |

## Correlation: two matrices

- **`correlation_ledoit_wolf.csv`**: the correlation implied by a Ledoit-Wolf-shrunk covariance
  of monthly returns over the window in which all 24 assets have data. Shrinkage
  pulls noisy pairwise estimates toward a structured target and keeps the matrix
  well-conditioned.
- **`correlation_sample_15y.csv`**: the plain sample correlation of the same 15 years of monthly
  log returns used for the 15-year volatility.

Both are published to two decimals.
