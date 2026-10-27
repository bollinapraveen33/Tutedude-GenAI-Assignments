# Assignment 11: Matplotlib --- Core Plot Types & Visualization

## Overview

This assignment demonstrates seven common plot types using
**Matplotlib**. The goal is to visualize data and choose an appropriate
chart for each scenario.

## Objectives

-   Create line and scatter plots.
-   Create vertical and horizontal bar charts.
-   Compare multiple series with a multiple bar chart.
-   Display categories with a stacked bar chart.
-   Show numeric distributions with a histogram.
-   Represent category shares with a pie chart.

## Tools and Libraries

-   Python
-   Matplotlib (`matplotlib.pyplot`)
-   NumPy (for numeric positions and bin ranges, where needed)
-   Pandas (for loading and grouping the datasets)

Assignment restriction:Plotting is done directly with Matplotlib.
Seaborn and Pandas plotting shortcuts are not used.

## Tasks Completed

### Task 1: Line Plot --- Sales Trend

   Grouped sales by month and calculated total sales.
   Arranged months in calendar order.
   Plotted the monthly sales trend.
   Added a title, x-axis label, y-axis label, grid, and markers.

### Task 2: Scatter Plot --- Amount vs. Boxes Shipped

Grouped the data by Boxes Shipped and calculated the total
Amount.
Used a scatter plot to explore the relationship between the two
numerical columns.
Added a title and axis labels.

### Task 3: Bar Plot --- Boxes Shipped by Country

Aggregated the number of boxes shipped for each country.
Created both vertical and horizontal bar charts.
Added titles and axis labels to both charts.

### Task 4: Multiple Bar Plot --- Product Sales

Compared sales for three products across the months.
Used separate horizontal offsets and bar widths to align the bars
side by side.
Added a legend, title, and axis labels.

### Task 5: Stacked Bar Chart --- Product Sales

Displayed the sales of three products in stacked bars for each
month.
Used the bottom parameter to stack each series on top of the
previous series.
Added a legend, title, and axis labels.

### Task 6: Histogram --- Age Distribution

Created a histogram using the numeric `Age` column from the student
dataset.
Specified bins to group ages into intervals.
Added a title and axis labels.

### Task 7: Pie Chart --- Country Share

Counted the records for each country.
Created a pie chart with category labels and percentage values.
Added a title and legend.

## Example Folder Structure
GenAI-Assignment11
   |-Assignment_11_All_Tasks.ipynb
   |-Readme.md

## How to Run

1.Install Python if it is not already installed and also jupeter notbook
2.Install the required libraries:
pip install matplotlib numpy pandas
open and run all cells in your Jupyter notebook.

## Key Learning Outcomes

1.Selecting a suitable chart for a particular data-visualization task.
2.Grouping and summarizing data before plotting.
3.Customizing chart titles, axis labels, legends, bar widths, and alignment.
4.Understanding bins in a histogram and percentages in a pie chart.
5.Creating plots directly with Matplotlib.

