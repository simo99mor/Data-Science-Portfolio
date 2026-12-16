# Odense Energy Insights: Can Weather Data Predict Household Heating Consumption?
 
Hourly consumption of Odense households with electric heating or heat pumps (Energinet), combined with local weather observations (DMI), to find out how well weather and calendar information explain consumption.
 
![Python](https://img.shields.io/badge/Python-3-blue)
![scikit-learn](https://img.shields.io/badge/scikit--learn-regression-orange)
![Data](https://img.shields.io/badge/data-Energinet%20%2B%20DMI-informational)
![Status](https://img.shields.io/badge/status-completed-brightgreen)
 
## Key Results
 
- **The best model explains 83.5% of the hourly variation on unseen data** (October to December 2025), with a typical error of 116 kWh per hour. That is 44% lower than a model based on temperature alone.
- **Darkness matters too.** Adding day length and a stronger night-time heating effect cut the error by a further 29%.
- **A simple, interpretable model beat gradient boosting.** With one year of data, the right features mattered more than a more flexible algorithm.
 
<p align="center">
  <img src="images/actual_vs_predicted_test_odense_2025.png" alt="Actual vs predicted daily consumption in the test period for the best model" width="800">
</p>
 
## Why It Matters
 
Knowing how much demand rises per degree of cold, and when during the day, helps grid operators, energy suppliers and municipalities plan capacity. In this model, a day at −5 °C instead of +5 °C means about **13 MWh more consumption** for Odense's electric heating and heat pump households, with the strongest effect at night.
 
## Question
 
Can we explain and predict hourly heating consumption of Odense households with electric heating or heat pumps from weather data, in particular **temperature** and **wind speed**?
 
## Data
 
| Source | Dataset | Scope | Resolution | Size |
|---|---|---|---|---|
| [Energi Data Service](https://www.energidataservice.dk/) (Energinet) | `PrivateConsumptionHeatingHour` | Odense Municipality (code 0461), 2025 | Hourly | 17,520 rows (8,760 hours x 2 heating categories) |
| [DMI](https://www.dmi.dk/friedata/dokumentation/climate-data) (Danish Meteorological Institute) | `mean_temp` and `mean_wind_speed` | Odense (station 06120 (Odense), 2025 | Hourly | 8,760 rows per parameter |
 
Both datasets are retrieved directly from the public APIs; no API key is needed.
 
**Heating categories in the energy data** (Danish labels as in the dataset):
 
| Label | Meaning |
|---|---|
| `Elvarme eller varmepumpe` | Electric heating or heat pump |
| `Andet` | Other: District heating/block heating, central heating with one heating unit, solid and liquid fuel stove, central heating with two heating units, gasradiator. no heating installation, mixed |
 
Only `Elvarme eller varmepumpe` is modelled. Its consumption is strongly seasonal (about 14% of the annual total in January against 4% in July), while the heating consumption of the `Andet` category fluctuates between only 7% to 10% of the annual total.
 
<p align="center">
  <img src="images/monthly_share_by_heating_category_odense_2025.png" alt="Monthly share of annual consumption by heating category" width="700">
</p>
 
## Approach
 
| Notebook | Step | Main output |
|---|---|---|
| [01](notebooks/01_energy_data_exploration.ipynb) | Download, clean and explore the energy data | Hourly consumption of electric heating / heat pump households |
| [02](notebooks/02_weather_data_exploration.ipynb) | Download, clean and explore the weather data | Hourly temperature and wind speed |
| [03](notebooks/03_weather_energy_integration.ipynb) | Merge both sources | One hourly dataset, all 8,760 hours matched one-to-one |
| [04](notebooks/04_weather_energy_model.ipynb) | Feature engineering, modelling and evaluation | Model comparison on a time-based test set |
 
**Evaluation:** models are trained on January to September 2025 (6,551 hours) and tested on October to December 2025 (2,209 hours). A split by date avoids near-identical neighbouring hours ending up in both sets, and mirrors how a model would be used in practice.
 
**Features:**
 
- **Heating degrees** (`HDD`): `max(0, 17 − temperature)`, so temperature only counts below 17 °C.
- **Previous-day temperature** (`Temp24h`).
- **Calendar:** hour of day and weekend.
- **Day length:** hours of daylight in Odense, calculated from the date with the solar declination formula.
- **Night heating** (`HDD_night`): heating degrees during 00:00 to 05:59, when the heating effect is strongest.
 
## Results
 
| Model | Inputs | MAE (kWh) | RMSE (kWh) | R² (test) |
|---|---|---|---|---|
| Baseline | Hourly mean of the training period | 399.1 | 505.8 | −0.97 |
| A | Temperature | 206.3 | 254.5 | 0.50 |
| B | Temperature + wind | 194.3 | 242.9 | 0.55 |
| C | Heating degrees + wind + previous-day temperature + calendar | 163.9 | 202.8 | 0.68 |
| D | Gradient boosting on raw weather and calendar inputs | 205.2 | 241.0 | 0.55 |
| **E** | **C + day length + night heating** | **115.9** | **146.4** | **0.84** |
 
- **In-sample scores were optimistic.** Model A explains 75% of the variation on its own training data, but only 50% on the test period.
- **Gradient boosting overfits.** Model D reaches R² 0.99 on the training months and 0.55 on the test months. Tree models cannot predict beyond the values they were trained on, and the training period is mostly mild.
- **Model E was built from model C's errors.** C under-predicted systematically from mid-November and at night. Day length and night heating target exactly those two patterns, making the model explain 84% of the data in the test set.
 
<p align="center">
  <img src="images/model_comparison_test_odense_2025.png" alt="Daily consumption in the test period: actual vs each model's prediction" width="800">
</p>
 
<p align="center">
  <img src="images/residuals_by_hour_odense_2025.png" alt="Test residuals by hour of day for model C and model E" width="800">
</p>
 
## Limitations
 
- One year of data and one municipality.
- The models use **observed** weather. A real forecast would use weather forecasts, which add their own error.
 
## Future Development
 
- Feed DMI weather forecasts into model E to produce day-ahead forecasts.
- Add holiday indicators (Christmas, New Year) to capture the remaining peaks.
 
## Tech Stack
 
Python, pandas, NumPy, requests, Matplotlib, seaborn, scikit-learn, Parquet, Jupyter.
 
## Repository Structure
 
```
Odense-energy-insights/
├── README.md
├── requirements.txt
├── .gitignore
├── images/
│   ├── daily_consumption_by_heating_category_odense_2025.png
│   ├── monthly_share_by_heating_category_odense_2025.png
│   ├── daily_weather_odense_2025.png
│   ├── model_comparison_test_odense_2025.png
│   ├── actual_vs_predicted_test_odense_2025.png
│   ├── residuals_by_hour_odense_2025.png
│   └── temperature_response_odense_2025.png
└── notebooks/
    ├── 01_energy_data_exploration.ipynb
    ├── 02_weather_data_exploration.ipynb
    ├── 03_weather_energy_integration.ipynb
    └── 04_weather_energy_model.ipynb
```
 
## How to Run
 
1. Clone the repository and move into the project folder:
   ```
   git clone https://github.com/simo99mor/Data-Science-Portfolio.git
   cd Data-Science-Portfolio/Odense-energy-insights
   ```
2. Install the dependencies: `pip install -r requirements.txt`
3. Run the notebooks in `notebooks/` in order (01 to 04), from inside that folder. Notebooks 01 and 02 download the data from the public APIs and cache it under `data/`, which is created on the first run and not tracked in git.
 
## Data Sources
 
- Energy consumption: [Energi Data Service](https://www.energidataservice.dk/), Energinet
- Weather observations: [DMI Open Data](https://www.dmi.dk/friedata/), Danish Meteorological Institute
 
Please refer to each provider's terms of use when reusing the data.
 
