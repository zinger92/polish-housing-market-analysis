# Polish Housing Market Analysis

## Dashboard Preview

![Dashboard Preview](dashboard_housing_market.png)

## Project Overview

This project analyzes residential property prices across Warsaw, Kraków, and Poznań using publicly available housing datasets from Kaggle. The analysis focuses on:
- city-level pricing differences,
- district-level market structure,
- price per m2 dynamics,
- key residential pricing drivers.


## Data Source
The analysis is based on publicly available housing datasets from Kaggle:
- House prices in Poland: https://www.kaggle.com/datasets/dawidcegielski/house-prices-in-poland
- Warsaw Flat Prices (September 2022): https://www.kaggle.com/datasets/oleksandrarsentiev/warsaw-pl-flat-prices-sept-2022/data


## Key variables:

- Total apartment price (PLN)
- Price per m2 (PLN)
- Apartment size (m2)
- Number of rooms
- Floor level
- City and district identifiers


## Business Questions:
The analysis addresses the following key questions:

- How do residential prices differ across major Polish cities?
- How does price per m2 vary between cities and districts?
- Which districts command the highest price premiums within each city?
- How do apartment size, number of rooms, and floor level relate to pricing?
- Which numerical features show the strongest associations with property prices?


## Key Findings

- Warsaw records the highest property prices across all analyzed market segments.
- Poznań remains the most affordable housing market.
- High-demand districts sustain Warsaw’s pricing premium.
- Apartment size remains the strongest driver of total property valuation.
- Price per m2 dynamics diverge across city markets and apartment sizes.
- Room count alone does not determine higher price per m2 levels.
- Floor level shows relatively limited standalone pricing impact.
- Ground-floor apartments are consistently priced lower.


## Data Limitations

- The datasets required preprocessing due to missing and inconsistent values.
- District labels for part of the Warsaw dataset were derived from address data.
- Selected records contained unrealistic pricing values and were removed during data cleaning.
- Some features, including floor level and geographic coordinates, were incomplete across datasets.


## Tools

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- GeoPandas
- SQLite / SQL
- SQLAlchemy
- Tableau


## Repository Structure

- `project_6.ipynb` — main analysis notebook
- `data/` — raw datasets, cleaned datasets, SQLite databases, .geojson and .json files, and unresolved district records
- `plots/` — exported visualizations
- `README.md` — project documentation
- `requirements.txt` — project dependencies
- `tableau_housing_market.twb` - Tableau dashboard