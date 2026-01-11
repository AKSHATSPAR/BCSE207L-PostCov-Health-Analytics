# Post-COVID Healthcare Analysis & Disease Forecasting

## Project Overview
This project analyzes global COVID-19 infection trajectories to understand the correlation between government vaccination policies and mortality rates.

## Datasets
We are utilizing two official datasets from the World Health Organization (WHO):

### 1. Global Daily Epidemiology Data (>500,000 rows)
- **Source:** WHO Coronavirus (COVID-19) Dashboard.
- **Key Attributes:** `Date_reported`, `Country_code`, `WHO_region`, `New_cases`, `Cumulative_deaths`.
- **Purpose:** Time-series forecasting of infection waves.

### 2. Vaccination Policy Data (~13,000 rows)
- **Source:** WHO Immunization Data Portal.
- **Key Attributes:** `INDICATOR` (e.g., policy_vacc), `VALUE` (Yes/No), `CATEGORY` (Target groups like "Older adults").
- **Purpose:** To correlate mortality drops with the implementation of specific vaccine policies.

## Analytics Approach
- **Data Engineering:** Merging datasets on `Country` and `Date` keys.
- **Modelling:** ARIMA for forecasting and Regression Analysis for policy impact assessment.
