# Assignment 12: Seaborn Data Visualization

## Assignment Overview
This assignment focuses on performing **Exploratory Data Analysis (EDA)using the **Seaborn** visualization library**.

The main objective is to understand how different types of Seaborn plots can be used to analyze and visualize relationships, distributions, categories, regression patterns, and multiple plots.


## 📊 Dataset Used
The main dataset used in this assignment is the **Student Depression Dataset**.
The dataset contains numerical and categorical columns such as:
- Age
- CGPA
- Gender
- Study Satisfaction
- Academic Pressure


Additional built-in datasets were also used for specific visualization tasks.
## 🛠️ Libraries Used
The following Python libraries were used:
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

# Tasks Completed

## Task 1: Relational Plots
Created relational plots using sns.relplot().
### Visualizations performed:
- Relational plot using two numerical columns.
- Relational plot with a categorical column using `hue`.
- Scatter-style relational plot.


## Task 2: Line Plot, Scatter Style & Faceting
Created line plots and explored faceting.
### Visualizations performed:
- Line plot using `sns.lineplot()`.
- Line plot with markers and a categorical column.
- Faceted relational plot using a categorical column.


## Task 3: Distribution Plots
Explored the distribution of numerical data.
### Visualizations performed:
- Histogram using sns.histplot().
- KDE plot using sns.kdeplot().
- Rug plot using sns.rugplot().
- Combined Histogram and KDE plot.


## Task 4: Bivariate Distribution Plots
Visualized the relationship between two numerical variables.
### Visualizations performed:
- Bivariate histogram.
- Bivariate KDE plot.


## Task 5: Matrix Plots
Explored relationships between multiple variables.
### Visualizations performed:
- Pair plot using `sns.pairplot()`.
- Heatmap for visualizing data patterns.


## Task 6: Categorical Plots
Visualized relationships between categorical and numerical variables.
### Visualizations performed:
- Bar plot.
- Box plot.
- Violin plot.
- Count plot.


## Task 7: Regression Plots
Visualized relationships and trends between numerical variables.
### Visualizations performed:
- Regression plot using `sns.regplot()`.
- Linear model plot using `sns.lmplot()` with a categorical column.


## Task 8: Multi-Plots & Figure-Level Plots
Explored figure-level plotting functions and multiple visualizations.
### Visualizations performed:
- Faceted relational plot.
- relplot() for relational visualization.
- catplot() for categorical visualization.
- displot() for distribution visualization.


## 📁 Project Structure
GenAI-Assignment12
├── GenAI_Assignment12_All_The_Tasks.ipynb
└── README.md


## ▶️ How to Run the Project
1. Download or clone the project files.
2. Make sure Python is installed.
3. Install the required libraries:
pip install numpy pandas matplotlib seaborn
4. Open the Jupyter Notebook:
jupyter notebook
5. Run the cells one by one to view the visualizations.


## 🎯 Key Learnings
Through this assignment, I learned:
- How to create relational plots using Seaborn.
- How to visualize data distributions using histograms and KDE plots.
- How to create categorical plots such as bar plots, box plots, and violin plots.
- How to visualize regression relationships.
- How to use figure-level plots such as relplot, catplot, and displot.
- How faceting can be used to compare data across different categories.
- How Seaborn helps in performing Exploratory Data Analysis visually.


## 🚀 Conclusion
This assignment provided hands-on experience with different **Seaborn visualization techniques**. By creating relational, distribution, categorical, regression, matrix, and multi-plots, I gained a better understanding of how data visualization helps in identifying patterns and relationships in a dataset.