# Screen Time, Lifestyle and Sleep: A Regression Analysis

Which daily habits best predict how long people sleep? A multiple regression study in R on screen time, stress, exercise and sleep quality.

Graduate statistics coursework, University of Central Oklahoma (Fall 2025).

## Data
Survey of **400 adults** with variables on:
- **Sleep:** hours per night (response), sleep quality (1–4)
- **Digital use:** total, work and leisure screen time
- **Lifestyle:** stress (0–10), weekly exercise minutes, social hours, productivity score
- **Demographics:** age, gender, occupation, work mode

## Research questions
1. How does daily screen time relate to sleep duration?
2. Do stress, exercise and other lifestyle factors predict sleep hours?
3. Which variables together give the best prediction of sleep?
4. Does sleep quality change the relationship between screen time and sleep?

## Methods
- Summary statistics and scatterplots
- Simple linear regression (sleep ~ screen time)
- Correlation analysis and **Variance Inflation Factors (VIF)** to find and remove collinear predictors
- Multiple linear regression with a global F-test
- Residual diagnostics (residuals vs. fitted, residuals vs. leverage)
- **Stepwise selection by AIC** to find the most efficient model

## Results
- Screen time alone had a significant negative relationship with sleep and explained about **11%** of the variation.
- Screen time and stress were strongly correlated (r ≈ 0.70). A redundant wellness index was removed because of high VIF.
- The final stepwise model (screen time, stress, exercise, age and sleep quality) explained **43%** of the variation in sleep (adjusted R² = 0.43, F(7, 392) = 43.79, p < 0.001).
- **Sleep quality was the strongest predictor**: people with the best sleep quality slept about 1.75 hours longer than those with the lowest.
- More exercise was linked to more sleep, while more screen time and more stress were linked to less.

## Tools
R, `car`, R Markdown

## Files
- `Project_Report_Regression.Rmd`: code
- `Project_Report_Regression.html`: rendered report
