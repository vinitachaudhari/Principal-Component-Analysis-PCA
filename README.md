# Principal Component Analysis (PCA) – Dimensionality Reduction

## Project Overview
This project demonstrates **Principal Component Analysis (PCA)**, an unsupervised machine learning technique used for dimensionality reduction.

PCA transforms correlated features into a smaller set of uncorrelated variables called Principal Components while retaining important information from the original dataset.

## Problem Statement
Datasets may contain multiple highly correlated features and redundant information. This can increase computational complexity, slow down machine learning models, and make data visualization difficult.

The objective of this project is to apply PCA to reduce the number of features while preserving important information.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook / Google Colab

## Dataset
A synthetic dataset containing 300 samples is generated using Python.

The dataset includes the following features:
- Income
- Age
- Spending Score
- Purchase Frequency
- Website Time
- Discount
- Loyalty Score

The dataset is designed with correlated features to demonstrate dimensionality reduction.

## Project Workflow
1. Import the required Python libraries.
2. Generate a synthetic dataset.
3. Create a Pandas DataFrame.
4. Explore the dataset using `head()` and `info()`.
5. Perform correlation analysis using a heatmap.
6. Standardize the features using `StandardScaler`.
7. Apply PCA to the standardized dataset.
8. Calculate the Explained Variance Ratio.
9. Visualize explained variance using a Scree Plot.
10. Calculate cumulative explained variance.
11. Apply PCA with 5 principal components.
12. Convert the transformed data into a DataFrame.

## Algorithm Used

**Principal Component Analysis (PCA)**

PCA is a dimensionality reduction technique that:
- Converts correlated features into uncorrelated principal components.
- Reduces the number of features.
- Retains important information from the dataset.
- Helps simplify data analysis and visualization.

## Results
- Generated a synthetic dataset with 300 records and 7 features.
- Performed feature correlation analysis.
- Standardized all features before applying PCA.
- Calculated explained variance and cumulative variance.
- Selected 5 principal components based on the notebook's stated target of retaining approximately 98% variance.

## Conclusion
Principal Component Analysis was successfully applied to a synthetic dataset to demonstrate dimensionality reduction.

The original 7 features were transformed into 5 principal components based on the selected variance-retention target. This demonstrates how PCA can reduce dataset complexity while preserving important information.

