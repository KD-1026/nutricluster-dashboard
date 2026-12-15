# Dataset

## Source dataset

This project uses **Global Food and Nutrition Database 2026** by Muhammad Ahsan.

Source: https://www.kaggle.com/datasets/ahsanneural/global-food-and-nutrition-database-2026/

Original CSV filename: `comprehensive_foods_usda.csv`

The original dataset contains 40,000 records and 24 columns.

## Cleaned dataset

`comprehensive_foods_usda_cleaned.csv` is the cleaned dataset produced for this project.

- 40,000 rows
- 12 columns
- Eight nutritional indicators plus descriptive/category fields

The eight model features are:

`calories`, `protein_g`, `fat_g`, `carbs_g`, `fiber_g`, `sugar_g`, `saturated_fat_g`, `sodium_mg`.

## Reproducing the notebook

Download the original `comprehensive_foods_usda.csv` from the Kaggle source and place it in the repository root.

The notebook searches its working directory for a CSV and prioritizes a filename containing `comprehensive_foods`. The cleaned CSV in this folder is an output/reference file and should not be renamed as the raw input.
