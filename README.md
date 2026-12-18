# world-cities
# World Cities Explorer

A small interactive data exploration project built with Python and Streamlit. It contains a world cities dashboard and a separate California housing dashboard.

## World Cities Dashboard

The main app lets users:

- Filter cities by minimum population, capital type, and country
- View the filtered cities on a map
- Browse city, country, and population data
- Compare the **sum of listed city populations** by country in a bar chart

The dashboard uses the included `worldcities.csv` file. Population values in this file are expressed in millions.

## California Housing Dashboard

A separate app in `app-housing.py` explores the included `housing.csv` file. Users can filter records by minimum median house value, proximity to the ocean, and income level. The app displays the filtered locations on a map and a distribution of median house values.

## Run locally

```bash
pip install -r requirements.txt
streamlit run Home.py
```

To open the separate housing dashboard:

```bash
streamlit run app-housing.py
```

## Tools

Python · Streamlit · pandas · Matplotlib

## Notes

The charts describe the CSV files included in this repository. The country chart sums the populations of cities **present in the dataset**; it does not represent each country's total population.
