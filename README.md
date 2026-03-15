Assignment Summary — Ikhazobor Michael Topic: Housing Price Prediction using Machine Learning
Dataset The assignment used the California Housing dataset (Housing Pinky.csv) with 20,640 records and 10 columns covering longitude, latitude, housing median age, total rooms, total bedrooms, population, households, median income, median house value, and ocean proximity.
Steps Carried Out
1. Data Exploration
•	Loaded and previewed the dataset using df.head() and df.info()
•	Identified 9 numeric columns and 1 categorical column (ocean proximity)
•	Checked descriptive statistics for median income and median house value
2. Data Visualization
•	Plotted histograms for median income and median house value
•	Filtered out capped 500,000 house values for a cleaner distribution
•	Created a scatter plot confirming a positive correlation between median income and house value
•	Plotted the distribution of ocean proximity categories
3. Data Cleaning
•	Found 207 missing values in total bedrooms
•	Fixed using median imputation: fillna(median)
•	Confirmed all missing values resolved
•	Handled categorical column using one-hot encoding (get dummies)
4. Model Training
Model	R² Score	RMSE
Linear Regression	0.65 (train) / 0.62 (test)	70,061
Random Forest	0.82 (test)	48,969
5. Model Evaluation
•	Mean Absolute Error (MAE): 31,633.99
•	MAE as % of average house price: 15.29% — meaning predictions were off by about 15% on average
•	Plotted Actual vs Predicted house values showing Random Forest closely tracking real values
Key Finding Random Forest significantly outperformed Linear Regression, explaining 82% of the variation in house prices with an average prediction error of about 32 on a mean house value of 207.
