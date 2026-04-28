# Climate Challenge – Week 0

## Overview

This repository contains the setup, exploratory data analysis (EDA), and cross-country climate comparison conducted as part of the KAIM Climate Challenge.

The objective of this project is to analyze historical climate data across multiple African countries (Ethiopia, Kenya, Sudan, Tanzania, etc.) to identify patterns, variability, and climate vulnerability indicators in preparation for COP32.

---

## Project Objectives

* Clean and preprocess raw climate datasets
* Perform exploratory data analysis (EDA) for each country
* Compare climate patterns across countries
* Identify extreme climate events (heatwaves, droughts)
* Produce a data-driven climate vulnerability ranking
* Generate insights to support policy recommendations for COP32

---

## Project Structure

```
├── notebooks/                 # Jupyter notebooks for EDA and comparison
│   ├── ethiopia_eda.ipynb
│   ├── kenya_eda.ipynb
│   ├── sudan_eda.ipynb
│   ├── tanzania_eda.ipynb
│   └── compare_countries.ipynb
│
├── data/                      # Local data storage (ignored in Git)
│   └── *.csv
│
├── src/                       # (Optional) reusable scripts
├── tests/                     # (Optional) test files
├── scripts/                   # Supporting scripts
│
├── .github/workflows/         # CI pipeline
├── requirements.txt           # Python dependencies
├── README.md                  # Project documentation
└── .gitignore                 # Ignored files (including data)
```

---

## Environment Setup

### 1. Clone the repository

```
git clone https://github.com/YOUR-USERNAME/climate-challenge-week0.git
cd climate-challenge-week0
```

### 2. Create a virtual environment

```
python -m venv venv
```

### 3. Activate the environment (Windows)

```
venv\Scripts\activate
```

### 4. Install dependencies

```
pip install -r requirements.txt
```

---

## Data Usage

* Raw and cleaned datasets are stored in the `data/` directory.
* This folder is excluded from version control via `.gitignore`.

### To reproduce results:

1. Place the provided country CSV files inside the `data/` folder
2. Run the notebooks in the `notebooks/` directory

---

## Analysis Workflow

### 1. Data Profiling & Cleaning

* Handling missing values (`-999 → NaN`)
* Removing duplicates
* Outlier detection using Z-scores
* Feature engineering (Date, Month)

### 2. Exploratory Data Analysis (EDA)

* Temperature trends (T2M)
* Precipitation patterns (PRECTOTCORR)
* Correlation analysis
* Distribution analysis
* Multivariate relationships

### 3. Cross-Country Comparison

* Temperature trend comparison across countries
* Precipitation variability analysis
* Extreme heat and drought frequency
* Statistical testing (ANOVA)

### 4. Climate Vulnerability Ranking

* Ranking countries based on:

  * Extreme heat frequency
  * Dry days
  * Temperature variability
  * Precipitation variability

---

## Key Outputs

* Cleaned datasets (locally stored)
* Visualizations (line charts, boxplots, scatter plots)
* Summary statistics tables
* Climate vulnerability ranking
* COP32-focused insights

---

## Continuous Integration (CI)

GitHub Actions runs automatically on push to the `main` branch to:

* Install project dependencies
* Validate environment setup
* Ensure reproducibility

---

## Notes

* Data files are not included in the repository
* All results can be reproduced by running the notebooks
* This project emphasizes reproducibility, clarity, and data-driven insights

---

## Author

Pomi Yilma
Kifiya AI Mastery Program – Climate Challenge
