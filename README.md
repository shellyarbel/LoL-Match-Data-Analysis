# League of Legends Match Data Analysis 🎮📊

## Overview
This project focuses on Exploratory Data Analysis (EDA) of a dataset containing statistics from approximately 10,000 League of Legends games at the Diamond rank. The goal is to clean, visualize, and extract meaningful insights from the first 10 minutes of gameplay, which can later serve as the foundation for training a Win/Loss prediction Machine Learning model.

## Technologies Used
* **Python**
* **Pandas** (Data cleaning, manipulation, and feature selection)
* **Matplotlib & Seaborn** (Advanced data visualization)

## Key Insights & Visualizations
1. **Gold Distribution:** The data follows a Normal Distribution (Bell Curve), indicating a balanced dataset with minimal outliers.
2. **Kills vs. Gold Correlation:** Identified a strong positive linear correlation between the number of kills and total gold. Scatter plots clearly demonstrate a dense cluster of "Wins" in the high-gold/high-kills region.

## Data Preprocessing
* Removed irrelevant identifying columns (e.g., `gameId`).
* Handled missing values and normalized numerical features for accurate statistical plotting.
