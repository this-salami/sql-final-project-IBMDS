# sql-final-project-IBMDS

This project is a SQL-based data analysis notebook focused on Chicago community and crime data. It introduces the workflow of loading raw datasets into a SQLite database, querying them with SQL, and answering business-style analysis questions using real public data.

## Project Overview

The notebook works with three datasets from the City of Chicago:

- Socioeconomic Indicators in Chicago
- Chicago Public Schools data
- Chicago Crime Data

These files are loaded into a SQLite database as tables and then queried to extract insights such as crime counts, poverty patterns, school safety trends, and community-area risk indicators.

## Objectives

The main goal of this assignment is to practice:

- Importing CSV data into a database
- Creating and managing SQLite tables
- Writing SQL queries for exploration and analysis
- Drawing conclusions from real-world datasets
- Applying subqueries, filtering, grouping, and aggregation

## Workflow

1. Install the required Python libraries such as pandas and ipython-sql.
2. Connect to a local SQLite database named FinalDB.db.
3. Load each dataset into a database table.
4. Use SQL magic commands to run analytical queries.
5. Answer questions covering topics like:
   - total crimes recorded
   - low-income communities
   - crimes involving minors or children
   - school-related crime patterns
   - average school safety scores by school type
   - communities with the highest poverty levels
   - crime-prone areas
   - hardship index analysis

## Skills Demonstrated

This project demonstrates practical SQL and data analysis skills, including:

- Data cleaning and ingestion
- Database table creation
- SQL SELECT, WHERE, GROUP BY, ORDER BY, DISTINCT, and LIMIT
- Aggregation and summary statistics
- Subqueries and multi-table reasoning
- Basic business intelligence from public data

## Conclusion

This project shows how SQL can be used to turn raw public datasets into meaningful insights. By loading the Chicago census, school, and crime data into SQLite and querying it with structured commands, the analysis reveals patterns related to poverty, safety, and crime distribution across communities. Overall, the project demonstrates the value of database-driven analysis for answering real-world questions and supports the development of practical data science and SQL skills.

