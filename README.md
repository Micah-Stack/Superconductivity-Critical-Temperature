# Predicting Superconducting Critical Temperatures

## Project Overview

This project investigates the use of machine learning to predict the critical temperature of superconducting materials based on their material properties.

The objective is to develop and evaluate regression models capable of estimating superconducting critical temperatures and identifying how effectively machine learning can capture relationships between material characteristics and superconductivity.

## Technical Skills

- **Programming:** Python
- **Data Analysis:** Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn
- **Methods:** Data preprocessing, exploratory data analysis, regression, cross-validation, and model evaluation

## Methodology

1. Inspected and prepared the dataset.
2. Conducted exploratory data analysis to investigate feature distributions and relationships.
3. Prepared predictor variables and the target variable.
4. Developed and evaluated regression models.
5. Compared model performance using RMSE, MAE, and R².

## Model Performance

The HistGradientBoosting regression model achieved the following cross-validation results:

| Metric | Result |
|---|---:|
| RMSE | 9.91 K |
| MAE | 5.89 K |
| R² | 0.92 |

These results indicate that the model demonstrated strong predictive performance on the evaluated data.

## Repository Structure

```text
superconductivity-critical-temperature/
├── data/
├── images/
├── notebooks/
│   └── superconductivity_analysis.ipynb
├── README.md
└── requirements.txt
```

## How to Run

1. Clone this repository.
2. Install the required packages:

   `pip install -r requirements.txt`

3. Open the notebook:

   `jupyter notebook`

4. Run the notebook cells sequentially.

## Limitations and Future Improvements

Potential future improvements include additional hyperparameter tuning, feature importance analysis, and evaluation on an independent dataset to further assess model generalization.

## Author

Micah Stack at Baldwin Wallace University.

## Citation

Hamidieh, Kam. “A data-driven statistical model for predicting the critical temperature of a superconductor.” Computational Materials Science (2018): n. pag.
Hamidieh, K. (2018). Superconductivty Data [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C53P47
<img width="2690" height="159" alt="image" src="https://github.com/user-attachments/assets/24089bf2-bce3-4f6b-adf4-4c5ac41cf477" />
