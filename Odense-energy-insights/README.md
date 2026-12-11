# Odense Energy Insights: Can Weather Data Predict Household Heating Electricity Consumption?
 
Hourly electricity consumption of private households in Odense (Energinet) combined with local weather observations (DMI), to find out how well temperature and wind speed explain consumption.
 
![Python](https://img.shields.io/badge/Python-3-blue)
![Status](https://img.shields.io/badge/status-in%20progress-yellow)
![Data](https://img.shields.io/badge/data-Energinet%20%2B%20DMI-informational)
 
> **Project status: in progress.** Data collection, cleaning and exploratory analysis of both datasets are done. Merging the two sources and building the predictive model is the next step (see [Roadmap](#roadmap)).
 
## Question
 
Can we predict private household electricity consumption for heating in Odense from weather data, in particular **temperature** and **wind speed**?
 
## Data
 
| Source | Dataset | Scope | Resolution | Size |
|---|---|---|---|---|
| [Energi Data Service](https://www.energidataservice.dk/) (Energinet) | `PrivateConsumptionHeatingHour` | Odense Municipality (code 461), 2025 | Hourly | 17,520 rows (8,760 hours x 2 heating categories) |
| [DMI](https://www.dmi.dk/friedata/dokumentation/climate-data)  (Danish Meteorological Institute) | `mean_temp` and `mean_wind_speed`, station 06120 (Odense) | 2025 | Hourly | 8,760 rows per parameter |
 
Both datasets are retrieved directly from the public APIs; no API key is needed.
 
**Heating categories in the energy data** (Danish labels as in the dataset):
 
| Label | Meaning |
|---|---|
| `Elvarme eller varmepumpe` | Electric heating or heat pump |
| `Andet` | Other |
 
The energy data also has a `HousingCategory` column, but it holds a single value (`Ukendt`, unknown), so it carries no information.
 
## What I Have Done So Far
 
- **Data retrieval:** wrote a reusable function that downloads DMI observations for one parameter at a time, follows the API's pagination links and converts timestamps to Danish local time (`Europe/Copenhagen`). The energy data is queried through the Energi Data Service API and cached locally as Parquet to avoid repeated calls.
- **Quality checks:** the energy data covers all 365 days of 2025 for both categories. The weather data has no missing values, no duplicated time intervals, and every observation is flagged valid.
- **Transformation:** daily and monthly aggregation of consumption, plus each day's and month's share of the annual total per heating category, which makes the two very different categories comparable.
- **Exploratory analysis:** distributions, time series and seasonal patterns for consumption, temperature and wind speed (key observations below).
 
## Key Observations So Far
 
**Consumption**
 
- The two categories differ enormously in size: households in the `Andet` category use about 27.2 MWh per hour on average, against about 1.0 MWh per hour for electric heating / heat pump households.
- Electric heating and heat pumps are strongly seasonal: roughly 14% of their annual consumption falls in January and about 4% in July. The `Andet` category is much flatter, between roughly 7% and 10% per month.
 
<p align="center">
  <img src="images/daily_consumption_by_heating_category_odense_2025.png" alt="Daily electricity consumption in Odense in 2025 by heating category" width="800">
</p>
 
<p align="center">
  <img src="images/monthly_share_by_heating_category_odense_2025.png" alt="Monthly share of annual consumption by heating category" width="800">
</p>
 
**Weather**
 
- Temperature follows a clear seasonal cycle: monthly averages range from 1.8 °C (February) to 18.1 °C (July), with hourly values between -8.3 °C and 28.9 °C.
- Wind speed is far more irregular: monthly averages stay between 3.5 and 5.1 m/s, with only a weak seasonal pattern.
- In the scatter plot, temperature and wind speed show no obvious relationship, so wind may carry information that temperature alone does not.
 
<p align="center">
  <img src="images/daily_weather_odense_2025.png" alt="Daily median temperature and wind speed in Odense in 2025" width="800">
</p>
 
**Working hypothesis** (not yet tested): the seasonal shape of electric-heating consumption closely resembles the temperature curve, so temperature should be a strong explanatory variable, with wind speed adding complementary information.
 
## Roadmap
 
- [x] Retrieve, clean and explore the energy data
- [x] Retrieve, clean and explore the weather data
- [ ] Merge weather and consumption on a common timestamp
- [ ] Analyse temperature vs consumption and wind speed vs consumption, first visually and then with correlation
- [ ] Build and evaluate a multiple regression model
 
## Tech Stack
 
Python, pandas, requests, Matplotlib, seaborn, Parquet, Jupyter.
 
## Repository Structure
 
```
Odense-energy-insights/
├── README.md
├── requirements.txt
├── .gitignore
├── images/
│   ├── daily_consumption_by_heating_category_odense_2025.png
│   ├── monthly_share_by_heating_category_odense_2025.png
│   └── daily_weather_odense_2025.png
└── notebooks/
    ├── energy_data_exploration.ipynb
    └── weather_data_exploration.ipynb
```
 
## How to Run
 
1. Clone the repository and move into the project folder:
   ```
   git clone https://github.com/<your-username>/Data-Science-Portfolio.git
   cd Data-Science-Portfolio/Odense-energy-insights
   ```
2. Install the dependencies: `pip install -r requirements.txt`
3. Run the notebooks in `notebooks/`: `energy_data_exploration.ipynb` and `weather_data_exploration.ipynb` (they are independent of each other). Each downloads its data from the public API when executed.
 
## Data Sources and Credits
 
- Energy consumption: [Energi Data Service](https://www.energidataservice.dk/), Energinet
- Weather observations: DMI Open Data, Danish Meteorological Institute
 
Please refer to each provider's terms of use when reusing the data.
 