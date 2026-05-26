**# Data Science Jobs SQL Analysis 💼**

**## Project Overview**
Used SQL to query and analyze a cleaned dataset of 672 data science job postings scraped from Glassdoor via Kaggle. Queries were written to explore hiring trends by sector, industry, location, and company rating. This project is the second phase of the Data Science Jobs analysis and data was cleaned in Excel prior to SQL querying.

**## Tools Used**
- DB Browser for SQLite
- SQL: SELECT, WHERE, GROUP BY, ORDER BY, DISTINCT, aggregate functions (COUNT, AVG)

**## Dataset**
- Source: Kaggle via Glassdoor
- Rows: 672 job postings
- Columns: Job Title, Salary Estimate, Job Description, Rating, Company Name, Location, Headquarters, Size, Founded, Type of Ownership, Industry, Sector

**## Questions Answered**

| # | Question | Result |
|---|---|---|
| 1 | First 10 rows | 10 rows returned |
| 2 | All unique sectors | 23 unique sectors |
| 3 | Job title, location and rating columns | 672 rows returned |
| 4 | Jobs located in San Francisco, CA | 69 postings |
| 5 | Jobs with rating above 4.0 | 225 postings |
| 6 | Jobs in Information Technology sector | 188 postings |
| 7 | Total job postings per sector | 23 sectors returned |
| 8 | Average rating per industry | 58 industries returned |
| 9 | Job count per location | 207 locations returned |
| 10 | Top 10 locations by job postings | San Francisco = 69, New York = 50 |
| 11 | Industries sorted by highest to lowest average rating | Transportation Equipment Manufacturing = 4.6 highest |
| 12 | Total number of job postings | 672 total |
| 13 | Overall average company rating | 3.59 out of 5 |
| 14 | Sector with most job postings | Information Technology = 188 |
| 15 | Top 5 sectors by job count with average rating | IT leads with 188 postings and 4.02 avg rating |

**## Key Findings**
- Information Technology dominates hiring with 188 of 672 postings confirming it as the primary sector for data science roles
- San Francisco leads all cities with 69 postings and New York follows with 50 suggesting strong geographic concentration on the coasts
- The overall average company rating is 3.59 out of 5 indicating moderate employee satisfaction across the industry
- Transportation Equipment Manufacturing and Video Games have the highest average ratings at 4.6 and 4.47 respectively suggesting smaller niche industries offer stronger employee experience
- Unknown sector accounts for 71 postings which is consistent with the data quality issue identified in the Excel cleaning phase

**## Business Recommendations**
- Data science job seekers should target Information Technology and Business Services sectors first as they represent the highest volume of opportunities
- Candidates outside San Francisco and New York should prioritize companies offering remote options given the strong geographic concentration of postings
- Companies in niche industries like Video Games and Publishing offer higher average ratings and may provide better employee satisfaction despite fewer openings

**## Related Project**
This analysis builds on the Data Science Jobs Analysis project completed in Excel. See that repository for full data cleaning documentation including handling of coded missing values represented as negative 1 across multiple columns.

---

Ready to paste into GitHub! 💪
