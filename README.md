# World Population Analysis and Forecasting

## 1. Project Overview

This project investigates historical population patterns across countries, geographical regions, and World Bank income groups using population data covering 1960–2020.

The analysis combines data cleaning, exploratory data analysis, statistical analysis, geographical visualization, and time-series forecasting to examine historical population changes and estimate future population levels.

The forecasting component focuses on East Asia & Pacific and selected countries with relatively low recent population growth.

## 2. Project Objectives

The main objectives are to:

1. Examine historical global population growth from 1960 to 2020.
2. Identify countries with the highest absolute and percentage population growth.
3. Compare population patterns across geographical regions.
4. Investigate population distributions and growth across income groups.
5. Visualize geographical population distribution and historical changes.
6. Analyze historical population trends in East Asia & Pacific.
7. Forecast East Asia & Pacific population levels for 2025, 2030, and 2035.
8. Investigate individual population forecasts for five selected countries with the lowest recent population growth.
9. Evaluate forecasting models using appropriate performance measures.
10. Develop conclusions and recommendations based on the findings.

## 3. Datasets

Two datasets from the World Bank are used.

### 3.1 World Population Dataset

**File:** `world_pop_data.csv`

Contains country-level population observations from 1960 to 2020.

- Original dimensions: 266 records and 64 columns.
- Includes country codes, indicator information, and annual population observations.

### 3.2 Country Metadata Dataset

**File:** `metadata_country.csv`

Contains country information used to support geographical and income-group comparisons.

- Original dimensions: 265 records and 5 columns.
- Includes country codes, geographical regions, income groups, special notes, and country names.

### 3.3 Data Preparation

The preparation process involved:

- Inspecting dataset structures and dimensions.
- Identifying missing population observations and metadata.
- Investigating unmatched country records.
- Excluding the unmatched aggregate record `INX` from country-level analysis.
- Handling incomplete records according to the requirements of each analysis.
- Integrating population observations with geographical and income-group metadata.
- Validating country identifiers and checking for duplicate records.

The prepared country-level population dataset contains 217 records.

Some analyses use smaller subsets where complete historical observations or relevant metadata are required. Consequently, the number of countries included can vary between analyses.

## 4. Exploratory Data Analysis

The exploratory analysis examines population patterns at global, country, regional, and income-group levels.

### 4.1 Global and Country-Level Analysis

The analysis investigates:

- Historical global population changes.
- Countries with the highest absolute population increases.
- Countries with the highest percentage population increases.
- Countries experiencing population decline.
- Differences between absolute and percentage population growth.

### 4.2 Geographical and Historical Analysis

Geographical and historical visualizations include:

- Global population distribution in 2020.
- Percentage population growth between 1960 and 2020.
- Absolute population growth between 1960 and 2020.
- World Bank geographical region distributions.
- Interactive historical population changes from 1960 to 2020.
- Historical population comparisons across geographical regions.
- Historical population comparisons across income groups.

### 4.3 Income-Group Analysis

The income-group analysis compares:

- Country population distributions in 2020.
- Population growth rates across income groups.
- Absolute population growth across income groups.
- Differences in population growth variability.
- Countries with unusually large population increases.

Current World Bank income classifications are used to group historical population observations. These classifications are not historical year-specific classifications, and this limitation is considered when interpreting the results.

## 5. Key Exploratory Findings

The completed analysis identified the following patterns:

- The total population represented in the prepared dataset increased from approximately 3.02 billion in 1960 to 7.73 billion in 2020.
- The absolute increase over the period was approximately 4.70 billion, representing growth of 155.70%.
- India recorded the highest absolute population increase between 1960 and 2020.
- The United Arab Emirates recorded the highest percentage population increase over the same period.
- East Asia & Pacific recorded the largest absolute regional population increase, followed closely by South Asia.
- Sub-Saharan Africa recorded the highest percentage regional population growth.
- East Asia & Pacific increased from approximately 1.03 billion people in 1960 to 2.33 billion in 2020.
- Population growth differed considerably across income groups, with substantial variation between individual countries.

## 6. East Asia & Pacific Population Forecasting

The forecasting analysis uses historical regional population observations from 1960 to 2020.

### 6.1 Time-Series Preparation and Stationarity

The regional time series contains 61 annual observations.

Stationarity testing using the Augmented Dickey-Fuller test produced the following results:

| Series | ADF p-value | Interpretation |
|---|---:|---|
| Original series | 0.230354 | Non-stationary |
| First-order differenced | 0.918850 | Non-stationary |
| Second-order differenced | 0.035267 | Stationary at the 5% significance level |

Second-order differencing was therefore considered during model development. The possibility of over-differencing was also considered when evaluating forecasting approaches.

### 6.2 Training and Testing Data

The time series was divided chronologically to preserve the temporal order of observations.

| Dataset | Period | Observations |
|---|---|---:|
| Training | 1960–2010 | 51 |
| Testing | 2011–2020 | 10 |
| Total | 1960–2020 | 61 |

The training period was used for model development, while the testing period was reserved for evaluating predictive performance.

### 6.3 Forecasting and Future Projections

The forecasting analysis included model development, evaluation, comparison, and selection.

The selected East Asia & Pacific forecasting model was ARIMA(1,2,1).

The resulting population projections were:

| Forecast Year | Projected Population | Change from 2020 |
|---|---:|---:|
| 2020 (Baseline) | 2,328,453,894 | — |
| 2025 | 2,385,909,864 | +2.47% |
| 2030 | 2,443,525,918 | +4.94% |
| 2035 | 2,501,148,817 | +7.42% |

The projections indicate continued population growth in East Asia & Pacific over the forecast horizon.

### 6.4 Individual Country Forecasting

Five countries with the lowest recent population growth were selected for further investigation:

- Nauru
- Tuvalu
- Palau
- American Samoa
- Tonga

Individual historical population patterns and forecasting results were examined for the selected countries.

## 7. Technologies and Libraries

| Technology / Library | Purpose |
|---|---|
| Python | Programming language |
| Google Colab / Jupyter Notebook | Interactive development and analysis |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Plotly | Interactive charts and geographical maps |
| Statsmodels | Statistical analysis and time-series forecasting |
| Scikit-learn | Data analysis and model evaluation |
| IPyWidgets | Interactive notebook controls |

## 8. Project Structure

    World-Population-Analysis-and-Forecasting/
    |
    |-- README.md
    |-- notebook.ipynb
    |-- world_pop_data.csv
    |-- metadata_country.csv

## 9. Installation and Requirements

Python and Jupyter Notebook are required to run the project locally.

Install the main dependencies using:

    pip install pandas numpy matplotlib seaborn plotly statsmodels scikit-learn ipywidgets jupyter

## 10. How to Run the Project

1. Clone or download the repository from GitHub.
2. Install Python and the required libraries.
3. Ensure both CSV datasets are available in the project directory.
4. Open the project using Jupyter Notebook or Google Colab.
5. Open `notebook.ipynb`.
6. Update dataset paths if the files are stored in a different location.
7. Execute the notebook cells sequentially, starting from the beginning.

Some interactive visualizations use notebook widgets and may require an environment that supports IPyWidgets.

## 11. Project Status

**Completed:**

- Data inspection, cleaning, and preprocessing.
- Global and country-level exploratory analysis.
- Geographical and income-group population comparisons.
- Historical population analysis from 1960 to 2020.
- Interactive geographical and historical visualizations.
- East Asia & Pacific time-series preparation.
- Stationarity testing and differencing analysis.
- Forecasting model development and evaluation.
- East Asia & Pacific population projections for 2025, 2030, and 2035.
- Individual forecasting analysis for five selected countries.
- Final findings and recommendations.

## 12. Limitations

The following limitations should be considered when interpreting the results:

- Historical population observations end in 2020; projections beyond this year are model-based estimates rather than observed population values.
- Some countries have incomplete historical population observations and are excluded from analyses requiring complete records.
- The available World Bank income classifications are applied retrospectively and do not represent historical income-group membership for each year.
- Forecasting models rely on historical patterns, which may change due to demographic, economic, political, environmental, or other external factors.
- Forecast accuracy may vary across countries and forecast horizons.

## 13. Conclusion

The project provides a broad examination of global population changes between 1960 and 2020, highlighting differences across countries, geographical regions, and income groups.

The geographical and historical analysis demonstrates substantial population growth over the study period, although the magnitude and rate of growth vary considerably across locations.

The East Asia & Pacific forecasting component extends the historical analysis by providing population projections through 2035. The individual country forecasting component provides additional insight into selected countries with relatively low recent population growth.

Overall, the project demonstrates how data analysis, statistical techniques, geographical visualization, and time-series forecasting can be combined to investigate population trends and support evidence-based demographic planning.

## 14. Author

**Julian Wanjiru**

Computer Science Student | Aspiring Software Engineer | AI Enthusiast

---

*This project was developed for educational and analytical purposes.*
