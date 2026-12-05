# NBA Player Performance Analytics Using SQL and Relational Databases

![SQL](https://img.shields.io/badge/SQL-Database-4479A1)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![Players](https://img.shields.io/badge/Players-582-blue)
![Teams](https://img.shields.io/badge/Teams-30-orange)
![SQL Queries](https://img.shields.io/badge/SQL_Queries-15-green)

## Project Overview

This project focuses on the design and implementation of a relational database and SQL analytics solution for evaluating NBA player and team performance.

The project transforms a dataset containing 582 NBA players, 30 teams, and 28 attributes into a structured relational database. Fifteen SQL queries were developed to investigate scoring, shooting efficiency, playmaking, defensive contributions, and team performance benchmarks.

The project demonstrates practical applications of database design, normalization, SQL programming, and statistical analysis.

## Project Objectives

- Design a structured relational database for NBA player statistics.
- Normalize the original dataset into interconnected relational tables.
- Develop complex SQL queries to retrieve and analyze performance metrics.
- Compare individual player performance against team and league benchmarks.
- Identify trends in scoring, shooting, playmaking, and defensive performance.
- Communicate analytical findings through visualizations.

## Technologies Used

- SQL
- MySQL
- Relational Database Management Systems (RDBMS)
- CSV
- GitHub

## Dataset

The original dataset contains NBA player performance statistics across the following dimensions:

| Dataset Attribute | Value |
| --- | ---: |
| Player Records | 582 |
| Unique Players | 582 |
| NBA Teams | 30 |
| Dataset Columns | 28 |
| Missing Values | 0 |
| Relational Tables | 4 |
| SQL Queries | 15 |

The dataset includes player identification, team information, games played, minutes, points, rebounds, assists, steals, blocks, turnovers, shooting percentages, and efficiency metrics.

## Relational Database Design

The original dataset was normalized into four interconnected tables.

| Table | Purpose |
| --- | --- |
| player | Stores player identification and information. |
| team | Stores NBA team identification and abbreviations. |
| season | Stores season-related information. |
| season_stats | Stores player and team performance statistics. |

This relational structure separates entities and performance records to reduce data redundancy and support organized data retrieval.

## SQL Techniques Implemented

- INNER JOIN
- GROUP BY
- ORDER BY
- WHERE and HAVING clauses
- Aggregate functions
- Calculated fields
- Nested scalar subqueries
- Correlated subqueries
- Derived tables
- Common Table Expressions (CTEs)
- Window functions
- CUME_DIST()
- NULLIF()
- Weighted averages
- Quartile analysis

## Analytical Queries

The project contains 15 SQL queries designed to evaluate different aspects of NBA performance.

| Query | Analysis |
| ---: | --- |
| 1 | Top 10 players by points per game |
| 2 | Team collective field-goal percentage |
| 3 | Assist-to-turnover ratio leaders |
| 4 | Average player efficiency by team |
| 5 | Players with more steals than turnovers per game |
| 6 | Teams with the strongest free-throw shooters |
| 7 | Total combined assists by team |
| 8 | Players exceeding team scoring averages by more than 10 points per game |
| 9 | Team three-point percentage among high-volume shooters |
| 10 | Combined assists and steals per game |
| 11 | Average turnovers per player-game by team |
| 12 | Players above league-average field-goal percentage |
| 13 | Players in the top quartile for both points and rebounds |
| 14 | Players with above-average scoring and playmaking |
| 15 | Players above their team's average efficiency |

## Areas of Analysis

### Scoring Performance

Evaluates points per game, individual scoring leaders, and comparisons against team scoring averages.

### Shooting Efficiency

Examines field-goal percentage, three-point shooting, free-throw performance, and weighted shooting percentages.

### Playmaking

Analyzes assists, assist-to-turnover ratios, and combined offensive contributions.

### Defensive Performance

Examines steals, turnovers, and selected defensive contributions.

### Team Performance

Compares collective shooting percentages, player efficiency, total assists, and turnover metrics across NBA teams.

### Statistical Benchmarking

Uses subqueries, window functions, quartile rankings, and calculated metrics to compare individual players against team and league averages.

## Repository Contents

| File | Description |
| --- | --- |
| nba_player_stats_2026.csv | Original NBA player performance dataset |
| nba_performance_queries.sql | Complete collection of 15 analytical SQL queries |
| README.md | Project documentation |

## How to Run the Project

### Prerequisites

- MySQL Server 8.0 or later
- MySQL Workbench or another compatible SQL client
- NBA player performance CSV dataset

### Instructions

1. Download or clone this repository.
2. Open MySQL Workbench.
3. Create a database named nba_project.
4. Create the four relational tables using the original database schema.
5. Import and distribute the CSV data into the appropriate relational tables.
6. Open nba_performance_queries.sql.
7. Select the nba_project database.
8. Execute the SQL queries to generate analytical results.

The analytical queries require the normalized database tables to be created and populated before execution.

## Limitations

- The analysis is limited to the provided NBA dataset.
- Some queries apply minimum games-played or shot-attempt requirements.
- Statistical associations do not establish causation.
- The current queries do not filter or group results by season and are intended for the original dataset. Additional season conditions would be necessary for a multi-season database.

## Future Improvements

- Incorporate additional NBA seasons for historical comparisons.
- Develop interactive performance dashboards.
- Integrate Python for automated data processing and visualization.
- Implement automated data validation.
- Evaluate database indexing and query performance.
- Expand player and team performance metrics.

## Skills Demonstrated

- SQL Programming
- Database Design
- Database Normalization
- Relational Data Modeling
- Database Management
- Complex Query Development
- Statistical Analysis
- Analytical Problem-Solving
- Data Visualization

## Academic Affiliation

George Mason University

Department of Computational and Data Sciences

CDS 302 | Summer 2026
