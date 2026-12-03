# Credit Card Customer Segmentation (ARTI308 - Machine Learning)

## Project Overview
This project applies **K-Means Clustering** (unsupervised learning) to segment credit card holders in the `CC_GENERAL.csv` dataset (8,950 customers, 18 features) based on their usage behavior, such as balances, purchases, cash advances, payments, and tenure. The goal is to identify distinct customer groups to support targeted marketing strategies.

## Libraries Used
- **Data Manipulation:** `numpy`, `pandas`
- **Visualization:** `matplotlib`, `seaborn`
- **Preprocessing, Clustering & Evaluation:** `StandardScaler`, `KMeans`, `silhouette_score`, `PCA` (`scikit-learn`)

## Steps Performed in This Lab

1. **Data Loading & Initial Exploration**
   - Loaded `CC_GENERAL.csv` into a DataFrame (`df`).
   - Inspected the dataset structure and summary statistics using `head()`, `shape` `(8950, 18)`, `info()`, and `describe()`.

2. **Data Cleaning**
   - Dropped the `CUST_ID` column since it is only an identifier and does not describe customer behavior.
   - Checked for missing values (`MINIMUM_PAYMENTS`: 313 missing, `CREDIT_LIMIT`: 1 missing).
   - Handled missing values using mean imputation (`df.fillna(df.mean())`) and verified that no missing values remained.

3. **Exploratory Data Analysis (EDA)**
   - Plotted histograms for all numerical features to inspect their distributions.
   - Generated a correlation heatmap to examine relationships between features.
   - Created scatter plots for `BALANCE` vs. `PURCHASES` and `BALANCE` vs. `CASH_ADVANCE`.

4. **Feature Scaling**
   - Standardized all features using `StandardScaler` (`X_scaled`) so that features with larger ranges (e.g., `BALANCE`, `CREDIT_LIMIT`) do not dominate distance calculations in K-Means.

5. **Determining the Optimal Number of Clusters (K)**
   - **Elbow Method:** Trained K-Means models for `K` from 1 to 10 (`random_state=42`, `n_init=10`) and plotted inertia values.
   - **Silhouette Score:** Computed and plotted silhouette scores for `K` from 2 to 10 along with a summary table.
   - Selected **`K = 3`** as it achieved the highest silhouette score (`0.2506`) and aligned with the elbow curve.

6. **Final K-Means Model & Cluster Analysis**
   - Trained the final K-Means model with `n_clusters=3`, `random_state=42`, and `n_init=10`.
   - Added the predicted labels as a `Cluster` column to `df`.
   - Calculated feature averages per cluster using `groupby('Cluster').mean()` and counted customers per segment:
     - **Cluster 0 — Cash Advance Users (1,596 customers):** High balances and heavy reliance on cash advances, with low purchase and full-payment rates.
     - **Cluster 1 — High-Value / Heavy Purchasers (1,235 customers):** Highest total, one-off, and installment purchases, highest credit limits, highest payments, and highest full-payment rate.
     - **Cluster 2 — Low-Activity / Average Customers (6,119 customers):** Largest segment with relatively low balances, purchases, cash advances, and credit limits.

7. **Cluster Visualization**
   - Applied **PCA** (`n_components=2`) on `X_scaled` to project the 17 features into 2D space and visualize the 3 customer clusters.
