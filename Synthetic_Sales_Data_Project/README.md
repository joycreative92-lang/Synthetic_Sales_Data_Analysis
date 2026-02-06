# Synthetic Sales Data Analysis

## Overview

Most revenue values are clustered in the middle range, roughly between ₹4,000 and ₹13,000, which suggests fairly consistent monthly sales. A few months stand out with much higher revenue, which explains why the average revenue is slightly higher than the median. These higher values pull the distribution to the right rather than indicating steady growth every month.

## Approach

Generated synthetic data using NumPy and Pandas to simulate real-world sales patterns.Using Pandas and NumPy, a synthetic dataset representing 24 months was created, which covered regions (A, B, C), units sold, and calculated revenue. The data was explored further by computing descriptive statistics and employing visualizations such as a revenue histogram and a regional bar chart.

## Methodology

A synthetic dataset representing 24 months of retail sales was generated using NumPy and Pandas. Descriptive statistics were computed to understand central tendency and variability in units sold and revenue. Visual analysis using a histogram and a regional bar chart was performed to identify distribution patterns and regional performance differences. Numerical outputs from the analysis were used directly to support interpretations.

## Histogram Interpretation – Revenue Distribution (Deliverable

Most revenue values are clustered in the middle range, roughly between ₹4,000 and ₹13,000, which suggests fairly consistent monthly sales. A few months stand out with much higher revenue, which explains why the average revenue is slightly higher than the median. These higher values pull the distribution to the right rather than indicating steady growth every month.

## Regional Bar Chart Interpretation – Units Sold (Deliverable 4)

Region B clearly sells more units on average than the other two regions, with about 330 units per month, compared to Region C at around 300 units and Region A closer to 250 units. This gap suggests Region B performs better consistently rather than due to a single high month. Region A appears to lag behind and could benefit from closer investigation.

## Findings

- Average monthly units sold across all regions is approximately 299 units, with noticeable variation (standard deviation ≈111).
- Revenue variability is relatively high (standard deviation ≈5,683), showing that pricing combined with unit sales significantly impacts monthly revenue.
- The higher mean than median revenue confirms positive skewness, driven by a small number of high-performing months.

## Recommendations

- Strengthen strategies in high-performing regions
- Improve sales initiatives in lower-performing regions

## Tools & Libraries

Python, Pandas, NumPy, Matplotlib

## Conclusion

The analysis demonstrates core data analysis skills, including data generation, exploratory analysis, visualization, and interpretation, which are essential for Data Analyst and AI/Data Science roles.
