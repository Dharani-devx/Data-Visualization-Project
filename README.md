# Data Visualization Project

Student Performance Analysis using Python (Matplotlib, Seaborn, pandas)

## Overview

This project turns raw student marks into clear visuals and a short data story. A dataset of **30 students** with marks in **Maths, Physics and Chemistry** is analysed to understand how the class is performing and which students need support.

## Dataset

| Column    | Description                                        |
|-----------|----------------------------------------------------|
| Student   | Student name                                       |
| Maths     | Marks in Maths                                     |
| Physics   | Marks in Physics                                   |
| Chemistry | Marks in Chemistry                                 |
| Total     | Sum of the three subjects (calculated)             |
| Average   | Average of the three subjects (calculated)         |
| Level     | Needs Support (<80), Good (80-90), Excellent (90+) |

## Visualizations created

1. **Bar chart:** average marks by subject
2. **Boxplot:** marks distribution and spread for each subject
3. **Horizontal bar chart:** top 10 students by average marks
4. **Grouped bar chart:** subject marks of every student
5. **Pie chart:** students by performance level
6. **Heatmap:** correlation between subject marks
7. **Dashboard:** four key charts combined in one view

## Key insights

- The class average is **85.47**, and all three subjects have almost the same average (Maths 85.53, Physics 85.17, Chemistry 85.70).
- **Maths has the widest spread** (std = 6.88), so results vary more between students.
- **Swathi** is the top performer with a total of 281.
- Performance levels: **8 Excellent, 16 Good, 6 Needs Support**.
- Students with an average below 80 (**Divya, Rahul, Ravi, Gokul, Pooja, Praveen**) can be given extra classes.
- Subject marks are positively correlated (Maths-Chemistry 0.87, Maths-Physics 0.68, Physics-Chemistry 0.60), so students who do well in one subject tend to do well in the others.

## Tools and libraries

- Python 3
- pandas
- matplotlib
- seaborn

## Project files

- `TASK_3_DATA_VISUALIZATION.ipynb` - code with output
- `student_performance.csv` - dataset
- `task3_output.pdf` - all output charts and insights

## Output

![Output](task3_output.png)

## Note

The dataset is a small sample created for learning purposes.

## Author

Dharani Ramalingam
