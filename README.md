# Airbnb Data Analysis

An exploratory data analysis (EDA) of Airbnb listings data using Python, covering data cleaning, missing-value handling and visualization.

## Dataset

- File: `airbnb_combined.csv`
- Original size: 3,818 listings and 101 columns
- Includes host details, location, property type, room type, reviews, availability and calendar prices

## Tools Used

- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Jupyter Notebook (VS Code)
- Tableau Public

## Data Cleaning Steps

1. Checked missing values per column and visualized them with a heatmap
2. Dropped columns with more than 50% missing values
3. Checked missing values per row and removed rows missing calendar/price data (about 25% nulls)
4. Filled remaining numeric nulls with the median and text nulls with "Unknown"

## Analysis and Visualizations

- Price distribution of listings
- Price comparison by room type
- Top 10 most expensive neighbourhoods
- Correlation heatmap of numeric features

## Tableau Dashboard

An interactive dashboard built in Tableau Public from the cleaned data:
[View the dashboard on Tableau Public](PASTE-YOUR-TABLEAU-LINK-HERE)

## Key Insights

- _Add your findings here, e.g. which room type is most expensive, which neighbourhood has the highest prices, and which features are most related to price._

## How to Run

```bash
git clone https://github.com/mtouseefahmed/airbnb-data-analysis.git
cd airbnb-data-analysis
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook airbnb_data_analysis.ipynb
```

## Author

**Touseef Ahmed**
Mathematics graduate | Data Analysis with Python
[GitHub](https://github.com/mtouseefahmed)
