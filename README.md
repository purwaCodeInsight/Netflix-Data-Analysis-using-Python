Netflix Movie Data Analysis

1.Project Overview
This project performs Exploratory Data Analysis (EDA) on a movie dataset to uncover insights about genre distribution, movie popularity, voting patterns, and yearly release trends.The analysis helps understand content trends and audience preferences using real movie metadata.

2.Dataset Information
File Used: moviedb.xlsx
Format: Excel Dataset
Type: Movie Metadata

3.Key Columns
* title
* genre
* release_date
* popularity
* vote_count
* vote_average

Columns Removed
* overview
* original_language
* poster_url

4.Technologies Used
* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook

5.Data Cleaning and Preprocessing

* Converted column names to lowercase
* Converted release_date to datetime format
* Extracted release year
* Converted vote_count to integer
* Converted vote_average to float
* Filled missing values using median for numeric columns and mode for categorical columns
* Removed duplicate records
* Split multiple genres using explode()
* Converted genre column to categorical type

6.Exploratory Data Analysis

a) Most Frequent Genre: Identified the most common movie genre using count plots

b) Vote Distribution Analysis: Categorized vote averages into:
  * Not Popular
  * Below Average
  * Average
  * Popular

c) Most Popular Movie: Identified using maximum popularity value

d) Least Popular Movie: Identified using minimum popularity value

e) Year with Most Movie Releases: Used histogram to analyze release trends over time

7.Visualizations

* Genre Distribution Count Plot
* Vote Category Distribution
* Popularity Analysis
* Release Year Histogram

8.Key Insights

* Certain genres dominate the dataset
* Popular movies form a significant portion of total titles
* Popularity scores vary widely across movies
* Some years show higher movie production trends
* Vote average distribution highlights audience preference patterns

 9.Business Value

* Helps understand high-performing genres
* Supports content strategy decisions
* Assists in identifying audience preference trends
* Can improve recommendation systems


If you want, I can now make it slightly more professional and stronger for internship applications.
