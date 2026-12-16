# Data Science Portfolio

Data science projects built on real-world data, from data collection to analysis and modelling. Each project has its own folder with a README.

## Projects

| Project | Question | Data | Methods | Status |
|---|---|---|---|---|
| [Odense Energy Insights](Odense-energy-insights/) | Can weather data predict the hourly heating consumption of Odense households with electric heating or heat pumps? | Energinet (Energi Data Service) and DMI open data APIs | API data collection, data cleaning, exploratory analysis, feature engineering, linear regression, gradient boosting, time-based train/test evaluation | Completed |
| [EEG Motor Imagery Classification](https://github.com/simo99mor/EEG-motor-imagery-classification) | Can recurrent neural networks tell left-hand from right-hand motor imagery in EEG from stroke patients they have never seen? | Public EEG dataset of 50 acute stroke patients (Liu et al., *Scientific Data*, 2024) | Signal segmentation, subject-wise stratified split, PCA and t-SNE, RNN / LSTM / GRU in TensorFlow/Keras | Completed (separate repository) |

### Odense Energy Insights at a Glance

- Hourly consumption of Odense households with electric heating or heat pumps (2025), combined with hourly temperature and wind observations from the Odense weather station.
- **The best model explains 83.5% of the hourly variation on unseen data** (October to December 2025), with a typical error of 116 kWh per hour: 44% lower than a model based on temperature alone.
- Modelling temperature as heating degrees, and adding day length and a stronger night-time heating effect, made the difference.
- A simple, interpretable linear model beat gradient boosting: with one year of data, the right features mattered more than a more flexible algorithm.

<p align="center">
  <img src="Odense-energy-insights/images/actual_vs_predicted_test_odense_2025.png" alt="Actual vs predicted daily consumption in the test period for the best model" width="800">
</p>

### EEG Motor Imagery at a Glance

- Cross-subject benchmark: models are always tested on patients they never saw during training (30 / 10 / 10 patients for train / validation / test).
- Larger recurrent models reach 80-90% training accuracy but stay near the 50% chance level on new patients (49.4% test accuracy for the reference LSTM). The project explains why and lists concrete next steps, such as frequency-band features and Common Spatial Patterns.

## Tech Stack

Python, pandas, NumPy, requests, Matplotlib, seaborn, scikit-learn, TensorFlow/Keras, MNE-Python, Parquet, Jupyter, REST APIs.

## Repository Structure

```
Data-Science-Portfolio/
├── README.md
└── Odense-energy-insights/
```

New projects are added as separate folders. The EEG project lives in [its own repository](https://github.com/simo99mor/EEG-motor-imagery-classification).
