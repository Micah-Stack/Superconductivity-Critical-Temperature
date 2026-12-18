# Predicting Superconducting Critical Temperatures

## Project Overview

This project investigates the application of machine learning to predict the critical temperatures of superconducting materials based on their material properties.

Using regression techniques, the objective was to evaluate how effectively different machine learning models could capture relationships between material characteristics and superconducting critical temperatures.

## Dataset

The project uses the [Superconductivity Data Set](https://doi.org/10.24432/C53P47) from the UCI Machine Learning Repository, containing 21,263 observations and 81 predictor variables.

The target variable, `critical_temp`, represents the critical temperature at which a material transitions into a superconducting state.

## Technical Skills

- **Programming:** Python
- **Data Analysis:** Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn
- **Methods:** Exploratory data analysis, feature analysis, data preprocessing, regression, cross-validation, hyperparameter tuning, and permutation importance.

## Methodology

### 1. Data Exploration and Preparation

- Inspected the dataset and examined relationships between predictor variables and critical temperature.
- Investigated the distribution of critical temperatures and relationships with individual material properties.
- Split the data into training (80%) and testing (20%) sets.

### 2. Preprocessing

- Applied standard scaling to numerical predictor variables.
- Incorporated preprocessing into Scikit-learn pipelines for model evaluation.

### 3. Model Development

Developed and compared four regression approaches:

- Linear Regression
- Decision Tree Regression
  - Unpruned
  - Pruned using hyperparameter tuning
- Random Forest Regression
- Histogram-Based Gradient Boosting Regression

Used five-fold cross-validation and GridSearchCV to evaluate and tune model configurations.

### 4. Model Evaluation

Compared model performance using:

- Root Mean Squared Error (RMSE)
- Mean Absolute Error (MAE)
- Coefficient of Determination (R²)
- Training RMSE and model fitting time

Final model performance was also evaluated using a held-out test set.

## Results

Histogram-Based Gradient Boosting achieved the strongest overall predictive performance.

**Saved Cross-Validation Results for Histogram Based Gradient Boosting:**

| Metric | Result |
|---|---:|
| RMSE | 9.96 K |
| MAE | 5.96 K |
| R² | 0.92 |
| RMSE Standard Deviation | 0.49 |

**Held-Out Test Performance for Each Model:**

| Model | Test RMSE |
|---|---:|
| Linear Regression | 17.38 K |
| Decision Tree (pruned) | 11.30 K |
| Random Forest | 10.13 K |
| Histogram Gradient Boosting | 9.09 K |

**Note:**

Random State was not used in this analysis, which follows that the results may vary slightly from the notebook and the poster.

### Feature Importance

Permutation importance identified `range_ThermalConductivity` as the most influential predictor in terms of its effect on test RMSE.

The analysis also identified other thermal conductivity measurements among the most influential features, suggesting that thermal conductivity-related properties were particularly informative for predicting critical temperature.

## Conclusion

Histogram-Based Gradient Boosting outperformed the other evaluated regression models across the primary prediction error metrics.

The comparison also demonstrated the importance of controlling model complexity. The unpruned decision tree exhibited a substantial difference between training and cross-validation RMSE, indicating overfitting. Restricting tree depth and minimum leaf size improved its generalization performance.

One potential limitation identified during the analysis was the presence of highly related material-property variables. Further investigation into dimensionality reduction and feature selection could help determine whether model performance can be improved.

## Project Materials

- **[View Project Analysis](Superconductivity_Critical_Temperature_Analysis.ipynb)**
- **[View Project Poster (PDF)](images/YOUR_POSTER_FILENAME.pdf)**

## How to Run

1. Clone the repository.
2. Install the required Python packages.
3. Open the Jupyter notebook or import it into Google Colab.
4. Ensure the dataset is accessible at the location specified in the notebook.
5. Run the notebook cells sequentially.

## References

Hamidieh, K. (2018). A data-driven statistical model for predicting the critical temperature of a superconductor. *Computational Materials Science*.

Hamidieh, K. (2018). [Superconductivity Data Set](https://doi.org/10.24432/C53P47). UCI Machine Learning Repository.

## Author

Micah Stack | Baldwin Wallace University
