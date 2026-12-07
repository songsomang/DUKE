# BIOSTAT 721 – Final Project

## Confidence Interval Methods for Rare Disease Mortality

## Project Overview

This project evaluates three methods for constructing 95% confidence intervals for binomial mortality proportions: the asymptotic (Wald), Wilson, and exact (Clopper–Pearson) intervals.

The project consists of three parts:

- **Part 1 – Simulation Study:** Evaluates empirical coverage probability and average confidence interval width across eight simulation conditions, with 10,000 repetitions per condition.
- **Part 2 – Method Selection:** Selects an appropriate confidence interval method based on the simulation results.
- **Part 3 – Mortality Data Analysis:** Applies the selected Wilson interval to estimate overall and sex-specific mortality proportions.

## Dataset Description

The dataset, `mortality_data.csv`, was provided as part of the BIOSTAT 721 Final Project. It contains patient-level mortality information for 62 patients, with one record per patient and three variables.

### Data Dictionary

| Variable | Data Type | Description | Values |
|---|---|---|---|
| `id` | Integer | Unique patient identifier | Patient ID |
| `death` | Integer | Mortality status | 0 = Alive, 1 = Died |
| `sex` | Character | Patient sex | M = Male, F = Female |

Missing values are coded as `-999` in the original dataset.

### Data Quality and Missing Data Handling

The dataset was reviewed for missing values, duplicate patient IDs, and invalid values before analysis.

- Total patient records: 62
- Duplicate patient IDs: 0
- Missing patient IDs: 0
- Missing mortality status: 1
- Missing sex information: 2
- Invalid mortality or sex values: 0 after recoding missing values

Missing values were converted to `NA` during data import. Records were excluded only when a variable required for the corresponding estimate was missing.

### Analysis Population

| Analysis Group | Sample Size (N) | Deaths |
|---|---:|---:|
| Overall | 61 | 5 |
| Male | 34 | 1 |
| Female | 25 | 4 |

The overall analysis included patients with known mortality status, while sex-specific analyses required both known mortality status and sex. The original CSV file was preserved without modification.

## Simulation Design

| Parameter | Specification |
|---|---|
| Sample sizes | 10, 20, 40, 100 |
| True mortality proportions | 0.05, 0.15 |
| Simulation conditions | 8 |
| Repetitions per condition | 10,000 |
| Confidence level | 95% |
| Random seed | 721 |
| Confidence interval methods | Wald, Wilson, Exact |
| Performance measures | Empirical coverage probability and average CI width |

The same simulated binomial samples were used across all three confidence interval methods within each simulation condition to ensure a fair comparison.

## File Structure

| File | Description |
|---|---|
| `Song_Elena_FinalProject.Rmd` | R Markdown source file containing all analysis code and report content |
| `Song_Elena_FinalProject.docx` | Final knitted Word report |
| `mortality_data.csv` | Original mortality dataset |
| `README.md` | Project documentation and reproduction instructions |

## Software and Package Versions

**R version:** 4.5.2 (2025-10-31 ucrt)

- **Data manipulation and simulation:** tidyverse (2.0.0),
  dplyr (1.2.0), tidyr (1.3.2), purrr (1.2.1), readr (2.2.0)
- **Statistical analysis:** Hmisc (5.3.1)
- **Data visualization:** ggplot2 (4.0.2)
- **Table formatting:** gt (1.3.0)
- **Report generation:** knitr (1.51), rmarkdown (2.30)
- **Code quality assessment:** lintr (3.4.0)

## Reproduction Instructions

### 1. Download the project files

Download the files from this repository or extract the submitted ZIP file.

Ensure that `mortality_data.csv` and `Song_Elena_FinalProject.Rmd` are located in the same directory.

### 2. Install required packages

If the required packages are not already installed, run the following code in the R console:

```r
install.packages(
  c("tidyverse", "Hmisc", "gt", "knitr", "rmarkdown", "lintr")
)
```

The package versions listed above document the original analysis environment. Installing packages using this command may install newer versions.

### 3. Generate the report

1. Open `Song_Elena_FinalProject.Rmd` in RStudio.
2. Restart the R session to ensure a clean working environment.
3. Select **Knit to Word**.
4. The report will be generated as `Song_Elena_FinalProject.docx`.

No manual modification of the original dataset or file paths is required when the files are located in the same directory.

## Reproducibility and Code Quality

- Relative file paths are used throughout the project.
- A random seed of 721 is used for the simulation study.
- All analyses, tables, and figures are generated directly from the R Markdown file.
- Reusable functions and vectorized operations are used to minimize redundant code.
- Descriptive variable names and explanatory comments are included throughout the code.
- Missing data are handled according to the variables required for each mortality estimate.
- Code style was checked using the `lintr` package, with no lints found during the validation step.

## AI Disclosure

See the AI Disclosure section of the final report for details regarding the use of ChatGPT in this project.


## Author

Elena Somang Song  
December 9, 2026
