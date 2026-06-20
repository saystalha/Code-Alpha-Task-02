# Unemployment Analysis in India 🇮🇳

An Exploratory Data Analysis (EDA) project built with Python to analyze, visualize, and interpret unemployment metrics across various states and regions in India.

## 📌 Project Overview
Unemployment is a key economic indicator. This project explores sharp spikes and trends across:
* **Geographical Layouts:** Comparing Rural vs. Urban unemployment trends.
* **Regional Spikes:** Analyzing which states face the highest unemployment rates.
* **Economic Variables:** Evaluating relationships between Labour Participation Rates and Total Estimated Employment numbers.

## 📊 Dataset Breakdown
The dataset `Unemployment in India.csv` includes columns for:
* **Region:** The specific Indian State.
* **Date:** The timeline recording phase.
* **Estimated Unemployment Rate (%):** Percentage of the workforce unemployed.
* **Estimated Employed:** Total active headcount employed.
* **Estimated Labour Participation Rate (%):** The percentage of the population willing and available to work.

## 📈 Key Insights Found
* **Urban vs Rural Split:** Urban regions show a noticeably higher average unemployment rate (~13.17%) compared to Rural regions (~10.32%).
* **Top Impacted Regions:** States like **Tripura** (~28.35%) and **Haryana** (~26.28%) demonstrated the highest average unemployment peaks over the recorded timeframe.
* **Metrics Interconnection:** A negative correlation exists between overall employment rates and unemployment scales, highlighting volatile hiring phases across shifting seasons.

## 🛠️ How to Get Started
1. Run the data preparation script to handle whitespace string strips and parse date-time parameters.
2. Utilize `seaborn` and `matplotlib` wrappers to generate insights locally.
