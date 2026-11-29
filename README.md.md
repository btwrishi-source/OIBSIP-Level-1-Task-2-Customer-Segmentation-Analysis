# Customer Segmentation Analysis

## Project Overview

Customer Segmentation Analysis is a machine learning project that groups e-commerce customers into different segments based on their purchasing behaviour using the K-Means clustering algorithm.

The goal of this project is to identify different types of customers based on their recency, frequency, and monetary value (RFM) and help businesses develop targeted marketing strategies.

## Objective

- Analyze customer purchasing behaviour.
- Perform Recency, Frequency, and Monetary (RFM) analysis.
- Apply K-Means clustering to segment customers.
- Use the Elbow Method to determine the optimal number of clusters.
- Visualize customer segments.
- Generate marketing recommendations for different customer groups.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Dataset

The dataset used in this project is `customer_segmentation_100k.csv`.

It contains the following columns:

| Column | Description |
|---|---|
| `customer_id` | Unique identifier for each customer |
| `qtt_order` | Number of orders placed by the customer |
| `total_spent` | Total amount spent by the customer |
| `last_order` | Date of the customer's last order |

## Methodology

### 1. Data Loading and Inspection
Load the dataset using Pandas and inspect its structure, column types, and statistical information.

### 2. Data Cleaning
- Handle missing values.
- Remove duplicate records.
- Convert dates into datetime format.
- Remove invalid values.

### 3. Exploratory Data Analysis
Analyze customer order frequency and spending behaviour using descriptive statistics and visualizations.

### 4. RFM Analysis
Create three behavioural features:

- **Recency:** Days since the customer's last purchase.
- **Frequency:** Number of orders placed.
- **Monetary:** Total amount spent.

### 5. Feature Standardization
Apply StandardScaler to standardize the RFM features before clustering.

### 6. Elbow Method
Use the Elbow Method to analyze Within-Cluster Sum of Squares (WCSS) and determine an appropriate number of clusters.

### 7. K-Means Clustering
Apply the K-Means algorithm to group customers into distinct behavioural segments.

### 8. Cluster Visualization
Visualize the customer segments using:

- Recency vs Frequency
- Frequency vs Monetary

### 9. Cluster Profiling
Analyze the mean values of Recency, Frequency, and Monetary for each cluster.

### 10. Marketing Recommendations
Generate marketing strategies based on customer segment characteristics.

## Customer Segmentation Features

| Feature | Meaning |
|---|---|
| Recency | How recently a customer purchased |
| Frequency | How often a customer purchases |
| Monetary | How much a customer spends |

## Visualizations

The project includes:

- Order frequency distribution
- Customer spending distribution
- Elbow Method graph
- Recency vs Frequency scatter plot
- Frequency vs Monetary scatter plot
- Customer distribution bar chart

## Marketing Strategies

Different customer segments can be targeted with different strategies:

- **Loyal and High-Value Customers:** Loyalty rewards, VIP benefits, and exclusive offers.
- **At-Risk or Inactive Customers:** Reactivation emails and personalized discounts.
- **Frequent Low-Spending Customers:** Product bundles, cross-selling, and upselling.
- **Recent High-Spending Customers:** Premium product recommendations and exclusive deals.
- **Regular Customers:** Personalized promotions and engagement campaigns.

## Project Results

The K-Means clustering algorithm groups customers based on their purchasing behaviour.

The resulting customer segments help businesses:

- Identify high-value customers.
- Understand customer purchasing patterns.
- Improve customer retention.
- Develop targeted marketing campaigns.
- Increase customer engagement.
- Make data-driven marketing decisions.

## How to Run the Project

### Step 1: Install Python Libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### Step 2: Open Jupyter Notebook

```bash
jupyter notebook
```

### Step 3: Load Dataset

Place the `customer_segmentation_100k.csv` file in the same directory as the notebook.

### Step 4: Run the Notebook

Open the notebook and execute all cells sequentially.

## Output

The project generates a segmented customer dataset named:

`customer_segmentation_results.csv`

This file contains the original customer data, RFM features, and assigned cluster labels.

## Conclusion

Customer Segmentation Analysis using K-Means clustering helps identify distinct customer groups based on purchasing behaviour.

By analyzing Recency, Frequency, and Monetary values, businesses can understand their customers better and implement effective marketing strategies to improve customer retention and overall business performance.

---

**Project:** Customer Segmentation Analysis  
**Algorithm:** K-Means Clustering  
**Domain:** Machine Learning / Data Analytics
