# UN Global Water Data (2012–2022) - Exploratory Data Analysis (EDA)

## Overview

This project performs a comprehensive exploratory data analysis (EDA) on the UN Global Water Data dataset spanning 2012–2022. The analysis explores water access indicators across different regions, time periods, and demographics using statistical and visualization techniques.

## Dataset

- **Source**: UN Global Water Data (water.csv)
- **Key Columns**:
  - `REF_AREA`: Region/Country code
  - `INDICATOR`: Water access indicator (e.g., handwashing facility access)
  - `SEX`: Gender category (_T for total, or specific genders)
  - `TIME_PERIOD`: Year (2012-2022)
  - `OBS_VALUE`: Observed value (percentage or count)
- **Size**: Large dataset with multiple records per region/indicator/year combination

## Analysis Steps

### 1. Data Loading & Cleaning
- Load CSV data into pandas DataFrame
- Remove entirely null columns
- Drop rows with missing `OBS_VALUE`
- Convert `TIME_PERIOD` to int and `OBS_VALUE` to float

### 2. Descriptive Statistics
- Calculate mean, median, mode, quartiles, IQR for `OBS_VALUE`
- Generate summary statistics using `.describe()`

### 3. Data Normalization & Transformation
- Check skewness of `OBS_VALUE`
- Apply Min-Max normalization and Z-score standardization
- Apply log transformation if skewness > 1
- Compare distributions with histograms

### 4. Univariate & Bivariate Analysis
- Analyze distribution and relationships between variables
- Create visualizations for patterns and outliers

### 5. OLAP-style Aggregations
- Perform groupby operations: `REF_AREA × INDICATOR × TIME_PERIOD`
- Create pivot tables for multi-dimensional analysis
- Compare gender differences where applicable

### 6. Key Visualizations
- Generate 4-5 core graphs for insights

### 7. Insights & Conclusion
- Summarize trends, patterns, and recommendations

## Generated Graphs

### 1. Normalization Histograms (`normalization_histograms.png`)
Four subplots showing the distribution of `OBS_VALUE`:
- **Raw OBS_VALUE**: Original data distribution
- **Min-Max Normalized**: Scaled to 0-1 range
- **Z-score Standardized**: Mean=0, Std=1
- **Log Transformed**: Applied if data is skewed (>1 or <-1)

*Purpose*: Compare how transformations affect the data distribution for better modeling.

### 2. Boxplot by REF_AREA (`boxplot_ref_area.png`)
Boxplot showing `OBS_VALUE` distribution for top 10 regions by record count.
- X-axis: Region codes
- Y-axis: OBS_VALUE
- Shows median, quartiles, outliers

*Purpose*: Identify variation and outliers across regions.

### 3. Access Levels Histogram (`access_levels_hist.png`)
Histogram of discretized `OBS_VALUE` into three bins:
- Low, Medium, High access levels
- Shows percentage distribution

*Purpose*: Understand the overall distribution of water access categories.

### 4. Correlation Heatmap (`correlation_heatmap.png`)
Heatmap showing correlation coefficients between all numeric columns.
- Color-coded from -1 (negative correlation) to +1 (positive correlation)
- Includes `TIME_PERIOD`, `OBS_VALUE`, and transformed versions

*Purpose*: Identify relationships between variables, e.g., how values change over time.

### 5. Scatter Plot over Time (`scatter_time_obs.png`)
Scatter plot of `OBS_VALUE` vs `TIME_PERIOD`.
- X-axis: Year
- Y-axis: OBS_VALUE
- Points represent individual data records

*Purpose*: Visualize raw data points and identify temporal patterns or clusters.

### 6. Average OBS_VALUE Line Plot (`yearly_avg_line.png`)
Line plot showing average `OBS_VALUE` by year.
- X-axis: Year
- Y-axis: Average OBS_VALUE
- Connected points show trend over time

*Purpose*: Track global water access trends year-over-year.

### 7. Gender Comparison Line Plot (`sex_comparison.png`) - *Conditional*
If gender data is available and varied:
- Line plot of average `OBS_VALUE` by `SEX` over time
- Different lines for each gender category

*Purpose*: Analyze gender disparities in water access.

### 8. Stacked Bar Chart by Year (`stacked_access_year.png`)
Stacked bar chart showing count of access levels by year.
- X-axis: Year
- Y-axis: Count of records
- Stacked bars: Low, Medium, High access levels

*Purpose*: Visualize how access level distribution changes over time.

### 9. Boxplot by INDICATOR (`boxplot_indicator.png`)
Boxplot of `OBS_VALUE` for top 5 indicators by frequency.
- X-axis: Indicator codes
- Y-axis: OBS_VALUE

*Purpose*: Compare distributions across different water access indicators.

### 10. Top 5 Regions Trend (`top5_regions_trend.png`)
Line plot showing average `OBS_VALUE` trends for top 5 regions by overall average.
- X-axis: Year
- Y-axis: Average OBS_VALUE
- Separate lines for each region

*Purpose*: Compare regional progress in water access over time.

## Files

- `water_eda.ipynb`: Jupyter notebook with interactive analysis
- `water_eda.py`: Python script for automated execution
- `water.csv`: Input dataset (not included in repo)
- `README.md`: This documentation

## Dependencies

- pandas
- numpy
- matplotlib
- seaborn
- scipy
- scikit-learn

Install with: `pip install pandas numpy matplotlib seaborn scipy scikit-learn`

## How to Run

### Jupyter Notebook
1. Open `water_eda.ipynb` in Jupyter
2. Run cells sequentially

### Python Script
1. Ensure `water.csv` is in the same directory
2. Run: `python water_eda.py`
3. View console output and generated PNG files

## Key Insights

- **Global Trends**: Water access shows [specific trends based on data analysis]
- **Regional Variations**: Top-performing regions vs. those needing improvement
- **Gender Analysis**: [Differences observed or not applicable]
- **Temporal Patterns**: Year-over-year changes in access levels
- **Data Quality**: Outliers and distribution characteristics

## Applications

This analysis supports:
- Predictive modeling for future water access
- Public health research on water-related issues
- Policy recommendations for water infrastructure
- Identification of at-risk regions for intervention

## Notes

- Dataset is large; some operations may be computationally intensive
- Visualizations focus on top categories to avoid overcrowding
- Gender analysis only performed if sufficient varied data exists
- All plots are saved as PNG files when running the script