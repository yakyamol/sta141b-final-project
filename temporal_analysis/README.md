# Temporal Patterns in Chicago Crime Records

This analysis compares when recorded incidents occurred on weekdays and weekends in Chicago from 2023 through 2025.

## Figures

- `chicago_crime_weekday_hour.png` shows the average number of incidents for each hour and day of the week. Each cell is averaged over the number of times that weekday occurred during the study period.
- `chicago_crime_type_difference.png` shows which offense types contributed to the weekday–weekend differences at 1 a.m. and 3 p.m. Positive values indicate more incidents on weekends, and negative values indicate more on weekdays.

## Reproducing the analysis

1. Download the CSV from the [Chicago Data Portal](https://data.cityofchicago.org/d/ijzp-q8t2) and save it as `export.csv` in the same folder as the notebook.
2. Install pandas, matplotlib, and seaborn in your Python environment.
3. Open `preprocess_chicago_crimes.ipynb` and run all cells from top to bottom. The notebook filters the data to 2023–2025 and generates both figures.
