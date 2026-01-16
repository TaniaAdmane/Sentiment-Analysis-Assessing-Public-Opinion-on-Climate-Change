# Sentiment-Analysis-Assessing-Public-Opinion-on-Climate-Change

![R](https://img.shields.io/badge/R-276DC3?style=for-the-badge&logo=r&logoColor=white)
![RStudio](https://img.shields.io/badge/RStudio-75AADB?style=for-the-badge&logo=rstudio&logoColor=white)

# Authors 

Tania ADMANE, Ariane TRUSSANT

## Overview

This project measures public sentiment towards climate change by creating sentiment indices from social media posts and news articles. The analysis examines temporal evolution of climate-related concerns and explores potential correlations with renewable energy stock prices.

**Research Question:** How do public sentiments about climate change evolve over time, and do they influence renewable energy company stock prices?

## Data

- **Period:** January 2019 - April 2024
- **Sources:**
  - Twitter/X posts (via Apify API)
  - New York Times articles (via custom Python scraper)
- **Topics:** Heatwaves, wildfires, glacier melting
- **Total corpus:** 6,019 texts

## Methodology

### Part 1: Data Extraction & Preprocessing
- API-based collection from Twitter and NYT
- Text cleaning (removal of links, emojis)
- Feature tagging by theme and source

### Part 2: Sentiment Lexicon Construction
Combined 6 established sentiment lexicons:
- Harvard General Inquirer
- VADER
- MPQA
- AFINN
- Jockers
- Hu & Liu

### Part 3: Time Series Creation
- Daily and monthly sentiment indices
- Valence shifting clusters method
- Linear temporal aggregation (365-day lag)

### Part 4: Regression Modeling
- Gaussian regression model
- AIC criterion for calibration
- Attribution analysis of sentiment drivers

### Part 5: Stock Market Comparison
Analyzed correlation with renewable energy stocks:
- NextEra Energy (NEE)
- Brookfield Renewable (BEP)
- Clearway Energy (CWEN)
- First Solar (FSLR)

## Project Structure

```
├── data/
│   ├── canicule.csv
│   ├── foret.csv
│   ├── glacier.csv
│   └── *_news.csv
├── scripts/
│   └── nyt_scraper.py
│   └── main.ipynb
└── README.md
```
