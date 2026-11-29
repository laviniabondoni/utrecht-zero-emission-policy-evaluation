# Utrecht Zero-Emission Zone: Exploratory Policy Evaluation

**Data Science in Public Governance — Assignment 2**

## Policy and hypothesis

Utrecht introduced a zero-emission zone for commercial vans and trucks in the city centre on 1 January 2025. The first six months were a warning period; fines started on 1 July 2025.

**Research question:** How did NO₂ at selected Utrecht roadside monitoring stations change relative to an urban-background station after the zero-emission zone was introduced?

**Hypothesis:** After 1 January 2025, NO₂ at the selected roadside stations decreased relative to the urban-background station.

## Data and analysis

- **Air quality:** Validated hourly NO₂ measurements from RIVM Luchtmeetnet for 2024 and 2025.
- **Roadside stations:** Kardinaal de Jongweg (NL10636) and Constant Erzeijstraat (NL10639).
- **Urban-background comparison:** Utrecht-Griftpark (NL10643).
- **Weather controls:** Daily temperature, wind speed and rainfall from KNMI station De Bilt (260).

Hourly observations are converted into daily averages when at least 18 valid hours are available. The main analysis compares the average log NO₂ level at the two roadside stations with the log level at Griftpark. The model accounts for month and daily weather and uses Newey–West heteroskedasticity- and autocorrelation-consistent standard errors.

## Main finding

The adjusted roadside-to-background NO₂ ratio was estimated to be **9.8% lower** after 1 January 2025 (95% CI: **−12.2% to −7.4%**, p < 0.001; 703 daily observations).

This is a statistically significant relative change, but it is **not proof that the zero-emission zone caused the reduction**. The roadside monitoring stations are outside the regulated zone, and the pre-policy fake-date test is significant for the pooled roadside series (p = 0.029), raising concerns about whether the relative trend was already changing before implementation.

The additional change after fines began in July was not statistically significant (p = 0.148).

## Data sources

- [RIVM Luchtmeetnet open data](https://data.rivm.nl/data/luchtmeetnet/)
- [KNMI daily climate observations](https://www.knmi.nl/nederland-nu/klimatologie/daggegevens)
- [Municipality of Utrecht: environmental and zero-emission zones](https://www.utrecht.nl/wonen-en-leven/gezonde-leefomgeving/luchtkwaliteit/milieuzone-en-zero-emissiezone)
- [Utrecht policy rules for commercial vans and trucks](https://lokaleregelgeving.overheid.nl/CVDR720968)

## Limitations

- Neither roadside monitoring station is inside the regulated zone; the analysis does not measure NO₂ exposure at directly treated locations.
- Only one full pre-policy year (2024) is available, so pre-policy trends cannot be assessed convincingly.
- Vehicle composition, delivery activity, traffic counts and enforcement compliance are not directly measured.
- Weather and month are controlled for, but other local changes and policies may still influence the results.
- PM2.5 is included only as a supplementary outcome and is not a clean placebo.

The findings should therefore be interpreted as suggestive evidence of a relative change in monitored roadside NO₂, not as a definitive causal estimate of the policy's impact.

## Run in Google Colab

1. Open `policy_evaluation.ipynb` in Google Colab.
2. Add the files from the data zip into data/raw (4 csv files and 1 txt file)
3. Select **Runtime → Run all**.
4. The notebook downloads the required RIVM yearly files and KNMI daily weather data if they are not already available in `data/raw/`.
5. Figures are saved in `figures/`.

To install the required packages locally:

```bash
pip install -r requirements.txt
```
