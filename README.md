# Netflix Dashboard (Exploratory Analysis)

Interactive exploratory data analysis (EDA) and lightweight dashboard built in a Jupyter Notebook using the **Netflix Titles** dataset.

The notebook loads `netflix_titles.csv`, performs basic data cleaning, and generates Plotly visualizations (e.g., Movies vs TV Shows, top countries by number of titles) to summarize the catalog.

## Repository structure

- `netflix_dashboard.ipynb` — Main analysis notebook (data loading, cleaning, and visualizations)
- `netflix_titles.csv` — Source dataset used by the notebook
- `README.md` — Project documentation

## Tech stack

- **Python**
- **Pandas** (data loading + manipulation)
- **NumPy** (numeric utilities)
- **Plotly Express** (interactive charts)
- **Jupyter Notebook** (execution environment)

## Data

Input file: `netflix_titles.csv`

Typical columns in this dataset include:

- `type` (Movie / TV Show)
- `title`
- `director`, `cast`
- `country`
- `date_added`
- `release_year`
- `rating`
- `duration`
- `listed_in` (genres/categories)
- `description`

> Note: The notebook replaces missing values in several columns (director, cast, country, rating, date_added, duration) with the string "NA".

## Notebook workflow (high level)

1. **Import dependencies**
   - `pandas`, `numpy`, `plotly.express`
2. **Load dataset**
   - Reads `netflix_titles.csv` into a DataFrame
3. **Clean data**
   - Fills missing values with "NA" for selected columns
4. **Create visual summaries**
   - Pie chart: **Movies vs TV Shows**
   - Bar chart: **Top 10 countries by number of Netflix titles**


## Output

The notebook renders interactive Plotly charts inline. When run locally, charts open inline in the notebook (and can also be opened in a browser depending on your environment).

## Notes / improvements

Potential future enhancements this project:

- Add notebook sections for:
  - trends over time (titles added per year)
  - ratings distribution
  - genres/categories breakdown
- Export charts to HTML 
- Convert to a full dashboard app 
