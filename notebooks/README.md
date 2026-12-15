# Notebooks

This folder contains the Jupyter Notebooks used for the NutriCluster Analytics project. Both notebooks follow the same data analysis and machine learning workflow, with content presented in different languages.

## Available Notebooks

| Notebook | Language | Description |
|---|---|---|
| `NguyenThiKhanhDoan_Vietnamese.ipynb` | Vietnamese | The Vietnamese version, including data exploration, preprocessing, EDA, clustering, model evaluation, and interpretation. |
| `NguyenThiKhanhDoan_English.ipynb` | English | The English version of the analysis, prepared for international readers and portfolio presentation. |

## Notebook Contents

Both versions cover the following stages:

1. **Data Understanding** – Inspecting the dataset structure, variables, data types, and missing values.
2. **Data Cleaning** – Handling missing values, reviewing duplicates, checking invalid values, and refining food categories.
3. **Exploratory Data Analysis (EDA)** – Analyzing nutritional distributions, correlations, food categories, and nutritional patterns.
4. **Data Preprocessing** – Selecting eight nutritional features, applying log transformation, median imputation, and standardization.
5. **Clustering** – Applying K-Means and comparing its results with BIRCH.
6. **Model Evaluation** – Assessing clustering quality and robustness using appropriate evaluation metrics.
7. **PCA Visualization** – Projecting high-dimensional nutritional data into two dimensions for visual exploration.
8. **Cluster Interpretation** – Examining the nutritional profiles and food composition of the three identified clusters.

## How to Use

1. Choose the notebook based on your preferred language.
2. Download the original dataset from [Kaggle – Global Food and Nutrition Database 2026](https://www.kaggle.com/datasets/ahsanneural/global-food-and-nutrition-database-2026/).
3. Place the original `comprehensive_foods_usda.csv` file in the same working directory as the notebook.
4. Install the required Python libraries listed in the repository's `requirements.txt`.
5. Open the notebook using Jupyter Notebook, JupyterLab, or Google Colab.
6. Run the cells sequentially from top to bottom.

**Note:** Both notebooks are language versions of the same project, not separate analyses. Their results should be consistent when executed with the same dataset, preprocessing procedures, and model configuration.

---

For the interactive visualization and CSV-based cluster prediction, visit the [NutriCluster Analytics Dashboard](https://kd-1026.github.io/nutricluster-dashboard/).
