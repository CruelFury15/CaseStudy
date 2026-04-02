# Analysis Summary

## Quick Overview
This document provides a concise summary of the traffic crash and smartphone usage analysis.

## Executive Summary
- **Analysis Period**: 2006-2020 (15 years of data)
- **Key Finding**: Moderate positive correlation between smartphone usage and traffic crashes
- **Statistical Significance**: p < 0.05, indicating non-random relationship
- **Prediction Model**: Linear regression with R² value to be determined

## Key Results

### Correlation Analysis
- **Pearson's r**: > 0.5 (moderate positive correlation)
- **P-value**: < 0.05 (statistically significant)
- **Interpretation**: As smartphone usage increases, crash rates tend to increase

### Seasonal Patterns
- **Highest crash rates**: Winter and Fall months
- **Lowest crash rates**: Spring and Summer months
- **Possible factors**: Weather conditions, daylight hours, driving patterns

### Predictive Model
- **Equation**: Crashes_per_100k = 120.6637 + (0.6610 × Smartphone_usage)
- **2020 Prediction**: ~174 crashes per 100,000 people
- **Actual 2020**: ~158 crashes per 100,000 people
- **Model Accuracy**: Reasonable but with notable deviation

## Limitations
- **Correlation ≠ Causation**: Relationship doesn't prove smartphones cause crashes
- **Data Gaps**: Smartphone data only available 2011-2019
- **Confounding Variables**: Many factors affect crash rates (economy, road safety, etc.)

## Implications
- **Policy Making**: Requires additional research before policy changes
- **Further Study**: Investigate specific mechanisms behind correlation
- **Data Collection**: Need more comprehensive smartphone usage data

## Technical Details
- **Tools Used**: Python, Pandas, Scikit-learn, Matplotlib, Seaborn
- **Methods**: Time series analysis, correlation testing, linear regression
- **Validation**: Model tested against 2020 actual data
