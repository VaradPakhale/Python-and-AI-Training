# Python and AI Training - Titanic EDA

Exploratory Data Analysis (EDA) of the Titanic passenger dataset using **Python**, **pandas** and **matplotlib** in a Jupyter Notebook.

## Files
- `titanic_eda.ipynb` - the notebook with all code, charts and insights
- `titanic.csv` - the dataset (891 passengers, 12 columns)

## What's covered
- Data overview and missing value check
- Data cleaning (filling Age and Embarked, dropping Cabin)
- Survival analysis by sex, class, age group, fare, family size and port
- Correlation heatmap

## Key Insights
- Only **38.4%** of passengers survived.
- **Women** (~74%) survived far more than **men** (~19%).
- **1st class** passengers (~63%) survived much more than **3rd class** (~24%).
- **Children** and passengers in **small families (2–4)** had the best survival rates.
- Higher **fares** were linked to higher survival.

## How to run
pip install pandas matplotlib notebook
jupyter notebook titanic_eda.ipynb
