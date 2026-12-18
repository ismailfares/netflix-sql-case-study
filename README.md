# Netflix Catalog: SQL Case Study

## Goal
Analyze the Netflix catalog to see what kind of content Netflix focuses on
(Movies vs TV Shows), which countries produce the most, and how the catalog
changed over the years.

## Data
- Source: Kaggle, "Netflix Movies and TV Shows" dataset
- Link: [https://www.kaggle.com/datasets/shivamb/netflix-shows]
- License: [CC0: Public Domain]

## Tools
Python, pandas, DuckDB (SQL), Jupyter Notebook, SQL Server

## Data cleaning
- Split countries into separate columns
- Split duration into minutes (movies) and seasons (TV shows)
- Created duration categories: Short, Medium, Long
- Handled "unknown" and missing values

## Questions answered
1. How many Movies vs TV Shows?
2. Average movie length and average number of seasons
3. Top directors, actors, and countries
4. Most common ratings and genres
5. How Movies and TV Shows changed over the years

## Key findings
- Movies are about 70% of the catalog (6,131 vs 2,676)
- Average movie length: 99.58 minutes
- Average TV show: 1.76 seasons
- Movies peaked around 2017 to 2018, while TV shows kept growing until 2020
- Most common rating: TV-MA (36%)

## Limitations
- The dataset has no viewing data, so it cannot show what people prefer
- Data for 2021 is incomplete
- 4 titles have no rating and were excluded

## Files
- `netfelxP.ipynb`: SQL queries and results
- `Netflix_Stream.parquet`: cleaned data
