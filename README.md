# Air Quality Analysis and Visualization of Indian Cities

![Python](https://img.shields.io/badge/Python-3.10-blue?style=for-the-badge&logo=python&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.0-orange?style=for-the-badge&logo=mysql&logoColor=white)
![PowerBI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)

---

## Overview

This end-to-end data analytics project analyzes air quality data from **26 major Indian cities** spanning **2015 to 2020**. The project covers the complete analytics pipeline — from raw data collection and cleaning to SQL analysis, exploratory data analysis, and an interactive Power BI dashboard.

The goal is to uncover pollution trends, identify the most and least polluted cities, understand seasonal patterns, and determine which pollutants contribute most to poor air quality.

---

## Tools and Technologies

| Category | Tools |
|---|---|
| Programming Language | Python 3.10 |
| Data Analysis | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Database | MySQL Workbench |
| Dashboard | Power BI Desktop |
| Development Environment | VS Code, Jupyter Notebook |

---

## Dataset

| Property | Details |
|---|---|
| Source | [Kaggle — Air Quality Data in India](https://www.kaggle.com/datasets/rohanrao/air-quality-data-in-india) |
| Total Records | 29,531 rows |
| Cities Covered | 26 major Indian cities |
| Time Period | 2015 to 2020 |

**Columns:**

| Column | Description | Type |
|---|---|---|
| `City` | Name of the Indian city | Text |
| `Date` | Date of recording | Date |
| `PM2.5` | Fine particulate matter (µg/m³) | Numeric |
| `PM10` | Coarse particulate matter (µg/m³) | Numeric |
| `NO2` | Nitrogen Dioxide | Numeric |
| `SO2` | Sulphur Dioxide | Numeric |
| `CO` | Carbon Monoxide | Numeric |
| `O3` | Ozone | Numeric |
| `AQI` | Air Quality Index | Numeric |
| `AQI_Bucket` | AQI category (Good / Moderate / Poor / Severe) | Text |

---

## Project Structure

```
Air-Quality-Analysis-Indian-Cities/
│
├── Data/
│   ├── city_day.csv                    # Original dataset from Kaggle
│   └── cleaned_air_quality.csv         # Cleaned and processed dataset
│
├── Notebook/
│   ├── 01_data_cleaning.ipynb          # Data cleaning steps
│   └── 02_eda.ipynb                    # Exploratory Data Analysis
│
├── sql/
│   └── air_quality_queries.sql         # SQL queries for MySQL analysis
│
├── POWERBI/
│   └── AirQuality_Dashboard.pbix       # Interactive Power BI dashboard
│
├── Output/
│   ├── aqi_trend.png
│   ├── city_aqi.png
│   ├── correlation_heatmap.png
│   ├── monthly_trend.png
│   ├── pollutant_distribution.png
│   ├── top10_cities.png
│   └── yearly_trend.png
│
├── report/
│   └── Air_Quality_Project_Report.docx # Detailed project report
│
└── README.md
```

---

## Project Steps

### Step 1 — Data Collection
Downloaded the Air Quality Data in India dataset from Kaggle. The dataset contains daily AQI readings for 26 Indian cities recorded from 2015 to 2020.

### Step 2 — Data Cleaning (Python)
- Loaded data using `pd.read_csv()` and inspected shape and structure
- Filled missing numeric values with column medians
- Filled missing `AQI_Bucket` (categorical) values with the mode
- Removed duplicate records using `df.drop_duplicates()`
- Converted `Date` column to datetime and extracted `Year`, `Month`, `Month_Name`
- Standardized city names with `str.strip().str.title()`
- Saved cleaned output as `cleaned_air_quality.csv`

After cleaning, all 29,531 rows were retained with zero missing values.

### Step 3 — SQL Analysis (MySQL)
Imported the cleaned dataset into MySQL Workbench and ran structured queries to extract city-wise averages, yearly trends, monthly patterns, and pollutant rankings.

| Query | Result |
|---|---|
| City with Highest Average AQI | Ahmedabad (~320) |
| City with Lowest Average AQI | Chandigarh (~90) |
| Top 10 Most Polluted Cities | Ahmedabad, Delhi, Patna, Lucknow, Gurugram... |
| Worst Month | November (Avg AQI ~220) |
| Best Month | August (Avg AQI ~100) |

### Step 4 — Exploratory Data Analysis (Python)
Created the following visualizations using Matplotlib and Seaborn:

- **AQI Trend Over Time** — Line chart showing AQI declining from ~180 (2015) to ~110 (2020)
- **City-wise Average AQI** — Horizontal bar chart comparing all 26 cities
- **Monthly Pollution Trend** — Bar chart revealing winter peaks and monsoon lows
- **Pollutant Correlation Heatmap** — PM2.5 showed the highest correlation with AQI (0.89)
- **Pollutant Distribution** — Boxplots showing variance and outliers across pollutants

### Step 5 — Interactive Dashboard (Power BI)
Built a 3-page interactive dashboard in Power BI Desktop:

| Page | Visuals |
|---|---|
| Page 1 — Overview | 4 KPI cards, AQI trend line chart, city bar chart |
| Page 2 — Pollutant Analysis | Donut chart, monthly trend, top 10 cities |
| Page 3 — Map & Filters | India map, city slicer, year slicer, month slicer |

KPI cards display: Average AQI (158.78), Total Cities (26), Years of Data (6), Total Records (29,531).

---

## Key Findings

| Finding | Result |
|---|---|
| Most Polluted City | Ahmedabad (avg AQI ~320) |
| Cleanest City | Chandigarh (avg AQI ~90) |
| Worst Months | November, December, January |
| Best Months | August, September (monsoon effect) |
| Most Harmful Pollutant | PM2.5 — contributes 45.36% to AQI, correlation: 0.89 |
| AQI Trend | Decreased from ~180 (2015) to ~110 (2020) |
| Consistently Polluted Region | Northern cities — Delhi, Patna, Lucknow, Gurugram |

> The AQI drop in 2020 is partially attributed to reduced industrial and vehicular activity during the COVID-19 lockdown period.

---

## How to Run

### Prerequisites
- Python 3.8 or above
- Jupyter Notebook or VS Code
- MySQL Server and Workbench
- Power BI Desktop (free from Microsoft)

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/air-quality-analysis-indian-cities.git
cd air-quality-analysis-indian-cities
```

### 2. Install Python Libraries

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### 3. Run the Notebooks

```bash
jupyter notebook
```

Open `Notebook/01_data_cleaning.ipynb` first, then `Notebook/02_eda.ipynb`.

### 4. Set Up MySQL Database

1. Open MySQL Workbench
2. Create a database: `CREATE DATABASE air_quality_db;`
3. Import `Data/cleaned_air_quality.csv` into a table
4. Run the queries from `sql/air_quality_queries.sql`

### 5. Open the Power BI Dashboard

1. Open Power BI Desktop
2. Open `POWERBI/AirQuality_Dashboard.pbix`
3. Use the slicers to explore data by city, year, and month

---

## Recommendations

- Stricter emission regulations should be enforced in Ahmedabad, Delhi, and Patna
- Crop burning (stubble burning) bans should be implemented before winter months
- Public transportation infrastructure should be expanded in highly polluted cities
- Real-time AQI monitoring systems should be installed in underserved cities
- Urban green belt development should be prioritized across northern Indian cities

---

## References

- [Kaggle Dataset — Air Quality Data in India](https://www.kaggle.com/datasets/rohanrao/air-quality-data-in-india)
- [Central Pollution Control Board (CPCB)](https://www.cpcb.nic.in)
- [Python Documentation](https://docs.python.org)
- [Power BI Documentation](https://docs.microsoft.com/power-bi)
- [MySQL Documentation](https://dev.mysql.com/doc)

---

## Author

**Anil Kumar**
Portfolio Project | Data Analytics | June 2026

[LinkedIn](https://www.linkedin.com/in/anil-k-443160294/) • [GitHub](https://github.com/ANIL-CORE)

---

*Open to feedback and suggestions. Feel free to raise an issue or connect on LinkedIn.*
