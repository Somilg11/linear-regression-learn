# Linear Regression for Car Price Prediction

This project demonstrates the application of linear regression to predict car prices using the Ford car price dataset. The workflow is implemented in the `linear-regression.ipynb` notebook.

## Key Steps and Learnings

### 1. Data Loading and Exploration
- The dataset is loaded using pandas.
- Initial exploration includes checking the shape, info, and summary statistics of the data.
- Visualizations (histograms, boxplots, heatmaps, scatterplots) are used to understand the distribution and relationships between features and the target variable (`price`).

### 2. Data Preprocessing
- Handling of categorical variables using one-hot encoding and label encoding.
- Standardization of numerical features using `StandardScaler` to improve model performance.
- Checking and handling missing values.

### 3. Model Building
- Splitting the data into training and testing sets.
- Training a linear regression model using scikit-learn's `LinearRegression`.
- Making predictions on the test set.

### 4. Model Evaluation
- Evaluation metrics include R² score and Adjusted R² score.
- The model's performance is assessed and compared using different encoding strategies.

## Libraries Used
- numpy
- pandas
- seaborn
- matplotlib
- scikit-learn

## Insights
- Feature encoding and scaling are crucial for linear regression performance.
- Visualizations help in understanding data patterns and potential outliers.
- Adjusted R² provides a better measure for model evaluation when multiple features are involved.

## How to Run
Open `linear-regression.ipynb` and run the cells sequentially. Make sure all required libraries are installed.

---

*This project is a practical example of applying linear regression to a real-world dataset, covering the full pipeline from data exploration to model evaluation.*
