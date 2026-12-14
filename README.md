# Before Treatment Becomes the Story

This project analyzes cervical cancer data from Peru across three parts of the healthcare pathway: **screening, diagnosis, and treatment**.

The goal is to explore which patterns appear in screening data, which patient and clinical characteristics are associated with cancer stage, and which factors are most related to treatment pathways.

## Data

The project uses three datasets:

- **Lima screening dataset:** 17,479 cervical-screening records.
- **Main INEN dataset:** 791 diagnosed cervical cancer patients.
- **Detailed INEN subset:** 167 patients with more detailed tumor and treatment information.

The screening and INEN datasets contain different patients and are not linked longitudinally.

## Methods

The analysis was completed in R and included:

- Data cleaning and preprocessing
- Exploratory data analysis
- Logistic regression
- Chi-square testing
- One-way ANOVA and Tukey tests
- Random Forest models
- Weighted Random Forest models for imbalanced outcomes
- Data visualization with `ggplot2`

## Main Findings

- Women ages 20–29 were the most represented group in the screening data, but age did not significantly predict a positive screening result.
- Positive screening-result proportions differed across Lima districts.
- Stage I patients tended to be younger than Stage II and III patients.
- Basic characteristics such as age, residence, tumor type, and diagnosis year were weak predictors of advanced-stage disease.
- Tumor size differed strongly by stage, especially between Stage I and later stages.
- Lymph-node involvement showed a strong association with advanced-stage disease.
- In the treatment model, **cancer stage was the most informative variable**, followed by tumor size.
- Stage I patients were treated mainly with surgery, while Stage II and III patients were most commonly treated with chemoradiation plus brachytherapy.

## Limitations

- The datasets represent different patient populations.
- Missing values reduced the sample size for some analyses.
- Stage and treatment groups were uneven.
- Stage IV was represented by very few patients.
- The INEN datasets should not be considered representative of all women in Peru.

## Repository Contents

This repository contains the code used for:

- data ingestion
- data cleaning
- exploratory analysis
- statistical modeling
- machine-learning models
- visualizations

## Data Privacy

Some INEN clinical data were provided privately for academic analysis. Sensitive patient identifiers were not used in the analysis, and private clinical data should not be publicly shared without permission.

DTA 205 – Data Science Capstone
