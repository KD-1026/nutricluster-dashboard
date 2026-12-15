# NutriCluster Analytics
### Global Food Nutrition Analysis & K-Means Clustering Dashboard

An end-to-end data analysis and unsupervised machine learning project that explores nutritional profiles across food products, compares food categories, and groups foods with similar nutritional characteristics. The project also includes an interactive web dashboard for exploring the analysis and testing CSV datasets.

**Live dashboard:** https://kd-1026.github.io/nutricluster-dashboard/

**Author:** Nguyễn Thị Khánh Đoan  
**University:** University of Finance – Marketing (UFM)  
**Project:** Data Analysis with Python

---

## 1. Project Overview

Food products contain different combinations of energy, protein, carbohydrates, fats, fiber, sugar, and sodium. Looking at only one nutritional value may not fully describe a food's overall nutritional profile.

This project analyzes a food-nutrition dataset and uses exploratory data analysis (EDA) and unsupervised clustering to identify groups of foods with similar nutritional characteristics. The results are presented through an interactive dashboard.

The clusters are intended as descriptive profiles that may support initial food exploration for weight-management purposes. They are not medical diagnoses or personalized dietary recommendations.

## 2. Objectives

The project addresses five questions:

1. What are the distributions of energy and nutritional indicators, and how are they related?
2. How do nutritional profiles differ across food categories?
3. Which food categories tend to contain multiple nutritional indicators that are relatively high at the same time?
4. How do K-Means and BIRCH group foods based on nutritional profiles?
5. What characterizes the resulting clusters, and how may these profiles inform initial food exploration for weight management?

## 3. Dataset

The project uses **Global Food and Nutrition Database 2026** by Muhammad Ahsan, downloaded from Kaggle.

- **Source:** https://www.kaggle.com/datasets/ahsanneural/global-food-and-nutrition-database-2026/
- **Original file:** `comprehensive_foods_usda.csv`
- **Original shape:** 40,000 rows × 24 columns
- **Cleaned dataset:** 40,000 rows × 12 columns
- **Model input:** 8 nutritional features

### Nutritional features used by the clustering models

| Feature | Description | Unit |
|---|---|---|
| `calories` | Energy | kcal |
| `protein_g` | Protein | g |
| `fat_g` | Total fat | g |
| `carbs_g` | Carbohydrates | g |
| `fiber_g` | Dietary fiber | g |
| `sugar_g` | Sugar | g |
| `saturated_fat_g` | Saturated fat | g |
| `sodium_mg` | Sodium | mg |

The cleaned dataset also retains descriptive fields such as `food_name`, `food_type`, `food_category`, and `Group_Energy`. These fields support EDA and cluster interpretation; they are not model input features.

> Nutritional values are recorded per 100 g or 100 ml where provided by the source. They should not be interpreted as serving-size values.

## 4. Workflow

The analysis follows these main stages:

1. **Data understanding:** inspect the original dataset, column types, ranges, missing values, and category structure.
2. **Data cleaning:** standardize data types, review duplicates and invalid values, inspect missingness and outliers, and refine selected food-category labels.
3. **Feature preparation:** retain eight nutritional indicators for model input and create log-transformed variables using `log1p`.
4. **Exploratory data analysis:** examine distributions, energy groups, Spearman correlations, food-category profiles, and combinations of relatively high nutritional indicators.
5. **Train/Test split:** split observations into 80% Train and 20% Test using `random_state=42`.
6. **Preprocessing:** fit median imputation and `StandardScaler` using Train data only; apply the learned transformations to Test data.
7. **Clustering:** evaluate K-Means for k = 2 to 8 and compare it with BIRCH.
8. **Evaluation and interpretation:** assess cluster quality, compare model assignments, perform a complete-feature robustness check, visualize with PCA, and interpret cluster profiles.

## 5. Key Data Preparation Results

- The original dataset contains 40,000 food records and 24 columns.
- The cleaned dataset retains 40,000 records and 12 columns.
- 8,527 food records were reassigned from the broad `Other` category using their category information.
- Ten negative values were found in `carbs_g` and converted to missing values during cleaning.
- Missing values were retained during the cleaning stage and handled in the model pipeline after the Train/Test split.
- 30,798 records (77.0%) have complete values for all eight model features.

## 6. Exploratory Data Analysis – Selected Findings

The EDA examines nutritional distributions and relationships, food-category composition, and the co-occurrence of relatively high nutritional indicators.

Selected findings reported in the analysis include:

- Fat and saturated fat have a strong positive Spearman correlation (ρ = 0.88).
- `Snacks & Sweets` is the largest food category in the dataset, with 7,526 records (18.8%).
- `Snacks & Sweets` has a median energy value of 436 kcal per 100 g and a median sugar value of 21.9 g per 100 g.
- `Grains` has relatively high median carbohydrate and fiber values.
- The combination of sugar and saturated fat is particularly noticeable in `Snacks & Sweets`.

These are descriptive findings within the selected dataset and category-mapping rules.

## 7. Clustering Methods and Evaluation

### K-Means

K-Means was evaluated for k values from 2 to 8. The project selected **k = 3**, primarily because it produced the highest Silhouette score among the tested values.

### BIRCH

BIRCH was evaluated using several threshold values. A threshold of **2.75** produced three clusters and results close to K-Means on the training data.

### Preprocessing pipeline

The model uses the following eight features:

`calories`, `protein_g`, `fat_g`, `carbs_g`, `fiber_g`, `sugar_g`, `saturated_fat_g`, `sodium_mg`

The pipeline applies:

- 80/20 Train/Test split (`random_state=42`)
- Median imputation, fitted on Train
- `log1p` transformation
- `StandardScaler`, fitted on Train
- K-Means with `n_clusters=3`, `n_init=10`, `random_state=42`

BIRCH is used as a comparison model with `threshold=2.75` and `n_clusters=3`.

### Model evaluation

| Metric | K-Means – Train | K-Means – Test |
|---|---:|---:|
| Silhouette Score | 0.264 | 0.263 (approx.) |
| Davies–Bouldin Index | 1.364 | 1.379 (approx.) |

A higher Silhouette score and a lower Davies–Bouldin index are generally preferred. The Silhouette score around 0.26 indicates that the clusters have limited separation and may overlap. Therefore, the clusters should be interpreted as broad nutritional-profile regions rather than completely distinct groups.

The notebook also compares K-Means and BIRCH assignments using ARI and NMI, and checks the stability of the K-Means solution using records with complete nutritional data. Refer to the notebook outputs for the detailed comparison.

## 8. Cluster Profiles

The three K-Means clusters are interpreted using their nutritional profiles:

| Cluster | Descriptive name | Records | Share |
|---|---|---:|---:|
| 0 | Low-energy profile | 14,501 | 36.3% |
| 1 | High-protein profile | 10,190 | 25.5% |
| 2 | High-energy and carbohydrate profile | 15,309 | 38.3% |

### Cluster 0 – Low Energy

This cluster has the lowest median energy value among the three clusters. Fruits are a notable food group in this cluster. The interpretation of fiber and saturated fat requires caution because observed data availability for these features is lower in this cluster.

### Cluster 1 – High Protein

This cluster has the highest median protein value. Seafood and meat-related products are among the food groups represented. Individual foods should still be checked for energy, fat, saturated fat, and sodium.

### Cluster 2 – High Energy and Carbohydrates

This cluster has the highest median energy and carbohydrate values. Snacks and sweets are common in this cluster, while grains also contribute to its composition. Portion size and the full nutritional profile remain important.

Cluster names describe relative patterns in this dataset. They do not label foods as universally good or bad.

## 9. Interactive Dashboard

The project includes a web dashboard with the following sections:

- Project overview and dataset information
- Exploratory data analysis
- Clustering model comparison and PCA visualization
- Cluster profiles and food examples
- CSV upload and cluster exploration/prediction interface

**Open the dashboard:** https://kd-1026.github.io/nutricluster-dashboard/

## 10. Repository Structure

```text
NutriCluster/
├── README.md
├── index.html
├── notebooks/
│   ├── README.md
│   ├── NguyenThiKhanhDoan_VN.ipynb
│   └── NguyenThiKhanhDoan_EN.ipynb
├── requirements.txt
├── .gitignore
├── data/
│   ├── README.md
│   ├── comprehensive_foods_usda.csv
│   └── comprehensive_foods_usda_cleaned.csv
└── docs/
    ├── methodology.md
    ├── NguyenThiKhanhDoan_Report_VN.docx
    ├── NguyenThiKhanhDoan_Report_EN.docx
```

## 11. How to Run the Notebook

1. Clone or download this repository.
2. Download the original `comprehensive_foods_usda.csv` file from the Kaggle dataset page.
3. Place the original CSV in the **same folder as the notebook**. The notebook searches its working directory for a CSV file and prioritizes a filename containing `comprehensive_foods`.
4. Install the required Python libraries:

```bash
pip install -r requirements.txt
```

5. Open `NguyenThiKhanhDoan_Vietnamese.ipynb` or `NguyenThiKhanhDoan_English.ipynb` in Jupyter Notebook or JupyterLab.
6. Run the notebook cells from top to bottom.

The cleaned CSV included in `data/` is an output/reference dataset. It is not a replacement for the original raw CSV expected at the beginning of the notebook.

## 12. Limitations

- Some nutritional indicators contain missing values, and median imputation may reduce differences between food records.
- Some extreme values remain and require further verification against the original source.
- Food-category results depend partly on the category-mapping rules used in the project.
- The Silhouette score indicates limited cluster separation; cluster boundaries overlap.
- Nutritional values per 100 g or 100 ml do not represent actual portions.
- The dataset does not include individual health status, eating habits, activity levels, or weight-change outcomes.

Therefore, this project provides descriptive and exploratory analysis only. It does not provide medical advice, diagnose health conditions, or prove that a food causes weight loss.

## 13. Future Improvements

- Verify unusual nutritional values and units against original food records.
- Compare alternative missing-value strategies and clustering algorithms.
- Evaluate stability across multiple Train/Test splits.
- Explore additional reliable nutritional features.
- Incorporate serving-size information for more practical comparisons.
- Improve the dashboard's data validation and prediction workflow.

## 14. Author

**Nguyễn Thị Khánh Đoan**  
University of Finance – Marketing (UFM)

This project was completed as part of the Data Analysis with Python coursework.
