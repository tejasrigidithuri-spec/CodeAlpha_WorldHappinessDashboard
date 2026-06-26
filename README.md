# CodeAlpha_WorldHappinessDashboard

An interactive Power BI dashboard analyzing the **World Happiness Report** dataset (2015-2019), completed as part of the **CodeAlpha Data Analytics Internship** (Task 3: Data Visualization).

## 📌 Objective

Transform raw happiness, GDP, and regional data into clear, interactive visuals that reveal trends, rankings, and relationships in global happiness over a 5-year period.

## 📂 Dataset

- **Source:** [World Happiness Report](https://www.kaggle.com/datasets/unsdsn/world-happiness) (Kaggle)
- **Years covered:** 2015–2019 (5 separate CSV files, combined and cleaned)
- **Key fields:** Country, Region, Rank, Happiness Score, GDP per Capita, Social Support, Life Expectancy, Freedom, Corruption, Generosity

## 🛠 Tools

- Power BI Desktop
- Power Query (data cleaning and transformation)
- DAX (custom measures)

## 🔍 Data Cleaning & Preparation

The five yearly files had inconsistent column names and structures (a common real-world data challenge):
- Standardized column names across all 5 years (e.g., "Happiness Rank" → "Rank", "Score" → "HappinessScore")
- Removed irrelevant statistical columns (Standard Error, Confidence Intervals, Dystopia Residual)
- Added a `Year` column to each table before combining
- Appended all 5 years into a single unified table (`HappinessAllYears`)
- Note: the `Region` field is missing for 2017–2019 in the original dataset; visuals using Region are filtered to years where it's available (2015/2016)
- Created a DAX measure (`Total Countries = DISTINCTCOUNT(Country)`) for the KPI card

## 📊 Dashboard Visuals

1. **Average Happiness Score** (KPI card)
2. **Total Countries** (KPI card)
3. **Top 10 Happiest Countries (2019)** — bar chart
4. **Happiness Trend (2015–2019)** — line chart
5. **Average Happiness by Region (2016)** — treemap
6. **GDP vs Happiness Score (2019)** — scatter plot

## 📈 Key Insights

- The global average happiness score is **5.38** out of 10.
- **Finland, Denmark, and Norway** consistently rank as the happiest countries.
- Happiness scores dipped slightly around 2017 before trending back upward through 2019.
- **Western Europe, North America, and Australia/New Zealand** report the highest regional happiness.
- There's a clear **positive correlation between GDP per capita and happiness score** — wealthier nations tend to report higher happiness, though notable exceptions exist.

## 📁 Files in this Repository

- `CodeAlpha_WorldHappinessDashboard.pbix` — full interactive Power BI report
- `CodeAlpha_WorldHappinessDashboard.pdf` — static preview of the dashboard
- `2015.csv` – `2019.csv` — source datasets

## 🚀 How to View

- **Quick preview:** open the PDF directly in this repository.
- **Full interactive version:** download the `.pbix` file and open it in [Power BI Desktop](https://www.microsoft.com/en-us/power-platform/products/power-bi/downloads) (free).

## 👤 Author

Tejasri Gidituri — CodeAlpha Data Analytics Intern

## 🏷 Submission

This project is submitted as part of the CodeAlpha Data Analytics Internship Task 3 (Data Visualization).
