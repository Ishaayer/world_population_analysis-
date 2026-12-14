# World Population Analysis and Visualization Using Python (2026)

## Project Overview
This project focuses on extracting, analyzing, and visualizing world population data using Python. The dataset is collected directly from Worldometer using web scraping techniques.

## Dataset Source
[Worldometer – Population by Country (2026)](https://www.worldometers.info/world-population/population-by-country/)

## Technologies and Libraries Used
- Python
- Jupyter Notebook
- Requests
- BeautifulSoup
- lxml
- CSV
- Pandas
- Plotly

## Project Workflow
1. Extracted the population table from the Worldometer website using Requests and BeautifulSoup.
2. Saved the extracted data into a CSV file.
3. Loaded the dataset using Pandas.
4. Selected relevant columns and converted values into numeric formats using `map()` and `lambda`.
5. Analyzed and visualized the population data using Plotly Graph Objects.

## Visualizations
1. Top 10 Most Populated Countries
2. Population Distribution of Top 10 Countries
3. Population vs Median Age
4. Net Change vs Net Migration
5. Yearly Population Change
6. Population Density
7. Fertility Rate

## Project Files
- `World_Population_Data_Analysis.ipynb` – Jupyter Notebook containing the complete project.
- `world_population.csv` – Extracted population dataset.

## Conclusion
This project provided practical experience in web scraping, data extraction, data handling, and data visualization using Python. It helped explore population trends and compare demographic indicators across countries.
