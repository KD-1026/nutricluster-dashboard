# Methodology

## 1. Research design

The project uses exploratory data analysis and unsupervised machine learning to study nutritional profiles in the Global Food and Nutrition Database 2026. The analysis is organized around five questions:

1. Distribution and relationships among energy and nutritional indicators.
2. Differences in nutritional profiles across food categories.
3. Co-occurrence of relatively high nutritional indicators.
4. Food grouping using K-Means and BIRCH.
5. Interpretation of the resulting clusters for initial food exploration related to weight management.

## 2. Data source and scope

The source file is `comprehensive_foods_usda.csv` from the Kaggle dataset by Muhammad Ahsan:

https://www.kaggle.com/datasets/ahsanneural/global-food-and-nutrition-database-2026/

The original data contains 40,000 records and 24 columns. The cleaned dataset retains 40,000 records and 12 columns.

The model uses eight nutritional features:

- `calories`
- `protein_g`
- `fat_g`
- `carbs_g`
- `fiber_g`
- `sugar_g`
- `saturated_fat_g`
- `sodium_mg`

Descriptive fields such as `food_name`, `food_type`, `food_category`, and `Group_Energy` are used for EDA and interpretation, not as model inputs.

## 3. Data cleaning and preparation

The notebook performs the following tasks:

- Reads and inspects the raw CSV structure and data types.
- Standardizes data types for numerical and categorical fields.
- Refines selected `food_type` labels using `food_category`; 8,527 records are reassigned from `Other`.
- Checks duplicate records and duplicate `fdc_id` values; no duplicates were identified.
- Converts 10 negative `carbs_g` values into missing values.
- Inspects missing values and outliers.
- Applies `log1p(x) = ln(1 + x)` to reduce right-skewness in nutritional indicators.
- Creates four energy groups (`N1`–`N4`) for descriptive EDA.
- Retains 40,000 records and 12 columns in the cleaned dataset.

The IQR method is used to identify and inspect outliers. The project does not treat every statistical outlier as an invalid observation or automatically remove all outliers.

## 4. Exploratory data analysis

EDA includes:

- Distribution of energy and nutritional indicators.
- Nutritional composition across energy quartile groups (`N1`–`N4`).
- Spearman correlation analysis.
- Food-category counts and composition.
- Median nutritional profiles by food category.
- Comparison of energy, protein, and fiber across categories.
- Analysis of foods with multiple indicators above the 75th percentile (P75).

Selected findings include a strong positive Spearman correlation between total fat and saturated fat (ρ = 0.88), and relatively high median energy and sugar in `Snacks & Sweets`.

## 5. Train/Test split and preprocessing

The clustering input consists of the eight nutritional features.

- Train/Test split: 80% / 20%.
- Random state: 42.
- Train records: 32,000.
- Test records: 8,000.

To avoid information leakage:

1. The median imputer is fitted using the original Train features only.
2. `log1p`-transformed features are used.
3. Missing values in the log-transformed Train and Test data are filled using medians learned from Train (converted to the log scale).
4. `StandardScaler` is fitted on Train and then applied to Test.

There are 30,798 records (77.0%) with complete values across all eight model features.

## 6. K-Means model

K-Means is evaluated for k values from 2 to 8 using Inertia, Silhouette, and Davies–Bouldin. The selected value is `k = 3`.

Final K-Means configuration:

- `n_clusters=3`
- `n_init=10`
- `random_state=42`

The Train Silhouette score is approximately 0.264. This indicates limited cluster separation, so the resulting groups are interpreted as broad nutritional-profile regions.

## 7. BIRCH comparison

BIRCH is evaluated using multiple threshold values with three final clusters. The selected comparison threshold is `2.75`.

At this threshold, BIRCH produces three clusters and a Train Silhouette score of approximately 0.260. Its performance is close to K-Means, but the Train Silhouette score is lower by approximately 0.004. Under the model-selection rule in the notebook, K-Means is retained for cluster interpretation.

BIRCH serves as an independent comparison rather than the primary model.

## 8. Evaluation and robustness

The notebook evaluates clustering with:

- Silhouette Score (higher is generally better).
- Davies–Bouldin Index (lower is generally better).
- Calinski–Harabasz Index (higher is generally better, but affected by sample size).
- Adjusted Rand Index (ARI) and Normalized Mutual Information (NMI) for comparing assignments.
- A complete-feature robustness check.

The complete-feature Train subset contains 24,601 records (76.9% of Train). K-Means retains three clusters in this check and has ARI of approximately 0.884 against the original assignments. BIRCH produces two clusters in the same check, with ARI approximately 0.436.

The detailed ARI and NMI comparison is available in the notebook outputs. These metrics measure agreement between model assignments; they do not establish that either model's clusters are objectively correct.

## 9. PCA visualization

PCA is fitted on Train and then applied to Test. The first two principal components explain approximately 60.7% of the variance (35.3% and 25.3%). The two-dimensional plot is useful for visual inspection but does not preserve all information from the eight original features.

## 10. Cluster interpretation

The K-Means clusters are interpreted using median nutritional profiles, food-category composition, and foods close to cluster centers.

| Cluster | Name | Number of records | Share |
|---|---|---:|---:|
| 0 | Low energy | 14,501 | 36.3% |
| 1 | High protein | 10,190 | 25.5% |
| 2 | High energy and carbohydrates | 15,309 | 38.3% |

These labels describe relative characteristics within this dataset. They should not be treated as universal nutrition grades.

## 11. Limitations

- Missingness is not uniform across nutritional indicators or food categories.
- Median imputation may reduce differences between foods.
- Some unusually large values require further verification against source records.
- Category-level findings depend on the project's category-mapping rules.
- Silhouette around 0.26 indicates overlap between clusters.
- Values per 100 g or 100 ml do not represent actual serving sizes.
- The dataset does not include individual health status, activity, dietary habits, or weight-change outcomes.

The results are descriptive and exploratory. They do not constitute medical advice or demonstrate that a particular food causes weight loss.
