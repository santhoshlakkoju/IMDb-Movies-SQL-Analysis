# IMDb-Movies-SQL-Analysis

## Project Overview

This project focuses on analyzing IMDb movie and director datasets using **MySQL**. The goal is to explore movie popularity, ratings, box-office revenue, and director performance by writing SQL queries and extracting meaningful insights from the data.

## Objectives

- Explore movie and director datasets.
- Identify the total number of movies available.
- Find specific directors and female directors.
- Identify the most popular and highest-revenue movies.
- Analyze movie ratings and release dates.
- Find directors with the highest number of movies.
- Identify the most bankable directors based on total revenue.

## Tools & Technologies

- MySQL
- MySQL Workbench
- SQL

## Database Information

**Database Name:** `project_movie_database`

### 1. Movies Table

Contains information about movies, including:

- Movie ID
- Original Title
- Budget
- Popularity
- Release Date
- Revenue
- Title
- Vote Average
- Vote Count
- Overview
- Tagline
- UID
- Director ID

### 2. Directors Table

Contains information about directors, including:

- Director ID
- Name
- Gender
- Department

## SQL Concepts Used

- SELECT
- WHERE
- ORDER BY
- GROUP BY
- LIMIT
- DISTINCT
- LIKE
- IN
- COUNT()
- SUM()
- Aggregate Functions
- JOIN
- Subqueries

## Analysis Performed

The following 13 questions were explored using SQL:

1. Retrieve all data from the movies table.
2. Retrieve all data from the directors table.
3. Find the total number of movies in the dataset.
4. Find James Cameron, Luc Besson, and John Woo.
5. Find all directors whose names start with the letter 'S'.
6. Count the number of female directors.
7. Find the name of the 10th female director.
8. Identify the 3 most popular movies.
9. Identify the 3 highest-revenue movies.
10. Find the highest-rated movie released since January 1, 2000.
11. Find movies directed by Brenda Chapman.
12. Identify the director who made the most movies.
13. Identify the most bankable director based on total movie revenue.

## How to Run the Project

1. Install MySQL and MySQL Workbench.
2. Open MySQL Workbench and connect to your MySQL server.
3. Import the provided database and tables.
4. Open the project SQL file.
5. Select and execute the queries.
6. Review the output to understand the results.

## Project Structure

IMDb-Movies-SQL-Analysis/
│
├── IMDb_Movies_Analysis.sql
└── README.md

## Conclusion

This project provided practical experience in SQL-based data analysis. By using filtering, sorting, joins, subqueries, and aggregate functions, I explored movie trends, ratings, revenue, and director performance.

It helped strengthen my understanding of MySQL and improve my ability to extract useful insights from structured datasets.

---

**Project Type:** SQL Data Analysis  
**Database:** MySQL  
**Author:** Sai Teja Madda
