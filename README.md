# California Housing: Exploratory Data Analysis

An exploration of the California Housing Prices dataset using pandas and Matplotlib, looking at what relates to median house value across California districts.

## Dataset

[California Housing Prices](https://www.kaggle.com/datasets/camnugent/california-housing-prices) from Kaggle.

- 20,640 rows, one per district
- 10 columns: 9 numeric and 1 categorical (`ocean_proximity`)
- `total_bedrooms` has 207 missing values

The notebook downloads the data on the first run and reuses the local `housing.csv` afterwards.

## What’s Covered

- Data inspection with `info()`, `head()`, `describe()` and `value_counts()`
- Histograms of all numeric features
- Geographic scatter plot, with population as dot size and house value as colour
- Correlation analysis and a scatter matrix
- Feature engineering: rooms per household, bedroom ratio and people per household

## Key Findings

| Feature | Correlation with median house value |
|---|---|
| `median_income` | 0.69 |
| `bedroom_ratio` (engineered) | -0.26 |
| `rooms_per_house` (engineered) | 0.15 |
| `total_rooms` | 0.13 |

- Median income has the strongest linear relationship with house value.
- The engineered `bedroom_ratio` is more informative than `total_rooms` or `total_bedrooms` alone.
- Higher-priced districts are concentrated along the coast.
- House values appear to be capped at about $500,000, which may affect future modelling.

## Getting Started

```bash
git clone https://github.com/RojinBimb/Data-Visualization-Using-Matplotlib-and-Seaborn.git
cd Data-Visualization-Using-Matplotlib-and-Seaborn
pip install numpy pandas matplotlib kagglehub jupyterlab
jupyter lab
```

Then open the notebook and run the cells in order.

## Tools

Python, pandas, NumPy, Matplotlib, KaggleHub, JupyterLab

## Next Steps

- Handle missing values in `total_bedrooms`
- Encode `ocean_proximity`
- Add Seaborn visualizations
- Train and evaluate a regression model
