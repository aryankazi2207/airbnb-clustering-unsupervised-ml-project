🏠 Airbnb Listing Clustering
Unsupervised Machine Learning & Data Mining Project

This project applies unsupervised machine learning to discover hidden patterns in Airbnb listings.
Custom implementations of K-Means and Bisecting K-Means clustering algorithms are used (from scratch) to segment listings based on price, availability, location, and room type.

📌 Problem Statement

Airbnb listings vary widely in price, availability, and host behavior.
The objective of this project is to group similar listings into meaningful clusters that reveal market segments and business insights without using labeled data.

📊 Dataset

The dataset contains thousands of Airbnb listings with attributes such as:

Price

Room type

Availability

Host listing count

Geographic location

Only relevant features were selected for clustering.

🔧 Data Preprocessing

Column Pruning
Removed irrelevant features: id, host_name, last_review

Missing Values
Dropped rows with missing reviews_per_month

Filtering
Removed inactive listings (availability_365 = 0)

Feature Selection

longitude

availability_365

calculated_host_listings_count

price

room_type

Encoding
One-hot encoded room_type

Scaling
Standardized numerical features using StandardScaler

Dimensionality Reduction
Applied PCA to visualize clusters in 2D

🧠 Algorithms Implemented
🔹 K-Means (from scratch)

K-Means partitions the dataset into k clusters by minimizing the distance between data points and their cluster centroids.

Steps:

Initialize centroids using K-Means++

Assign each point to the nearest centroid

Recalculate centroids

Repeat until convergence

🔹 Bisecting K-Means (from scratch)

Bisecting K-Means starts with one cluster and recursively splits the cluster with the highest error.

Uses K-Means with k=2 at each step

Uses Silhouette Score to decide when to stop

Automatically selects the optimal number of clusters

📐 Model Selection
🔸 Elbow Method

Used to find optimal k by plotting MSE vs k.

🔸 Silhouette Score

Measures how well-separated the clusters are.

📊 Visualizations

Elbow curve

Silhouette score plot

K-Means cluster plot

Bisecting K-Means cluster plot

🏆 Key Results

K-Means optimal k ≈ 5

Bisecting K-Means found more natural cluster boundaries

Silhouette-based stopping improved interpretability
