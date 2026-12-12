library(readr)
library(psych)

numeric_data <- read_csv(
  "Student_Tech_Spending_Numeric.csv")
categorical_data <- read_csv(
  "Student_Career_Preferences_Categorical.csv")

print(numeric_data)
print(categorical_data)

View(numeric_data)
View(categorical_data)

names(numeric_data)
names(categorical_data)

dim(numeric_data)
dim(categorical_data)

str(numeric_data)
str(categorical_data)

student_data <- merge(x = numeric_data,
                      y = categorical_data,
                      by = "student_id")

student_data$internship_completed[
  student_data$internship_completed == ""] <- NA

nrow(numeric_data)
nrow(categorical_data)
nrow(student_data)

head(student_data)

summary(student_data)

describe(student_data[, c(
  "weekly_study_hours", "gpa",
  "monthly_tech_spending_usd",
  "online_courses_completed",
  "monthly_coffee_spending_usd")])

mean(student_data$weekly_study_hours,
     na.rm = TRUE)
median(student_data$weekly_study_hours,
       na.rm = TRUE)

var(student_data$weekly_study_hours,
    na.rm = TRUE)
sd(student_data$weekly_study_hours,
   na.rm = TRUE)
IQR(student_data$weekly_study_hours,
    na.rm = TRUE)
range(student_data$weekly_study_hours,
      na.rm = TRUE)

summary(student_data$weekly_study_hours)

mean(student_data$monthly_tech_spending_usd,
     na.rm = TRUE)
median(student_data$monthly_tech_spending_usd,
       na.rm = TRUE)
var(student_data$monthly_tech_spending_usd,
    na.rm = TRUE)
sd(student_data$monthly_tech_spending_usd,
   na.rm = TRUE)
IQR(student_data$monthly_tech_spending_usd,
    na.rm = TRUE)
range(student_data$monthly_tech_spending_usd,
      na.rm = TRUE)
summary(student_data$monthly_tech_spending_usd)

hist(student_data$monthly_tech_spending_usd,
     main = "Tech spending",
     xlab = "Spending (USD)",
     ylab = "Number of students",
     col = "lightblue")

boxplot(monthly_tech_spending_usd ~ internship_completed,
        data = student_data,
        main = "Tech spending by internship",
        xlab = "Internship completed",
        ylab = "Spending (USD)",
        col = "lightgreen")

barplot(table(student_data$preferred_track),
        main = "Preferred track",
        xlab = "Track",
        ylab = "Number of students",
        col = "lightyellow")

table(student_data$preferred_track)
table(student_data$internship_completed)

contingency_table <- xtabs(
  ~ preferred_track + internship_completed,
  data = student_data)
contingency_table

prop.table(contingency_table)
prop.table(contingency_table, 1)
prop.table(contingency_table, 2)

round(prop.table(contingency_table,
                 1) * 100, 1)
round(prop.table(contingency_table,
                 2) * 100, 1)

chi_result <- chisq.test(contingency_table)
chi_result

chi_result$observed
chi_result$expected
chi_result$residuals
round(chi_result$residuals, 2)

n_total <- sum(contingency_table)
k <- min(nrow(contingency_table),
         ncol(contingency_table))
cramers_v <- sqrt(
  as.numeric(chi_result$statistic) /
    (n_total * (k - 1)))
cramers_v

phi <- sqrt(
  as.numeric(chi_result$statistic) / n_total)
phi
