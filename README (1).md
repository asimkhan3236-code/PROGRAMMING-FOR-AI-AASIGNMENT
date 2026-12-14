# Student Performance Analysis

**Course:** Programming Fundamentals for Artificial Intelligence (PFAI) – Minor Assignment
**Author:** *(your name, roll number, section)*

## Purpose

A university wants to understand how its students are performing and prepare their records for a future
machine learning task (predicting whether a student will **pass or fail**). This project analyzes and
visualizes student data, prepares it for machine learning, and is managed with Git and GitHub.

> No machine learning model is trained in this project. The goal is only to **prepare** the data.

## Tools and Libraries

- Python 3
- Jupyter Notebook
- Pandas – dataset creation and analysis
- NumPy – numerical helpers
- Matplotlib – data visualization
- Scikit-learn – `train_test_split` for splitting the data
- Git and GitHub – version control

## Features

- **Part 1:** Creates a DataFrame of 18 students (Attendance, Study_Hours, Assignment_Marks, Quiz_Marks, Final_Marks) and shows the shape, data types, missing values, and the average/highest/lowest Final_Marks.
- **Part 2:** Five customized graphs – line chart, vertical bar chart, horizontal bar chart, scatter plot, and histogram.
- **Part 3:** Interpretation of the graphs (top/bottom students, low attendance, study hours vs marks, most common marks range, overall observations).
- **Part 4:** Creates the `Pass` column (Final_Marks >= 60 → 1, otherwise 0) and separates features `X` and target `y`.
- **Part 5:** Splits the data into `X_train`, `X_test`, `y_train`, `y_test` (`test_size=0.25`, `random_state=42`) and verifies that the rows match.

## Project Structure

```
Student_Performance_Analysis/
├── Student_Performance_Analysis.ipynb   # main notebook (all code, outputs and explanations)
├── README.md                            # project description
└── .gitignore                           # files Git should ignore
```

## How to Run

1. Install Python 3 and the required libraries:
   ```bash
   pip install notebook pandas numpy matplotlib scikit-learn
   ```
2. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/Student_Performance_Analysis.git
   cd Student_Performance_Analysis
   ```
3. Start Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
4. Open `Student_Performance_Analysis.ipynb` and choose **Kernel → Restart & Run All**.
