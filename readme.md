# ADA Final Project: Loneliness, Social Support, and Cardiometabolic Risk
# A Population-Based Study Using the 2023 Behavioral Risk Factor Surveillance System."
----------------------------------------------------------------------------------------------------------------------------------------------
## Project Description
----------------------------------------------------------------------------------------------------------------------------------------------
This repository contains all code and accompanying materials for my Advanced Data Analysis (ADA) Final Project.
Using the 2023 Behavioral Risk Factor Surveillance System (BRFSS), this project investigates whether joint exposure to loneliness 
and low social support is associated with clustering of cardiometabolic risk factors among U.S. midlife adults (ages 45–64).

The analysis incorporates:
	•	Complex survey weighting
	•	Multiple imputation (m = 10)
	•	Construction of joint psychosocial exposure groups
	•	Survey-weighted logistic regression models
	•	Publication-quality tables and figures
----------------------------------------------------------------------------------------------------------------------------------------------
## Files Included
- ADA_PROJECT.Rmd:R Markdown Main analysis script (cleaning, MI, weighting, models, figures)
- README.md	Markdown	This file
----------------------------------------------------------------------------------------------------------------------------------------------
## Summary of What the Code Does
1. Package Loading
- Uses a comprehensive package suite including:
tidyverse, survey, mice, mitools, gtsummary, gt, ggplot2, DiagrammeR, rsvg, haven, etc.

2. Importing and Selecting BRFSS Variables
	•	Loads the 2023 BRFSS XPT file
	•	Selects variables for survey design, exposures, outcomes, and covariates
	•	Restricts to adults aged 45–64 years.
	
3. Variable Creation
Cardiometabolic Risk Factors (derived from AHA LE8 Criteria)
Binary indicators created for:
	•	Smoking
	•	Physical inactivity
	•	Obesity
	•	Hypertension
	•	High cholesterol
	•	Diabetes
- A risk index (poor_sum) and clustering indicator (clust3 = 1 if ≥3 risk factors) are computed.

Psychosocial Exposures
	•	Loneliness (lonely vs not lonely)
	•	Social support (low vs high)
	•	Joint exposure (exp4):
	•	Not lonely + High support (reference)
	•	Lonely + High support
	•	Not lonely + Low support
	•	Lonely + Low support

Covariates
Recoded:age group, sex, education, race/ethnicity, income, marital status, employment, insurance, and urbanicity.

4. Survey Design & Multiple Imputation
	•	mice used to impute missing exposures, outcomes, and covariates
	•	Imputed datasets wrapped into an imputationList
	•	Survey design (svydesign) recreated for each dataset
	•	All modeling conducted via pooled survey-weighted models

5. Descriptive Statistics & Figures

Table 1
Gtsummary weighted table of population characteristics.

Figure 1
Sample flowchart generated using DiagrammeR + rsvg.

Figure 2
Bar plot of pooled prevalence of clustering (≥3 risk factors) across the four exposure groups.

Figure 3
Forest plot of adjusted odds ratios via pooled logistic regression.

Figure 4
Heatmap of individual risk factor prevalence by exposure group.

6. Modeling

Two logistic regression models are fit using pooled MI + survey weighting:
	•	Unadjusted: clust3 ~ exp4
	•	Adjusted: clust3 ~ exp4 + age_group + sex + race + education

Results exported as a formatted Table 2 (PNG).
----------------------------------------------------------------------------------------------------------------------------------------------
## Key Outputs
	•	Table 1: Weighted characteristics by exposure group
	•	Table 2: Unadjusted & adjusted ORs for cardiometabolic clustering
	•	Figure 1: Population flowchart
	•	Figure 2: Clustering prevalence by exposure group
	•	Figure 3: Forest plot of adjusted ORs
	•	Figure 4: Heatmap of individual risk factors
----------------------------------------------------------------------------------------------------------------------------------------------
## How to Run the Analysis
	1.	Clone or download the repository
	2.	Open ADA_PROJECT.Rmd in RStudio
	3.	Ensure the working directory contains BRFSS data (LLCP2023.XPT)
	4.	Install missing packages as prompted
	5.	Knit the Rmd to HTML or run chunk-by-chunk
If the BRFSS dataset is not included, download it at:
https://www.cdc.gov/brfss/annual_data/2023/files/LLCP2023XPT.zip

----------------------------------------------------------------------------------------------------------------------------------------------
## Author
Dennis Dela Tsagli (d.d.tsagli@wustl.edu)
Advanced Data Analysis (ADA)
Washington University in St. Louis
December 2025
