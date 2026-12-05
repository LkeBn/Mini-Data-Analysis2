# MiniDataAnalysis2

This repository contains my mini data analysis project using the Boulder Housing data set.
The primary goal is to investiage the relationship between the number of bedrooms in a home and the year it was built.
The secondary goal is to determine whether the number of bedrooms differs based on the location of the home. 

## Files

- 'mini-data-analysis-deliverable-2.qmd' - contains the research questions, data summaries, visualizations, linear regression model, and discussions.
- 'MiniDataAnalysis2.Rproj' - The RStudio project file
- 'boulder-2020-residential_sales.csv' - The housing dataset used in the analysis
- 'output/' - Contains the generated summary table and saved regression model
  - 'bedroom_summary.csv' - summar of the mean year built by number of bedrooms
  - 'bedroom_model.rds' - saved linear regression model
- 'README.md' - provides an overview of the project and instructions for reproducing the analysis


## Reproducing the Analysis

Open the RStudio project and ensure that tidyverse, moderndive, and here packages are installed.
Open the Quatro document and render it to reproduce the anayliss, tables, visualisation, and regression model.
The files in the output directory are automatically generated when the document is rendered.

## Generative AI Statement

Generative AI (through ChatGPT) was used to help me complete this assignment in the following ways.

1. When discussing the results of my scatterplot, I wanted to make sure the thought was explained clearly. I used ChatGPT to refine my discussion to clarify the difference between an observed relationship and statistical significance.

2. After accidentally deleting my original Quatro document, I used ChatGPT to reconstruct it from previously shared work, incuding code and written discussions. 