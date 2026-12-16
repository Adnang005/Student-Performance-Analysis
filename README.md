# Student-Performance-Analysis

## Syntecxhub Data Analysis Internship Project

### Project Overview

The Student Performance Analysis project focuses on exploring and analyzing student academic performance using Python and Power BI.

The objective is to identify patterns in students' mathematics grades and understand how factors such as study time, previous failures, absences, gender, and parental education relate to academic performance.

The project uses data analysis, data cleaning, exploratory data analysis (EDA), data visualization, and dashboard development to generate meaningful insights.

### Project Objectives

- Understand and analyze student academic performance.
- Clean and preprocess the student dataset.
- Analyze final grades and grade distributions.
- Compare academic performance by gender and school.
- Explore the relationship between study time and final grades.
- Analyze the relationship between absences, previous failures, and academic performance.
- Identify students who may need additional academic support.
- Develop an interactive Power BI dashboard.

### Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Microsoft Power BI
- GitHub

### Dataset Information

**Dataset:** Student Performance Dataset

**Source:** UCI Machine Learning Repository

Dataset link: https://archive.ics.uci.edu/dataset/320/student+performance

The dataset contains 395 student records and 33 attributes in the mathematics dataset.

Important columns include:

| Column | Description |
|---|---|
| school | Student's school |
| sex | Student's gender |
| age | Student's age |
| studytime | Weekly study time category |
| failures | Number of previous class failures |
| absences | Number of school absences |
| Medu | Mother's education level |
| Fedu | Father's education level |
| G1 | First-period grade |
| G2 | Second-period grade |
| G3 | Final mathematics grade |

**Dataset limitation:** This analysis focuses on mathematics performance. It does not contain separate subject marks for multiple subjects or a direct attendance percentage.

### Project Workflow

**1. Data Loading**
- Imported the dataset using Pandas.
- Inspected the dataset structure and dimensions.

**2. Data Understanding**
- Examined rows and columns.
- Reviewed data types and descriptive statistics.
- Checked missing values and duplicate records.

**3. Data Cleaning**
- Checked missing values and duplicate records.
- Reviewed data types and invalid values.
- Checked possible outliers.
- Prepared a cleaned dataset for analysis.

**4. Exploratory Data Analysis**
- Analyzed student age distribution.
- Examined gender and school distributions.
- Analyzed G1, G2, and G3 grade distributions.
- Compared academic performance across groups.

**5. Statistical and Relationship Analysis**
- Examined study time versus final grades.
- Analyzed absences versus final grades.
- Explored previous failures and academic performance.
- Examined parental education and final grades.
- Investigated correlations between numerical variables.

**6. Advanced Analysis**
- Categorized students into Low, Medium, and High performance levels.
- Identified students who may need academic support.
- Compared pass rates between schools.
- Analyzed performance across study-time categories.

### Performance Classification

For this project, the following categories are used:

| Final Grade (G3) | Performance Level |
|---|---|
| 0–9 | Low |
| 10–14 | Medium |
| 15–20 | High |

A grade of 10 or above is used as the project's analytical pass threshold. This is a project definition, not a universal grading standard.

### Power BI Dashboard

The dashboard is designed to provide an interactive overview of student performance.

**Key Performance Indicators (KPIs):**
- Total Students
- Average Final Grade
- Pass Percentage
- Students Needing Support

**Planned Visualizations:**
- Average Grade by Gender
- Study Time vs Final Grade
- Final Grade Distribution
- Pass vs Fail Analysis
- Average Grade by School
- Absences vs Final Grade
- Previous Failures vs Final Grade
- Mother's Education vs Final Grade
- Grade Progression (G1, G2, G3)
- Performance Level by Gender

**Interactive Filters (Slicers):**
- School
- Gender
- Age
- Study Time
- Performance Level

### Expected Outcomes

- Better understanding of student academic performance.
- Identification of factors associated with final mathematics grades.
- Comparison of academic performance across student groups.
- Identification of students who may benefit from additional support.
- An interactive dashboard for exploring academic data.

### Project Files

The repository is organized to include:

- Python analysis notebook
- Original dataset or dataset source information
- Cleaned dataset
- Data analysis visualizations
- Power BI dashboard file
- Project documentation

### Conclusion

This project demonstrates practical data analysis skills, including data cleaning, exploratory data analysis, statistical analysis, visualization, and interactive dashboard development.

It provides an opportunity to turn raw student data into meaningful academic insights using Python and Microsoft Power BI.

### Internship

**Organization:** Syntecxhub

**Project:** Student Performance Analysis

**Domain:** Data Analysis

**Author:** Adnan Qureshi

