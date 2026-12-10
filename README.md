# Global Data Science Salaries — Statistical Analysis Project

Statistical Analysis and Applications Final Project analyzing global data science compensation (`Latest_Data_Science_Salaries.csv`, sourced from Kaggle / ai-jobs.net).

## Research Question
How do experience level, expertise level, job title, company size, geographic location, and time (2020–2023) relate to and predict annual compensation (`Salary in USD`) in the global data science job market?

## Dataset Quick Facts (Verified)
- **File:** `Latest_Data_Science_Salaries.csv`
- **Shape:** 3,300 rows × 11 columns
- **Missing Values / Duplicates:** 0 missing values, 0 exact duplicates (ready to use as-is)
- **Actual Years Covered:** 2020 – 2023
- **Note:** `Experience Level` and `Expertise Level` have an exact 1-to-1 mapping.

## How to Load the Data in Google Colab
Every team member can paste these 2 lines at the top of their notebook:
```python
import pandas as pd
url = "https://raw.githubusercontent.com/Momen3737/ds-salaries-stats-project/main/Latest_Data_Science_Salaries.csv"
df = pd.read_csv(url)
