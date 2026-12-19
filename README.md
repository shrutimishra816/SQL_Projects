# Job Market Analysis for Data Analysts (SQL)
 
## Introduction
 
This project uses SQL to explore the data analyst job market. It looks at which roles pay the most, which skills employers ask for, and which skills are worth learning first because they combine high demand with high pay.
 
The SQL queries are in the [Queries](/Queries/) folder. The database setup scripts are in the [sql_load](/sql_load/) folder.
 
## Background
 
I built this project to understand what the data analyst job market looks like, so I could focus my learning on the skills employers value most. I am working towards MIS Analyst and Python Developer roles, so I wanted to answer these questions with data:
 
1. What are the top-paying remote Data Analyst jobs?
2. What skills do those top-paying jobs require?
3. What skills are most in demand for Data Analysts in India?
4. Which skills are associated with the highest average salaries?
5. Which skills are the most optimal to learn (high demand and high pay)?
 
## Tools I used
 
- **SQL:** the core language used for all analysis.
- **PostgreSQL:** the database system that stores and queries the job-posting data.
- **pgAdmin:** for managing the database and loading the CSV files.
- **Visual Studio Code:** for writing and organizing the SQL scripts.
- **Git and GitHub:** for version control and sharing the project.
 
## The Analysis
 
### Database Setup
 
The database has four tables, created in `sql_load/2_create_tables.sql`:
 
- `job_postings_fact`: job postings with title, location, schedule, salary, and posting date.
- `company_dim`: company details.
- `skills_dim`: the list of skills.
- `skills_job_dim`: a bridge table linking jobs to skills.
 
I used primary keys, a composite key on the bridge table, and foreign keys to keep the data consistent. I also added indexes on the join columns to improve query performance. The CSV files were loaded with `COPY`.
 
### 1. Top-Paying Data Analyst Jobs
 
I filtered Data Analyst postings to remote roles with a listed salary, joined them to the company table, and ranked them by average yearly salary to get the top 10.
 
```sql
SELECT
    job_id,
    job_title_short,
    job_location,
    job_schedule_type,
    salary_year_avg,
    job_posted_date,
    name AS company_name
FROM
    job_postings_fact
LEFT JOIN
    company_dim ON job_postings_fact.company_id = company_dim.company_id
WHERE
    job_title_short = 'Data Analyst' AND
    job_location = 'Anywhere' AND
    salary_year_avg IS NOT NULL
ORDER BY
    salary_year_avg DESC
LIMIT 10;
```
 
![Top 10 remote Data Analyst postings by average annual salary](images/1_top_paying_jobs.png)
*Top 10 remote Data Analyst postings by average annual salary.*
 
**Key findings:**
 
- Salaries in the top 10 range from **$184,000 to $650,000**.
- The highest-paying posting (Mantys, **$650,000**) is far above the rest, so it is an outlier. The next highest is Meta at $336,500, followed by AT&T at about $255,830.
- Employers come from several industries, including tech, telecom, and healthcare.
 
### 2. Skills for Top-Paying Jobs
 
I used a CTE to hold the top 10 jobs from the first query, then joined them to the skills tables to see which skills those jobs require.
 
```sql
WITH top_paying_jobs AS (
    SELECT
        job_id,
        job_title_short,
        salary_year_avg,
        name AS company_name
    FROM
        job_postings_fact
    LEFT JOIN
        company_dim ON job_postings_fact.company_id = company_dim.company_id
    WHERE
        job_title_short = 'Data Analyst' AND
        job_location = 'Anywhere' AND
        salary_year_avg IS NOT NULL
    ORDER BY
        salary_year_avg DESC
    LIMIT 10
)
 
SELECT
    top_paying_jobs.*,
    skills
FROM
    top_paying_jobs
INNER JOIN skills_job_dim ON top_paying_jobs.job_id = skills_job_dim.job_id
INNER JOIN skills_dim ON skills_job_dim.skill_id = skills_dim.skill_id
ORDER BY
    top_paying_jobs.salary_year_avg DESC;
```
 
![Skills in top-paying Data Analyst postings](images/2_top_paying_job_skills.png)
*Number of top-paying postings mentioning each skill.*
 
**Key findings:**
 
- **SQL** is the most requested skill, appearing in 8 postings, followed by **Python** (7) and **Tableau** (6).
- **R** appears in 4 postings, while **Excel**, **pandas**, and **Snowflake** each appear in 3.
- Cloud and collaboration tools such as AWS, Azure, Jira, and Confluence show up in 2 postings each.
- Only 8 of the 10 postings have skills listed, because the `INNER JOIN` drops postings with no skill data.
 
### 3. Most In-Demand Skills in India
 
I counted how often each skill appears in Data Analyst job postings located in India.
 
```sql
SELECT
    skills,
    COUNT(job_postings_fact.job_id) AS demand_count
FROM
    job_postings_fact
INNER JOIN skills_job_dim ON job_postings_fact.job_id = skills_job_dim.job_id
INNER JOIN skills_dim ON skills_job_dim.skill_id = skills_dim.skill_id
WHERE
    job_postings_fact.job_title_short = 'Data Analyst' AND
    job_location = 'India'
GROUP BY
    skills
ORDER BY
    demand_count DESC;
```
 
![Top 5 Data Analyst skills in India](images/3_top_demanded_skills.png)
*Top 5 skills by number of Data Analyst job postings in India.*
 
**Key findings:**
 
| Skill | Postings |
|-------|----------|
| SQL | 1,016 |
| Excel | 717 |
| Python | 687 |
| Tableau | 545 |
| Power BI | 402 |
 
SQL leads by a wide margin, so it is the most important skill to learn first for Data Analyst jobs in India. Excel and Python come next, with Tableau and Power BI as the main visualization tools employers ask for.
 
### 4. Top-Paying Skills
 
I calculated the average salary for each skill across remote Data Analyst postings that list a salary.
 
```sql
SELECT
    skills,
    ROUND(AVG(salary_year_avg), 0) AS avg_salary
FROM
    job_postings_fact
INNER JOIN skills_job_dim ON job_postings_fact.job_id = skills_job_dim.job_id
INNER JOIN skills_dim ON skills_job_dim.skill_id = skills_dim.skill_id
WHERE
    job_title_short = 'Data Analyst'
    AND salary_year_avg IS NOT NULL
    AND job_work_from_home = True
GROUP BY
    skills
ORDER BY
    avg_salary DESC
LIMIT 25;
```
 
![Data Analyst skills by average salary](images/4_top_paying_skills.png)
*Top 25 skills by average salary in remote postings with reported salaries.*
 
**Key findings:**
 
- **PySpark** has the highest average salary at **$208,172**, followed by **Bitbucket** ($189,155), **Couchbase** and **Watson** (both $160,515), and **DataRobot** ($155,486).
- Python libraries and tools such as **pandas** ($151,821), **Jupyter** ($152,777), and **NumPy** ($143,513) are well paid.
- Big data and engineering tools (Databricks, Kubernetes, Airflow, Scala) also appear, which suggests that analysts who work with data engineering tools earn more.
- These averages do not show how many postings each skill appears in, so skills with only a few postings may look better paid than they really are.
 
### 5. Most Optimal Skills to Learn
 
I combined demand and average salary using two CTEs, to find skills that are both frequently requested and well paid for remote Data Analyst roles.
 
```sql
WITH skills_demand AS (
    SELECT
        skills_dim.skill_id,
        skills_dim.skills,
        COUNT(skills_job_dim.job_id) AS demand_count
    FROM job_postings_fact
    INNER JOIN skills_job_dim ON job_postings_fact.job_id = skills_job_dim.job_id
    INNER JOIN skills_dim ON skills_job_dim.skill_id = skills_dim.skill_id
    WHERE
        job_title_short = 'Data Analyst'
        AND salary_year_avg IS NOT NULL
        AND job_work_from_home = TRUE
    GROUP BY
        skills_dim.skill_id,
        skills_dim.skills
),
 
average_salary AS (
    SELECT
        skills_job_dim.skill_id,
        ROUND(AVG(job_postings_fact.salary_year_avg), 0) AS avg_salary
    FROM job_postings_fact
    INNER JOIN skills_job_dim ON job_postings_fact.job_id = skills_job_dim.job_id
    INNER JOIN skills_dim ON skills_job_dim.skill_id = skills_dim.skill_id
    WHERE
        job_title_short = 'Data Analyst'
        AND salary_year_avg IS NOT NULL
        AND job_work_from_home = TRUE
    GROUP BY
        skills_job_dim.skill_id
)
 
SELECT
    skills_demand.skill_id,
    skills_demand.skills,
    skills_demand.demand_count,
    average_salary.avg_salary
FROM skills_demand
INNER JOIN average_salary ON skills_demand.skill_id = average_salary.skill_id
ORDER BY
    skills_demand.demand_count DESC;
```
 
![Demand and salary for Data Analyst skills](images/5_optimal_skills.png)
*Posting count and average annual salary for the 10 most frequent skills in remote postings with salary data.*
 
**Key findings:**
 
| Skill | Postings | Avg. salary |
|-------|----------|-------------|
| SQL | 398 | $97,237 |
| Excel | 256 | $87,288 |
| Python | 236 | $101,397 |
| Tableau | 230 | $99,288 |
| R | 148 | $100,499 |
| Power BI | 110 | $97,431 |
| SAS | 63 | $98,902 |
| PowerPoint | 58 | $88,701 |
| Looker | 49 | $103,795 |
| Word | 48 | $82,576 |
 
- **SQL** is by far the most requested skill (398 postings) with a solid average salary of about $97K.
- **Python** and **Tableau** pair high demand (236 and 230 postings) with higher pay (about $101K and $99K).
- **Excel** is widely requested but pays less than the other core skills (about $87K).
- **Looker** has the highest average salary of the ten (about $104K) but far fewer postings (49).
 
## What I learned
 
- **Database design:** how to structure fact, dimension, and bridge tables, and how primary, composite, and foreign keys keep data consistent.
- **Performance:** how indexes on join columns support faster queries.
- **Joins:** combining multiple tables with `INNER JOIN` and `LEFT JOIN` to answer one business question.
- **CTEs:** breaking complex logic into readable steps and reusing results from one query in another.
- **Aggregation:** using `COUNT`, `AVG`, `ROUND`, and `GROUP BY` to turn raw rows into insights.
- **Conditional logic:** using `CASE` expressions to categorize data, such as labeling jobs as Local, Remote, or Onsite.
- **Data loading:** importing CSV data into PostgreSQL with `COPY` and troubleshooting file permission issues.
- **Reading results carefully:** outliers (like the $650,000 posting) and small sample sizes can distort averages, and an `INNER JOIN` can silently drop rows that have no match.
- **Asking the right questions:** turning a broad goal ("what should I learn?") into specific, answerable queries.
 
## Conclusions
 
### Insights
 
1. **Top remote Data Analyst jobs pay $184,000 to $650,000**, though the highest figure is an outlier and the typical top salary is closer to $185,000 to $335,000.
2. **SQL is the most important skill.** It appears in 8 of the 8 top-paying postings with skills listed, tops the demand list in India (1,016 postings), and is the most requested skill in remote roles (398 postings).
3. **Python and Tableau are the next best skills to learn.** They rank just behind SQL in demand and pay about $99K to $101K on average.
4. **In India, employers most often ask for SQL, Excel, Python, Tableau, and Power BI.**
5. **Specialized tools pay the most.** PySpark ($208,172), Bitbucket, Couchbase, and Watson have the highest average salaries, though they appear in far fewer postings than the core skills.
 
### Closing Thoughts
 
This project strengthened my SQL skills and showed me how data can guide career decisions. The results suggest building a strong base in SQL, Python, and a visualization tool (Tableau or Power BI), then adding specialized skills such as PySpark for higher pay. Possible next steps include comparing salaries across locations, adding posting counts to the salary analysis, and extending the work to other job titles.
 