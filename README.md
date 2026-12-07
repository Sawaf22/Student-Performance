# Student Performance Dashboard 📊

## Introduction
In this project, I worked with a student performance dataset containing academic and demographic information about students.
The main purpose of this analysis is to explore student grades across different subjects, and try to answer two main questions:
1. How do different factors (such as test preparation, parental education, and lunch type) affect student scores?
2. Which subjects have the highest and lowest performance levels across student groups?

## Dataset
The dataset contains information about students and their exam results, including:
- Gender and race/ethnicity group.
- Parental level of education.
- Lunch type and test preparation course status.
- Scores in Math, Reading, and Writing.

## Tools Used
- Microsoft Power BI
- Power Query (Data Cleaning & Transformation)
- DAX (Data Analysis Expressions)

## Data Preparation & Modeling
I started by loading the dataset into Power Query to inspect the columns, check data types, and look for missing or duplicate records.
To make the analysis easier to visualize, I created a few new columns and measures using DAX:
- **Total Score:** The sum of Math, Reading, and Writing scores for each student.
- **Average Score:** The overall average across the three subjects.
- **Pass/Fail Status:** Classified students based on whether they met the passing threshold.

## Dashboard Overview & Analysis
### 1. Impact of Test Preparation and Background Factors
To answer the first question, I used bar charts and KPI cards to compare average scores based on test preparation status and parental level of education.
- **Result:** Students who completed the test preparation course achieved higher average scores across all three subjects compared to those who did not.

### 2. Subject-Level Performance
For the second question, I compared the average scores and pass rates across Math, Reading, and Writing, broken down by gender and lunch type.
- **Observation:** Reading and Writing showed higher overall averages than Math, and students with standard lunch plans consistently scored higher than those with free/reduced lunch.

## Conclusion
From this dashboard, I found that completing test preparation courses and having standard lunch support have a noticeable positive impact on student performance. Overall, Math remains the most challenging subject compared to Reading and Writing.

## Future Work
Some ideas that could make this dashboard better:
- Add attendance rates and study hours to see their direct correlation with final grades.
- Include multi-year data to track student progress over different semesters.
- Build a drill-through page to inspect individual student records in more detail.
