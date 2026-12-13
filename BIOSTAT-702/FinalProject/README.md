# Gender Differences in Comfort with Artificial Intelligence in Healthcare: The Role of Educational Attainment

**Author:** Elena Song  
**Course:** BIOSTAT 702 — Duke University  
**Semester:** Fall 2026

## Project Overview

This project examines gender differences in comfort with artificial intelligence (AI) in healthcare and investigates whether educational attainment influences this association.

## Data Source

- Pew Research Center, American Trends Panel (ATP), Wave 119
- Survey period: December 12–18, 2022
- Analytic sample: 10,796 U.S. adults
- [Dataset and documentation](https://www.pewresearch.org/dataset/american-trends-panel-wave-119/)

## Statistical Methods

- Descriptive statistics and visualization
- Pearson's chi-square test
- Odds ratios with 95% confidence intervals
- Cochran–Mantel–Haenszel test
- Breslow–Day test
- Stratified analysis by educational attainment

## Repository Structure

- `BIOSTAT 702 Final Project.Rmd` — R Markdown analysis code
- `BIOSTAT-702-Final-Project.html` — Analysis code, results, and visualizations
- `Elena Song_ Final Project_Report.docx` — Final analytic report
- `README.md` — Project documentation
- `.gitignore` — Excludes local data and reference materials

## Reproduction Instructions

1. Download the ATP Wave 119 dataset from the Pew Research Center website.
2. Create a `data/` directory within the project folder.
3. Save the dataset as `data/ATP W119.sav`.
4. Install the required R packages.
5. Open and knit `BIOSTAT 702 Final Project.Rmd` in RStudio.

Raw data and reference documents are not distributed through this repository.

## Software and Package Versions

**R version:** 4.5.2

- tidyverse (2.0.0)
- haven (2.5.5)
- knitr (1.51)
- scales (1.4.0)
- DescTools (0.99.60)
- rmarkdown (2.30)

## Future Directions

Planned extensions during Winter Break 2026–2027 include:

- Evaluating the gender-by-education interaction using logistic regression.
- Incorporating survey weights and comparing weighted and unweighted estimates.
- Extending the analysis to account for additional demographic and socioeconomic characteristics.

These extensions aim to improve the methodological rigor and population-level interpretability of the current analysis.