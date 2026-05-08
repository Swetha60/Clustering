# K-Means Clustering on Mall Customers Dataset

## Objective
The objective of this project is to perform customer segmentation using the K-Means Clustering algorithm. Customers are grouped based on their Annual Income and Spending Score.

---

## Tools and Technologies Used
- Python
- Pandas
- Matplotlib
- Scikit-learn

---

## Dataset Used
MallCustomers Dataset

Columns used:
- Annual Income (k$)
- Spending Score (1-100)

---

## Concepts Used
- Unsupervised Learning
- K-Means Clustering
- Elbow Method
- Centroids
- Cluster Visualization

---

## Steps Performed

### 1. Imported Libraries
Imported pandas, matplotlib, and sklearn libraries.

### 2. Loaded Dataset
Read the MallCustomers dataset using pandas.

### 3. Selected Features
Selected:
- Annual Income
- Spending Score

for clustering.

### 4. Used Elbow Method
Calculated WCSS values for different K values to find the optimal number of clusters.

### 5. Built K-Means Model
Created K-Means model with optimal K value.

### 6. Assigned Cluster Labels
Assigned cluster numbers to customers.

### 7. Visualized Clusters
Displayed clusters and centroids using scatter plots.

---

## What is K-Means?
K-Means is an unsupervised machine learning algorithm used to group similar data points into clusters.

---

## What are Centroids?
Centroids are the center points of clusters. Each cluster has one centroid representing the average location of all points in that cluster.

---

## How to Choose K?
K value is chosen using the Elbow Method. The point where the graph bends like an elbow is selected as the optimal K value.

---

## Output
- Elbow Plot
- Cluster Labels
- Cluster Visualization with Centroids

## Final Outcome
This project helps in understanding:
- Customer Segmentation
- Unsupervised Learning
- Clustering Techniques
- Data Grouping Patterns
