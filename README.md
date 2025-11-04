# Extracting GDP Data Tables from Web Pages

This repository demonstrates how to extract and clean **2023 GDP data by country** directly from the [Worldometers website](https://www.worldometers.info/gdp/gdp-by-country/) using only Python and `pandas`.

No external scraping libraries (like BeautifulSoup or Selenium) are required—just the powerful `pandas.read_html()` function!

---

## 📌 Overview

- **Source**: [Worldometers – GDP by Country (2023)](https://www.worldometers.info/gdp/gdp-by-country/)
- **Records**: 181 countries/territories
- **Fields**:
  - Country
  - GDP (nominal, 2023)
  - GDP (abbreviated)
  - GDP Growth (%)
  - Population (2023)
  - GDP per Capita
  - Share of World GDP (%)

---

## 🚀 Quick Start

### 1. Install Dependencies
```bash
pip install pandas

import pandas as pd

# Define the URL
url = "https://www.worldometers.info/gdp/gdp-by-country/"

# Extract all tables
tables = pd.read_html(url)
df = pd.DataFrame(tables[0])

# Clean redundant column
if '#' in df.columns:
    df = df.drop(columns=['#'])

# Save to CSV
df.to_csv("countries_gdp_2023.csv", index=False)
print("✅ Data saved as 'countries_gdp_2023.csv'")

```
The script generates a clean, analysis-ready CSV file:
```
countries_gdp_2023.csv
```

### 📊 Sample Data

The final dataset contains the following columns:

| Column                 | Description                                      | Example Value                     |
|------------------------|--------------------------------------------------|-----------------------------------|
| `Country`              | Name of the country or territory                 | `United States`                   |
| `GDP (nominal, 2023)`  | GDP in US dollars (full numeric format)          | `$27,720,700,000,000`            |
| `GDP (abbrev.)`        | GDP in human-readable abbreviated form           | `27.721 trillion`                 |
| `GDP Growth`           | Annual GDP growth rate (%)                       | `2.89%`                           |
| `Population 2023`      | Estimated population in 2023                     | `343,477,335`                     |
| `GDP per capita`       | GDP per person (USD)                             | `$80,706`                         |
| `Share of World GDP`   | Country’s contribution to global GDP (%)         | `26.11%`                          |

> 💡 **Note**: All monetary values are in **current US dollars (nominal)** as reported by the World Bank and displayed on Worldometers.
