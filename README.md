# South Sudan and East Africa: Economic Development Since 2011

How has South Sudan's economy performed since independence, compared with Ethiopia, Kenya, Rwanda, Tanzania and Uganda? This project answers that with six World Bank indicators for 2011–2025, collected live from the API.

**Tools:** Python, pandas, Matplotlib, Seaborn, World Bank API

## Key findings

- **The electricity gap more than tripled.** Between 2011 and 2024, access in South Sudan rose from 2.8% to 5.4% of people. The average of the other five countries rose from 19.8% to 62.7%.
- **South Sudan's growth was far more volatile.** GDP fell 46% in 2012, during the oil shutdown, then grew 13% in 2013.
- **One country drove the inflation result.** Inflation and growth looked negatively related (correlation of -0.48). Without South Sudan, the correlation became +0.24, so the pattern does not hold across the region.
- **Missing data is part of the story.** 38% of South Sudan's values are missing, compared with 1% for each of the other countries.

![Access to electricity by country, 2011 to 2024](images/electricity_access.png)

![GDP growth by country, 2011 to 2025](images/gdp_growth.png)

## Method

1. Collected 540 observations from three API endpoints: economic data, country details and indicator definitions.
2. Unpacked the nested JSON into pandas tables, checked for duplicates, and merged the three sources.
3. Measured missing data by country, indicator and year. Gaps were left empty, not filled with estimates.
4. Compared countries over years where all of them had data.
5. Tested the correlation by removing South Sudan and by using Spearman's method.

## Limitations

- South Sudan has GDP data for only five years (2011–2015), so later growth cannot be compared.
- The regional average gives each country equal weight, whatever its population.
- Correlation does not show cause.

## How to run it

Open `east_africa_economic_analysis.ipynb` in Google Colab or Jupyter and run all cells. The World Bank API needs no key. Results may shift slightly when the World Bank updates its data.

## About this project

I'm Abiei Madol, an Economics and Mathematics major at Whitman College, and I'm from South Sudan. This began as a course project. I used AI to help write the code that unpacks nested JSON and tests the correlation.
