# Water pH Prediction Using Machine Learning

Applied Machine Learning Capstone Project (Regression).

## Project Overview

This project predicts the median pH of river water from water-quality measurements using machine learning regression models. It uses the **Water Quality Prediction** dataset from the UCI Machine Learning Repository (Dataset 733).

The project covers the complete machine learning workflow, from data exploration and preprocessing to model training, evaluation and prediction.

### Key Features

- Dataset loading and exploratory data analysis (EDA)
- Data cleaning and duplicate handling
- Missing value analysis
- IQR-based outlier detection and capping
- Training and comparison of multiple regression models
- Model evaluation using MAE, MSE, RMSE and R²
- Hyperparameter tuning and cross-validation
- Residual analysis and feature importance
- Sample pH prediction

## Technologies Used

- Python
- Google Colab
- Pandas and NumPy
- SciPy
- Matplotlib and Seaborn
- Scikit-learn

## Machine Learning Models

The following regression models were implemented and compared:

1. Linear Regression
2. Decision Tree Regressor
3. Random Forest Regressor
4. Gradient Boosting Regressor

**Best Performing Model:** Gradient Boosting

- Test R² Score: 0.8568
- RMSE: 0.0111
- MAE: 0.0064

*Note: The target values are scaled between 0 and 1, so the reported error metrics are in scaled units.*

## Project Files

| File | Description |
|---|---|
| `water-ph-prediction.ipynb` | Jupyter Notebook containing the complete Python implementation, saved outputs and visualisations |
| `water-ph-prediction-project-report.pdf` | Detailed project report with methodology, analysis, results and notebook appendix |

## Run the Project in Google Colab

You can open and execute the notebook directly in Google Colab without installing Python or configuring VS Code.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/veerja/water-ph-prediction-ml/blob/main/water-ph-prediction.ipynb)

1. Click the **Open in Colab** button above.
2. Wait for the notebook to load.
3. Select Runtime → Run all.
4. Allow the notebook to download the dataset from the UCI repository.
5. Execute the cells to explore the analysis and model results.

## Dataset Source

Zhao, L. (2019). *Water Quality Prediction*. UCI Machine Learning Repository, Dataset 733.

https://archive.ics.uci.edu/dataset/733/water%2Bquality%2Bprediction-1

## Results and Observations

Gradient Boosting achieved the best overall performance among the four regression models, with a test R² score of 0.8568.

The project demonstrates how machine learning regression techniques can be applied to water-quality measurements for pH estimation.

## Limitations

- The dataset covers monitoring locations in Georgia, USA.
- The dataset values are scaled between 0 and 1.
- Time and location were not directly used as model features.
- Model performance may vary with different datasets and environmental conditions.

## Future Scope

- Incorporating additional water-quality parameters.
- Exploring time-series and spatial prediction techniques.
- Further hyperparameter optimisation.
- Developing a web application for real-time pH prediction.

---

**Project Domain:** Applied Machine Learning | Regression

**Developed using:** Python and Google Colab
