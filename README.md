# Student Performance Dashboard 📊

## Introduction
In this project, I worked with a student performance dataset containing academic and demographic information about students.
The main purpose of this analysis is to explore student scores across different demographic groups, and try to answer two main questions:
1. How do gender, race/ethnicity, and parental education level relate to student performance?
2. How are students distributed across different overall performance bands?

## Dataset
The dataset (`study_performance.csv`) contains records for 1,000 students, including:
- Gender and race/ethnicity group (`group A` to `group E`).
- Parental level of education.
- Scores used to calculate overall student performance.

## Tools Used
- Microsoft Power BI
- DAX (Data Analysis Expressions)

## DAX & Dashboard Design
I loaded the dataset into Power BI, wrote DAX measures and calculated columns to categorize student results, and designed the layout and visuals of the dashboard.
The main KPIs and DAX calculations shown in the dashboard include:
- **Total Students:** 1K
- **Average Overall Scores:** 203.31
- **High Performers Percentage:** 28.10%
- **Performance Band:** Categorized students into `High`, `Medium`, and `Low` performance levels.

## Dashboard Overview & Analysis
### 1. Performance by Gender and Race/Ethnicity
To answer the first question, I used a pie chart and a donut chart to compare student distribution and average scores across demographic groups.
- **Result:** Female students represent **53.17%** of the dataset compared to **46.83%** for male students. Across race/ethnicity groups, **Group E** achieved the highest average score (**218.26**), followed by **Group D** (**207.54**), **Group C** (**201.39**), **Group B** (**196.41**), and **Group A** (**188.98**).

### 2. Overall Performance & Parental Education Level
For the second question, I used horizontal bar charts to inspect the overall distribution of performance bands and break them down by parental education level.
- **Observation:** Most students fall into the **Medium** performance band (over 600 students), followed by **High**, while **Low** represents the smallest group. Across parental education levels, students whose parents hold an **associate's degree** or **some college** make up the largest student counts.

## Conclusion
From this dashboard, I found that the overall average score across the 1K students is 203.31, with 28.10% reaching the high performance band. Clear differences appear across race/ethnicity groups, with Group E leading in average score.

## Future Work
Some ideas that could make this dashboard better:
- Add individual subject breakdowns (Math, Reading, and Writing) with interactive slicers.
- Include test preparation course and lunch type filters to see their effect on performance bands.
- Add a drill-through page to view individual student details.

