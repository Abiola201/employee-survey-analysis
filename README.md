# Pierce County Employee Engagement Survey 2026

A Power BI dashboard analyzing 14,725 employee survey responses from Pierce County, WA, to identify which engagement questions employees agreed and disagreed with most, and how engagement patterns vary by department and role.

## Project Overview

This capstone project for the Digitaley Drive Data Analyst Bootcamp analyzes employee engagement survey data from Pierce County government. The survey asks 10 engagement questions on a 4-point agreement scale, and includes each respondent's role (Director, Manager, Supervisor, or Staff) and department.

**Questions this analysis answers:**
- Which survey questions did respondents agree with most, and which did they disagree with most?
- Are there meaningful patterns in engagement by department and role?
- What recommendations can be made to the employer based on these patterns?

## Dataset

- **Source:** Pierce County Employee Engagement Survey
- **Raw size:** 14,725 rows, 10 fields (Response ID, Status, Department, Director, Manager, Supervisor, Staff, Question, Response, Response Text)
- **Cleaned size:** 14,710 rows (15 exact duplicates removed), covering 1,471 unique respondents across 21 departments

## Data Cleaning (Power Query)

- Removed 15 exact duplicate rows
- Standardized inconsistent question text (whitespace, wording variants) into a clean `Question_Clean` field
- Converted the mixed text/numeric `Response` column into a clean numeric field, with blanks treated as null rather than zero
- Built a consolidated `Role` field from four binary flag columns (Director, Manager, Supervisor, Staff), with unflagged respondents labeled "Unspecified"

## Dashboard

Built in Power BI across 3 pages:
## Dashboard Screenshots

![Overview Page](images/Overview%20Employee%20Survey.png)

![Department & Role Page](images/Department%20%26%20Role.png)

![Recommendations Page](images/Recommendation.png)

1. **Overview** — overall KPIs (avg response, % agree/disagree, completion rate), and a sorted bar chart showing agreement by question
2. **Department & Role** — engagement patterns broken down by department and by role
3. **Recommendations** — data-driven recommendations for the employer

## Key Findings

- **"I have a best friend at work"** is the lowest-scoring question overall (45.8% agree), the weakest area by a wide margin
- **"I know what is expected of me at work"** is the strongest question (92.3% agree)
- Staff report lower engagement (2.92 avg) than Supervisors (3.14 avg)
- **Sheriff's Department** has the lowest average engagement (2.40) of any department with a meaningful sample size (1,800 responses)

## Tools Used

Power BI (Power Query, DAX, data modeling, dashboard design)

## Files in This Repository

- [Employee Survey Capstone.pbix](Employee%20Survey%20Capstone.pbix) — Power BI dashboard file
- `Employee_Survey_Capstone_Report.docx` — full written analysis report
- `Employee_Survey.xlsx` — original raw dataset
- Dashboard screenshots (`.png`)

## Author

Abiola Damilola Mercy — Data Analyst, Digitaley Drive Data Analyst Bootcamp
