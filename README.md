# 📊 Impact of Improved Sanitation on Under-5 Mortality

## 🔍 Overview

This project analyzes the relationship between sanitation access and under-5 mortality across countries.

Using cross-country panel data, the analysis evaluates whether improved sanitation is associated with lower child mortality, while controlling for economic development (GDP per capita).

Key Insight:
Countries with higher sanitation access consistently experience lower child mortality, even after accounting for income differences.

## 🎯 Objective
- Does improved sanitation reduce child mortality?
- Does this relationship remain after controlling for GDP?
- How consistent are results across different model specifications?

## 📁 Data
Sourced from Gapminder (2000–2022), including:

- Child mortality (deaths per 1,000 live births)
- Sanitation access (% of population)
- GDP per capita (income proxy)

The dataset contains ~2,800 country-year observations.

## ⚙️ Methodology

a) Data Preparation
- Reshaped datasets from wide → long format
- Merged datasets on country and year
- Removed missing and invalid values
- Applied log transformation to GDP
  
b) Analysis
- Exploratory data analysis (distributions, relationships)
- Correlation analysis
- Regression modelling: OLS regression, Log-linear model, Country fixed-effects model
  
## 📈 Key Findings
- Sanitation access is strongly negatively correlated with child mortality (r ≈ -0.68)
- Improved sanitation remains statistically significant across all models
- A 1% increase in sanitation access is associated with ~0.06 fewer deaths per 1,000 live births
- GDP per capita is also a strong predictor of mortality
- Fixed-effects results suggest sanitation improvements within countries have a stronger impact than cross-country differences
  
## 💡 Implications
- Investments in sanitation infrastructure can significantly improve public health outcomes
- Economic development and sanitation access work together in reducing child mortality
- Long-term infrastructure investments may provide more sustainable benefits than short-term healthcare interventions alone
  
## ⚠️ Limitations
- Excludes other factors (e.g. healthcare, education, nutrition)
- Limited data coverage before 2000
- Results show correlation, not causation
  
## 🛠️ Tools Used
- Python (pandas, numpy, statsmodels)
- Data visualization (matplotlib, seaborn)

This project was adapted from a university team assignment and rebuilt independently as a portfolio project. The GitHub version reflects a cleaned, individual presentation of the analysis.
