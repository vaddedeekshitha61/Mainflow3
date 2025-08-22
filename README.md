# Customer Segmentation Using Clustering

## Project Overview
This project performs **customer segmentation** using clustering techniques to group customers based on their purchasing behavior. The aim is to provide actionable insights for targeted marketing, resource allocation, and business strategy optimization.
## Dataset
- **File:** `customer_data.csv`  
- **Columns:**
  - `Customer ID` – Unique identifier for each customer
  - `Age` – Age of the customer
  - `Annual Income` – Customer income in USD (or any currency)
  - `Spending Score` – Score based on customer spending behavior
## Steps Performed

1. **Data Loading & Inspection**
   - Loaded the dataset using Pandas.
   - Checked shape, missing values, duplicates, and data types.
   - Explored summary statistics to understand feature distributions.

2. **Data Preprocessing**
   - Standardized features using `StandardScaler` to ensure all columns have the same scale.
   - This step is crucial for distance-based clustering algorithms.

3. **Clustering**
   - Determined the optimal number of clusters using:
     - **Elbow Method** (WCSS vs. clusters)
     - **Silhouette Score** (optional)
   - Applied **K-Means Clustering**.
   - Assigned cluster labels to each customer.

4. **Visualization**
   - Reduced dimensions using **PCA** for 2D visualization.
   - Plotted clusters with distinct colors.
   - Created additional plots such as pair plots and centroid visuals to interpret clusters.

5. **Insights & Recommendations**
   - Identified high-spending customers for targeted promotions and loyalty programs.
   - Suggested marketing strategies tailored to different income and age segments.
   - Provided a framework for resource allocation based on customer clusters.

## Deliverables
- Clustered dataset with assigned cluster labels.
- Elbow Method plot for determining optimal clusters.
- 2D scatter plot visualizing clusters.
- Additional visualizations for deeper insights (pair plots, centroids, heatmaps).
## Tools & Libraries
- Python 3
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn (for StandardScaler, KMeans, PCA)
- Optional: Plotly for interactive visualizations
## Expected Outcomes
- Meaningful segmentation of customers based on spending behavior.
- Actionable insights for marketing and business strategy.
- Visual understanding of customer clusters for strategic planning.
