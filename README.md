# Student Performance Data Analysis Using Python

<img width="729" height="517" alt="Screenshot 2026-11-30 160244" src="https://github.com/user-attachments/assets/b60aa2c6-282c-4148-8555-24654d69d39b" />

<img width="707" height="515" alt="Screenshot 2026-11-30 192721" src="https://github.com/user-attachments/assets/a8c0285c-3ea1-46d4-b6a4-66bcf6236594" />

<img width="695" height="549" alt="Screenshot 2026-11-30 191339" src="https://github.com/user-attachments/assets/c5cd5c1f-c7cc-410b-8f5f-286e605ecb57" />

<img width="721" height="545" alt="Screenshot 2026-11-30 190900" src="https://github.com/user-attachments/assets/49a19c57-2cc4-449a-a145-34547682bfae" />

## Project Overview

This project focuses on analyzing student performance using Python, Pandas, and Matplotlib.

It collects student information, explores the dataset, handles missing values, transforms data, performs statistical analysis, groups students based on Pass/Fail results, and visualizes student marks using a bar chart.

## Project Objectives

- Collect student information.
- Create a Pandas DataFrame.
- Explore the dataset using Pandas.
- Identify and handle missing values.
- Remove duplicate records.
- Calculate average, maximum, and minimum marks.
- Classify students into Pass and Fail categories.
- Group and sort student records.
- Visualize student marks using Matplotlib.

## Technologies Used

- Python
- Pandas
- Matplotlib
- Jupyter Notebook

## Project Structure

```text
student-performance-analysis/
│
├── student_analysis.py
├── README.md
├── requirements.txt
└── .gitignore
```

## Dataset Description

The sample dataset contains the following columns:

| Column | Description |
|---|---|
| Name | Student name |
| Age | Student age |
| Marks | Marks obtained by the student |
| Result | Pass or Fail status |

## Data Analysis Operations

1. Data Collection
2. DataFrame Creation
3. Data Exploration
4. Data Cleaning
5. Data Transformation
6. Statistical Analysis
7. GroupBy Operations
8. Sorting
9. Data Visualization

## Data Cleaning

- Identified missing values using `isnull()`.
- Replaced missing marks with the average marks using `fillna()`.
- Removed duplicate records using `drop_duplicates()`.

## Data Transformation

Created a new Result column using a lambda function.

- Marks greater than or equal to 50: Pass
- Marks below 50: Fail

## Statistical Analysis

Calculated:

- Average marks using `mean()`
- Maximum marks using `max()`
- Minimum marks using `min()`
- Total students using `len()`

## Data Visualization

Used Matplotlib to create a bar chart showing student names and their marks.

## How to Run the Project

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Open the project folder

```bash
cd student-performance-analysis
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Python program

```bash
python student_analysis.py
```

## Expected Results

The program displays:

- Original student dataset
- First five and last five rows
- Dataset information
- Statistical summary
- Missing values
- Transformed student records
- Average, maximum, and minimum marks
- Pass/Fail group analysis
- Sorted student marks
- Student performance bar chart

## Future Improvements

- Use a real-world student performance dataset.
- Add attendance and assignment marks.
- Analyze subject-wise performance.
- Compare student performance across different classes.
- Create an interactive dashboard using Streamlit.

## Author


Divya Devarashetti


Student Performance Data Analysis using Python, Pandas, and Matplotlib.
