# Analysis of Medicines from Egyptian Pharmacies

This project performs a comprehensive analysis of the "Medicines from Egyptian Pharmacies" dataset. The analysis includes data loading, cleaning, exploratory data analysis, and visualization to derive insights and recommendations.

## Dataset

The dataset used in this project is `medicines_data_updated.csv`, which is located in the `Datasets/` directory. It contains information about various medicines available in Egyptian pharmacies.

The columns in the dataset include:
- `Price`: The price of the medicine in Egyptian Pounds (EGP).
- `Company`: The company that manufactures the medicine.
- `Form`: The form of the medicine (e.g., tablet, capsule, syrup).
- `Category`: The therapeutic category of the medicine.
- `Date`: The date the data was recorded.

## Analysis and Visualizations

The analysis is performed in the `Medicines_from_Egyptian_Pharmacies.ipynb` notebook. The key steps of the analysis are:

1.  **Data Loading and Initial Exploration:** The dataset is loaded into a pandas DataFrame, and initial exploration is done to understand its structure.
2.  **Data Cleaning and Preprocessing:** This includes handling missing values and converting data types.
3.  **Exploratory Data Analysis (EDA):**
    *   **Univariate Analysis:** Distribution of prices, top companies, and distribution of medicine forms and categories.
    *   **Bivariate Analysis:** Average price by company, price variation across forms and categories.
    *   **Multivariate Analysis:** Price by company and form.

## How to Run

1.  Ensure you have Python and Jupyter Notebook installed.
2.  Install the required libraries:
    ```bash
    pip install pandas numpy matplotlib seaborn
    ```
3.  Open the `Medicines_from_Egyptian_Pharmacies.ipynb` notebook in Jupyter and run the cells.

## Key Insights

- The distribution of medicine prices is right-skewed, with most medicines being inexpensive.
- A few companies dominate the market.
- Tablets are the most common form of medicine.
- There is significant price variation across companies, forms, and categories.

## Actionable Recommendations

- Investigate why certain companies have higher average prices.
- Identify market opportunities in underrepresented medicine categories.
- Optimize pricing strategies based on the form of the medicine.
- Provide consumers with information to make informed decisions.
