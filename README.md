# Utrecht Zero-Emission Zone: Exploratory Policy Evaluation

**Data Science in Public Governance — Assignment 2**

This project examines how nitrogen dioxide (NO₂) concentrations at selected road-side monitoring stations in Utrecht changed relative to an urban-background station after the city's zero-emission zone for commercial vans and trucks was introduced on 1 January 2025.

> **Interpretation warning:** The selected road-side monitoring stations are not inside the regulated zone. The analysis therefore describes a relative change in monitored road-side NO₂; it does not identify the causal effect of the zone on air quality inside the zone.

## Research question

How did NO₂ at selected Utrecht road-side monitoring stations change relative to the urban-background station after the zero-emission zone was introduced?

## Data and method

- **Air quality:** RIVM Luchtmeetnet validated hourly NO₂ and PM2.5 observations for 2024 and 2025.
- **Weather:** KNMI daily temperature, wind speed and rainfall at De Bilt (station 260).
- **Stations:** Kardinaal de Jongweg (NL10636), Constant Erzeijstraat (NL10639), Griftpark (NL10643), plus alternative comparison stations at Breukelen-Snelweg (NL10641) and Cabauw-Wielsekade (NL10644).
- **Analysis:** Hourly measurements are converted into daily averages using a minimum of 18 valid hours. The main model analyses the daily log ratio of road-side NO₂ to Griftpark NO₂, with month and weather controls and Newey–West HAC standard errors.

## Preliminary results

After correcting the time-zone conversion to use `Europe/Amsterdam`, the adjusted road-side/background NO₂ ratio is estimated to be **9.8% lower** after 1 January 2025 (95% CI: −12.1% to −7.4%; p < 0.001).

The additional change after fines began in July is not statistically significant (p = 0.143). The pre-policy fake-date test is significant for the pooled road-side series (p = 0.029), which raises concerns about the assumption that the relative trend would otherwise have remained stable.

These are suggestive associations, not definitive causal evidence that the policy caused the reduction.

## Repository structure

```text
.
├── policy_evaluation.ipynb
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   ├── raw/          # Downloaded source files; excluded from Git
│   └── processed/    # Filtered station-level caches; excluded from Git
├── docs/
│   ├── audit_notes.md
│   └── conceptual_model.mmd
└── figures/
    ├── fig1_monthly_no2.png
    ├── fig2_daily_ratio.png
    └── fig3_effects.png
```

## Run in Google Colab

1. Open `policy_evaluation.ipynb` from this GitHub repository in Google Colab.
2. Run **Runtime → Run all**.
3. The notebook downloads the required RIVM yearly files and KNMI daily weather data when they are not already present in `data/raw/`.
4. Filtered source data are cached under `data/processed/`; figures are written to `figures/`.

Install local dependencies with:

```bash
pip install -r requirements.txt
```

## Data sources

- [RIVM Luchtmeetnet open data](https://data.rivm.nl/data/luchtmeetnet/)
- [KNMI daily climate observations](https://www.knmi.nl/nederland-nu/klimatologie/daggegevens)
- [Municipality of Utrecht: environmental and zero-emission zones](https://www.utrecht.nl/wonen-en-leven/gezonde-leefomgeving/luchtkwaliteit/milieuzone-en-zero-emissiezone)
- [Utrecht 2025 policy rules for commercial vans and trucks](https://lokaleregelgeving.overheid.nl/CVDR720968)

## Reproducibility and data policy

Large raw CSV files are not committed to this repository. The notebook retrieves them from the public RIVM and KNMI sources. The original uploaded raw data files were preserved unchanged during the audit; all transformations are performed in the notebook and cached separately.

## Limitations

- The selected road-side stations are outside the regulated area.
- Only one full pre-policy year (2024) is available.
- Vehicle composition, delivery activity, traffic counts and enforcement compliance are not directly measured.
- The pooled pre-policy fake-date test is statistically significant.
- PM2.5 is a supplementary outcome, not a clean placebo.
