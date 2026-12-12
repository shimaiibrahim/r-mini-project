# R Mini Project - Student Behaviour and Career Preferences

Mini project for Introduction to Applied Computing using R.

Two datasets of 100 students each, merged on student_id:
- Student_Tech_Spending_Numeric.csv - study hours, tech spending, GPA, courses completed, coffee spending
- Student_Career_Preferences_Categorical.csv - preferred track, OS, internship completion, R level, employment status

What r_mini_project.R does:
1. Reads and merges the two files
2. Descriptive statistics with summary() and psych::describe()
3. Three plots: histogram, boxplot, bar chart
4. Chi-square test between preferred track and internship completion

Result: chi-square(3, N = 99) = 4.58, p = .205, Cramer's V = .22 - no significant association.
