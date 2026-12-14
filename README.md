# Data Science Portfolio
 
Data science projects built on real-world data, from data collection to analysis and modelling. Each project has its own folder with a README. 
 
## Projects
 
| Project | Question | Data | Methods | Status |
|---|---|---|---|---|
| [Odense Energy Insights](Odense-energy-insights/) | Can weather data (temperature, wind speed) predict household heating electricity consumption in Odense? | Energinet (Energi Data Service) and DMI open data APIs | API data collection, data cleaning, time-series aggregation, exploratory analysis, linear and multiple regression | In progress: first models done (R² 0.78), out-of-sample evaluation next |
| [EEG Motor Imagery Classification](https://github.com/simo99mor/EEG-motor-imagery-classification) | Can recurrent neural networks tell left-hand from right-hand motor imagery in EEG from stroke patients they have never seen? | Public EEG dataset of 50 acute stroke patients (Liu et al., *Scientific Data*, 2024) | Signal segmentation, subject-wise stratified split, PCA and t-SNE, RNN / LSTM / GRU in TensorFlow/Keras | Completed (separate repository) |
 
### Odense Energy Insights at a Glance
 
- Hourly electricity consumption of private households in Odense (2025), split by heating type, combined with hourly temperature and wind observations from the Odense weather station.
- Electric heating and heat pump households show a strong seasonal pattern (about 14% of annual consumption in January against about 4% in July), a pattern that points to temperature as a candidate predictor.
- A linear regression on temperature alone explains about 75% of the hourly variation in heating consumption (R² 0.752). Adding wind speed raises this to 0.777 and cuts the average error by about 5%.

<p align="center">
  <img src="Odense-energy-insights/images/monthly_share_by_heating_category_odense_2025.png" alt="Monthly share of annual consumption by heating category in Odense" width="700">
</p>


### EEG Motor Imagery at a Glance

- Cross-subject benchmark: models are always tested on patients they never saw during training (30 / 10 / 10 patients for train / validation / test).
- Larger recurrent models reach 80-90% training accuracy but stay near the 50% chance level on new patients (49.4% test accuracy for the reference LSTM). The project explains why and lists concrete next steps, such as frequency-band features and Common Spatial Patterns.

## Tech Stack
 
Python, pandas, NumPy, Matplotlib, seaborn, scikit-learn, TensorFlow/Keras, MNE-Python, Jupyter, REST APIs.
 
## Repository Structure
 
```
Data-Science-Portfolio/
├── README.md
└── Odense-energy-insights/
```
 
New projects are added as separate folders. The EEG project lives in [its own repository](https://github.com/simo99mor/EEG-motor-imagery-classification).
 
