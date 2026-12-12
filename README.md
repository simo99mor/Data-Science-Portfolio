# Data Science Portfolio
 
Data science projects built on real-world data, from data collection to analysis and modelling. Each project has its own folder with a README. 
 
## Projects
 
| Project | Question | Data | Methods | Status |
|---|---|---|---|---|
| [Odense Energy Insights](Odense-energy-insights/) | Can weather data (temperature, wind speed) predict household heating electricity consumption in Odense? | Energinet (Energi Data Service) and DMI open data APIs | API data collection, data cleaning, time-series aggregation, exploratory analysis, regression (next) | In progress: exploration done, modelling next |
 
### Odense Energy Insights at a Glance
 
- Hourly electricity consumption of private households in Odense (2025), split by heating type, combined with hourly temperature and wind observations from the Odense weather station.
- Electric heating and heat pump households show a strong seasonal pattern (about 14% of annual consumption in January against about 4% in July), a pattern that points to temperature as a candidate predictor.

<p align="center">
  <img src="Odense-energy-insights/images/monthly_share_by_heating_category_odense_2025.png" alt="Monthly share of annual consumption by heating category in Odense" width="700">
</p>


## Tech Stack
 
Python, pandas, NumPy, Matplotlib, seaborn, scikit-learn, TensorFlow/Keras, Jupyter, REST APIs.
 
## Repository Structure
 
```
Data-Science-Portfolio/
├── README.md
└── Odense-energy-insights/
```
 
New projects are added as separate folders.
 
