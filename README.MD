# Cancer Survivorship and Cervical Cancer Screening Analysis

## Project Description

This repository contains the R code and documentation for my ADA (Advanced Data Analytics) final project analyzing the association between cancer survivorship and cervical cancer screening adherence. The analysis uses 2024 Behavioral Risk Factor Surveillance System (BRFSS) data and applies survey-weighted Poisson regression methods.

**Research Question:** Do women aged 21-65 with a history of non-skin cancer differ in their prevalence of being up to date on cervical cancer screening compared with women without a cancer history?

## Files Included

- `ADA_Final_Project_Analysis.Rmd`: Complete R Markdown file containing all data management, analysis, and visualization code
- `README.md`: This file

**Note:** The BRFSS 2024 dataset is publicly available from the CDC and is not included in this repository due to file size. See instructions below for obtaining the data.

## Data Source

The analysis uses the 2024 Behavioral Risk Factor Surveillance System (BRFSS) dataset from the CDC.

- **Source:** [CDC BRFSS Annual Survey Data](https://www.cdc.gov/brfss/annual_data/annual_data.htm)
- **Year:** 2024
- **File needed:** LLCP2024.csv (or .XPT format)

## What the Code Does

The R Markdown file performs the following analyses:

1. **Data Extraction:** Selects required variables from BRFSS dataset
2. **Data Management:** 
   - Recodes all variables (outcome, exposure, covariates)
   - Creates analytic sample with inclusion/exclusion criteria
   - Sets appropriate reference levels for regression
3. **Descriptive Statistics:**
   - Table 1: Baseline characteristics stratified by survivorship status
   - Weighted prevalence estimates by group
4. **Regression Analysis:**
   - Four progressive Poisson regression models (survey-weighted)
   - Model 1: Unadjusted
   - Model 2: + Demographics (age, race/ethnicity)
   - Model 3: + Socioeconomic factors (education)
   - Model 4: + Healthcare access (checkup, personal doctor)
5. **Effect Modification:** Tests survivor × age interaction
6. **Model Diagnostics:** VIF for multicollinearity, overall model fit
7. **Visualization:** Bar chart of prevalence, forest plot of adjusted PRs

## Key Variables

| Variable | Description | Coding |
|----------|-------------|--------|
| Outcome | Cervical screening status | Up to date vs Not up to date |
| Exposure | Cancer survivorship | Cancer survivor vs No cancer history |
| Age | Age band | 21-39 vs 40-65 |
| Race/Ethnicity | 4 categories | White, Black, Hispanic, Other |
| Education | 3 categories | ≤HS, Some college, College+ |
| Checkup | Recent checkup | ≤1 year vs >1 year |
| Personal Doctor | Has personal doctor | None, One, >1 |

## How to Run the Code

1. Download or clone this repository to your computer
2. Download the BRFSS 2024 dataset from the CDC website
3. Open `ADA_Final_Project_Analysis.Rmd` in RStudio
4. Update the file path in Section 2 (Data Extraction) to point to your BRFSS data location
5. Install required packages (code uses `pacman::p_load()` for automatic installation)
6. Run the script or knit to HTML

## Required R Packages

- tidyverse
- haven
- survey
- sandwich
- lmtest
- tableone
- gtsummary
- broom
- car
- naniar
- data.table

## Statistical Methods

- **Survey weights:** All analyses account for BRFSS complex survey design (weights, strata, PSUs)
- **Regression:** Quasipoisson regression with log link for prevalence ratios
- **Effect modification:** Wald test for interaction terms
- **Multicollinearity:** Variance Inflation Factors (VIF)

## Key Findings

- Final analytic sample: N = 88,157 women
- Cancer survivors (5.3%) had slightly higher screening prevalence (80.9%) compared to non-survivors (78.4%)
- Adjusted PR = 1.03 (95% CI: 1.00-1.05, p<0.05)
- No significant effect modification by age (interaction p = 0.73)
- Healthcare access variables were the strongest predictors of screening

## Software

- R version 4.5.1
- RStudio
- Analysis conducted: December 2024

## Author

- **Name:** Sridharan Gopalsamy Ramaswamy
- **Course:** ADA (Advanced Data Analytics)
- **Date:** December 2024
