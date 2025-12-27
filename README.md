# Campus Recruitment EDA + Placement Prediction

This project analyzes a campus recruitment dataset to understand what factors influence job placement and salary outcomes for placed candidates.  
It also trains a Logistic Regression model to predict the chance of getting placed.

## Objectives
- Identify factors influencing job placement
- Check whether academic percentages impact salary (placed students only)
- Explore how specializations (HSC/Degree/MBA) relate to placement outcomes
- Perform statistical tests (Chi-square, correlation, Mann–Whitney U)
- Train a Logistic Regression model for placement prediction

## Dataset
File used:
- `data/Placement_Data_Full_Class.csv`

Key columns:
- Academic performance: `ssc_p`, `hsc_p`, `degree_p`, `etest_p`, `mba_p`
- Categorical: `gender`, `hsc_s`, `degree_t`, `specialisation`, `workex`
- Target: `status` (Placed / Not Placed)
- Salary: `salary` (only available for placed candidates)

## Project Structure
