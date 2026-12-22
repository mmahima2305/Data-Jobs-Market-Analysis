# Data Jobs Market Analysis Using Excel

## Project Overview

This project explores the data job market to understand the relationship between technical skills, job roles, geographic location and salaries. Using Microsoft Excel, raw job posting data was transformed into a relational data model and analysed through interactive PivotTables, slicers and visualizations.

The objective is to identify high-demand skills, evaluate their associated salary potential and provide data-driven insights for aspiring data professionals.

## Business Questions

1. What are the most in-demand technical skills across selected data roles?
2. Is there a relationship between the number of skills requested and median salary?
3. How do salaries differ across job roles and geographic locations?
4. Which skills combine strong market demand with attractive salaries?

## Tools and Technologies

- **Microsoft Excel:** Data analysis and visualization
- **Power Query:** Data cleaning, transformation and normalization
- **Power Pivot:** Relational data modelling and analytical calculations
- **DAX (Data Analysis Expressions):** Measures and filter-context calculations
- **PivotTables and PivotCharts:** Data aggregation and visualization
- **Slicers:** Interactive filtering by country and job role

## Dataset Overview

The dataset contains job postings covering 10 job categories, including Data Analyst, Data Engineer, Data Scientist, Business Analyst, Cloud Engineer, Software Engineer, Machine Learning Engineer and senior data roles.

Key fields include job ID, job title, location, country, company, posting date, employment type, remote-work indicator, salary and technical skills.

## Data Cleaning and Transformation

### 1. Job Postings Table (`data_jobs_all`)

Power Query was used to prepare the main job postings table:

- Promoted column headers and assigned appropriate data types.
- Standardized job platform names by removing redundant prefixes.
- Extracted date and month information from posting timestamps.
- Created an adjusted hourly salary field through a multiplication transformation.
- Added a unique job identifier using an index column.
- Reorganized columns for analysis and modelling.

![Job postings Power Query](images/power_query_jobs.png)

![Job postings transformation steps](images/jobs_applied_steps.png)

### 2. Skills Table (`data_jobs_skills`)

The original skills field contained multiple skills within a single job posting. To enable skill-level analysis, the following transformations were performed:

- Retained job identifiers and skill information.
- Removed brackets and quotation marks from skill lists.
- Split skills using a delimiter and unpivoted the resulting columns.
- Trimmed whitespace and standardized capitalization.
- Applied conditional transformations and removed unnecessary columns.

This created a normalized structure with individual skills represented as separate rows for each job ID.

![Skills Power Query](images/power_query_skills.png)

![Skills transformation steps](images/skills_applied_steps.png)

## Data Modelling and DAX

A one-to-many relationship was established between `data_jobs_all` and `data_jobs_skills` using `job_id` as the common key. This allows job-level attributes to filter associated skill records without flattening the entire dataset into a single table.

![Power Pivot data model](images/data_model.png)

The analysis uses measures including distinct job count, median salary, skill count, skills per job, skill likelihood and US/non-US median salaries.

The distinct job count uses `DISTINCTCOUNT` to avoid counting the same posting multiple times. Skill likelihood represents the proportion of relevant job postings requesting a particular skill; skills per job measures the average number of skill records per posting.

![Power Pivot measures](images/power_pivot_dax.png)

## Exploratory Data Analysis and Key Findings

### 1. Most In-Demand Skills

The saved skill-demand analysis is filtered to Data Engineer roles in the United States.

![Top skills](images/top_skills.png)

| Skill | Skill likelihood |
|---|---:|
| SQL | 49.08% |
| Python | 46.13% |
| AWS | 30.33% |
| Spark | 22.11% |
| Azure | 21.55% |
| Snowflake | 17.23% |
| Java | 16.39% |
| Hadoop | 12.22% |
| Kafka | 11.87% |
| NoSQL | 11.46% |

**Key insights:** SQL and Python dominate the selected job market. AWS appears in approximately three out of ten postings, while Spark, Azure and Snowflake highlight the importance of cloud platforms and large-scale data processing. Percentages are not mutually exclusive because a posting can request multiple skills.

### 2. Relationship Between Skills and Salary

![Salary versus skills](images/salary_vs_skills.png)

| Job role | Median annual salary (USD) | Average skills per job |
|---|---:|---:|
| Senior Data Scientist | $155,000 | 5.26 |
| Senior Data Engineer | $147,500 | 8.14 |
| Data Scientist | $127,500 | 4.93 |
| Data Engineer | $125,000 | 6.96 |
| Senior Data Analyst | $111,175 | 4.35 |
| Machine Learning Engineer | $107,550 | 5.28 |
| Software Engineer | $99,150 | 5.54 |
| Data Analyst | $90,000 | 3.60 |
| Cloud Engineer | $90,000 | 4.80 |
| Business Analyst | $85,000 | 3.30 |

The saved analysis reports an overall median salary of **$115,000** and an average of **5.12 skills per posting**. Across the ten role-level observations, the Pearson correlation between median salary and average skills requested is approximately **+0.68**.

**Key insights:** Senior Data Engineers have the highest average skill requirement (8.14), while Senior Data Scientists have the highest median salary ($155,000). Data Engineers earn approximately 38.9% more than Data Analysts at the median. The positive association suggests that broader skill requirements often accompany higher-paying roles, but the highest-paying role does not require the most skills. Skill specialization, seniority and other factors may also matter. Correlation does not establish causation.

### 3. Geographic Salary Analysis

An interactive country slicer enables comparisons between selected-country salaries and US/non-US benchmarks.

![Country salary comparison](images/country_salary_analysis.png)

| Salary benchmark | Median annual salary (USD) |
|---|---:|
| United States | $118,940 |
| Non-US | $111,175 |
| Australia (screenshot selection) | $118,500 |
| Argentina (saved workbook selection) | $97,528 |

The US benchmark is approximately 7.0% higher than the non-US benchmark. The Australian selection shows median salaries of $157,500 for both Software Engineers and Senior Data Scientists, compared with $100,500 for Data Analysts.

**Key insights:** Compensation varies substantially by role and country. The interactive slicer makes it possible to investigate these differences without rebuilding the analysis. Country comparisons should be interpreted with consideration for sample size, cost of living and differences in the mix of roles.

### 4. Skill Demand vs. Salary Potential

The saved skill-salary analysis is filtered to Data Analyst roles.

![Skill salary and demand](images/skill_salary_analysis.png)

| Skill | Median annual salary (USD) | Skill likelihood |
|---|---:|---:|
| Python | $98,500 | 28.78% |
| Oracle | $95,000 | 6.55% |
| Tableau | $95,000 | 28.37% |
| R | $92,514 | 16.06% |
| SQL | $92,500 | 52.39% |
| Power BI | $90,000 | 16.96% |
| SAS | $90,000 | 17.49% |
| PowerPoint | $85,000 | 9.07% |
| Excel | $84,500 | 39.96% |
| Word | $80,850 | 9.78% |

**Key insights:** SQL has the highest demand among the displayed skills, while Python has the highest associated median salary. Tableau combines a $95,000 median salary with 28.37% demand. Excel remains a widely requested foundational skill. Oracle illustrates that a relatively high associated salary does not necessarily imply broad demand.

These figures represent salaries of postings requesting each skill, not the independent salary premium caused by learning that skill.

## Conclusion

- SQL and Python are strong foundational skills for data careers, particularly in the analysed engineering and analyst roles.
- Cloud technologies and distributed processing tools are important for data engineering positions.
- Higher-paying roles generally request broader skill sets, although skill relevance and specialization matter alongside quantity.
- Salary expectations vary across job roles and geographic markets.
- For aspiring Data Analysts, SQL, Excel, Python and visualization tools such as Tableau and Power BI offer a practical combination of foundational and analytical capabilities.

## Limitations

- Results reflect the supplied dataset and saved filter selections, not live labour-market conditions.
- Salary results depend on postings with available salary information; missing salaries and small country-role samples may affect comparisons.
- Skill frequencies can overlap, and salary associations do not establish causation.
- The total number of underlying postings was not independently verified from the embedded data model.

## Repository Structure

```text
Data-Jobs-Market-Analysis/
├── 1_Project_Analysis.xlsx
├── README.md
└── images/
    ├── power_query_jobs.png
    ├── jobs_applied_steps.png
    ├── power_query_skills.png
    ├── skills_applied_steps.png
    ├── data_model.png
    ├── power_pivot_dax.png
    ├── top_skills.png
    ├── salary_vs_skills.png
    ├── country_salary_analysis.png
    └── skill_salary_analysis.png
```

## How to Use

1. Download `1_Project_Analysis.xlsx` and open it in desktop Microsoft Excel with Power Pivot support.
2. Explore the `Salary_Vs_Skills`, `Salary_Analysis`, `Skill_Job_Analysis` and `Skill_Salary_Analysis` worksheets.
3. Use the available slicers to explore different countries and job roles.
4. Open Power Query and Power Pivot to inspect transformations, relationships and measures. Refreshing queries may require access to the original source data.

## Acknowledgements

The supplied workbook metadata credits Luke Barousse. The original dataset and tutorial should be credited according to their applicable terms when publishing this project.
