# Notebook audit notes

## Changes made

1. Corrected RIVM timestamp handling. The original notebook converted all timestamps using a fixed UTC+1 shift. RIVM timestamps contain the Dutch UTC offset, including summer time. The revised notebook converts to `Europe/Amsterdam` before assigning the local calendar date.
2. Separated raw source data (`data/raw/`) from processed station-level cache files (`data/processed/`).
3. Clarified the policy description: the zone began on 1 January 2025, with warnings during the first six months and fines from 1 July. Transitional access rules and exemptions apply to some commercial vehicles.
4. Reframed the statistical design as an exploratory relative time-series comparison. The selected road-side stations are not inside the regulated zone, so they are not directly exposed treatment units.
5. Clarified that the PM2.5 analysis is a supplementary outcome, not a clean placebo test.
6. Added integrity checks for duplicate station-date observations and the study period.
7. Improved p-value formatting and interpretation.
8. Added a more complete conceptual model and explicit causal limitations.

## Re-execution and cross-check

The revised notebook was executed from top to bottom using the uploaded 2024 and 2025 RIVM NO2/PM2.5 files and the uploaded KNMI De Bilt data. The custom Newey–West HAC estimator was cross-checked against `statsmodels` and returned the same coefficient and standard error for the main model.

## Corrected main results

- Main road-side/background NO2 ratio change after 1 January 2025: −9.8%.
- 95% confidence interval: −12.1% to −7.4%.
- p < 0.001.
- Additional estimated change after fines began: not statistically significant, p = 0.143.
- Pooled pre-policy fake-date test: p = 0.029.
- Constant Erzeijstraat pre-policy fake-date test: p = 0.001.

## Interpretation

The post-policy relative NO2 change is statistically significant, but the design cannot establish that the zero-emission zone caused it. The selected road-side stations are outside the regulated area, the pre-policy period is only one year, and the pooled pre-policy fake-date test is significant. The result should be described as suggestive evidence of a relative change in monitored road-side NO2, not a definitive estimate of policy impact.

## Data preservation

The original uploaded RIVM and KNMI source files were not modified. Processed cache files and figures are generated separately by the notebook.
