# Religion in Germany, 2036

Sociology homework – Kyiv School of Economics

**Research question:** What will religion in Germany look like in 2036 in terms of believing, belonging and practice?

## Data

The analysis uses the World Values Survey Trend File 1981–2022, version 4.1. Germany is represented by four survey waves: 1997, 2006, 2013 and 2018, with 7,664 respondents in total.

## Methodology

- Believing: belief in God.
- Belonging: belonging to a religious denomination.
- Practice: attending religious services at least once a month.

The percentages are calculated using survey weights. Respondents are divided into five birth cohorts. A linear regression model is used for forecasting, and its accuracy is tested by predicting the 2018 survey results using earlier data.

## Forecast for 2036

| Dimension | Forecast range |
|---|---:|
| Believing | 28.48–81.75% |
| Belonging | 42.33–90.13% |
| Practice | 15.38–23.43% |

The ranges represent different possible scenarios rather than statistical confidence intervals.

## Repository contents

- `religion_germany_2036.ipynb` – Python notebook with the analysis.
- `wave_results.csv` – results by survey year.
- `cohort_results.csv` – results by birth cohort and survey year.
- `backcast_results.csv` – model accuracy test.
- `forecast_2036.csv` – forecast results.
- PNG files – charts and visualisations.
- `scenario_2036.md` – one-page scenario.
- `AI_log.md` – AI-use documentation.
- `MY_FORECAST.md` – personal forecast.

## Limitations

I attempted to register with GESIS several times using different email addresses, but technical problems prevented me from accessing the EVS dataset. Therefore, this analysis uses WVS data only.

The model is based on a limited number of survey waves and does not directly account for future demographic changes or migration.

## Data source

World Values Survey Trend File (1981–2022), version 4.1.0.

https://doi.org/10.14281/18241.27

https://www.worldvaluessurvey.org/WVSEVStrend.jsp

The original dataset is not included in this public repository because redistribution is prohibited by the data conditions of use.

## How to run

Download the WVS Trend File in Stata ZIP format from the official website, open the notebook in Google Colab, run the cells in order and upload the dataset when requested.
