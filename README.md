# India Air Quality Analysis (2015 to 2020)

## Problem
Which Indian cities have the most polluted air, and when is it worst?

## Live dashboard
(https://datastudio.google.com/s/nQDo4AjL_v8)

![Dashboard]
(Screenshot 2026-12-10 235031.png)
(Screenshot 2026-12-10 235136.png)

## Data
Source: Kaggle, "Air Quality Data in India (2015 - 2020)" by Rohan Rao.
24,850 daily records for 26 cities, after cleaning.

## Tools
Python (pandas, matplotlib), SQL (SQLite), Looker Studio

## Steps
1. Removed the Xylene column because 61% of its values were empty.
2. Removed rows with no AQI (4,681 rows).
3. Capped AQI values above 500 at 500, because India's AQI scale ends at 500. 543 rows (about 2%) were affected, mostly from Ahmedabad (2015) and Talcher and Patna (2018 to 2019).
4. Answered questions with pandas and SQL.
5. Built an interactive dashboard with city and year filters.

## Key findings
1. The 3 cities with the highest average AQI are Ahmedabad (291.7), Delhi (252.1) and Patna (235.6).
2. Across all cities, the air is worst in December (about 215) and best in July (about 105).
3. Delhi's December average (about 364) is about 2.6 times its July average (about 138).

## Limitations
Cities have different amounts of data, so rankings should be read with care.
Cities were not monitored for the same period. Delhi has data from January 2015, but cities like Aizawl, Kochi and Ernakulam only have data from early 2020, so their averages are not directly comparable.
Data ends in July 2020, so late 2020 is missing, and early 2020 includes the COVID-19 lockdown, when pollution was lower.
Rankings of average AQI across cities should be read with care. A fairer comparison uses only cities with near-complete data for the same year (see the 2019 comparison).
