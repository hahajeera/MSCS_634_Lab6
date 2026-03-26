Project Overview

This lab explores clustering techniques using the Wine dataset from sklearn.datasets. The objective is to implement and compare Hierarchical Clustering and DBSCAN Clustering. You will analyze cluster formation, visualize results, and evaluate clustering quality using multiple metrics.

The lab demonstrates how different clustering algorithms handle data grouping, noise points, and the effect of parameter selection on cluster structure.

Dataset

The Wine dataset consists of 178 samples with 13 numerical features corresponding to chemical properties of wines derived from three cultivars. The dataset is commonly used for classification and clustering experiments.

Lab Steps
1. Data Preparation and Exploration

Load the Wine dataset from sklearn.

Examine dataset structure using .head(), .info(), and .describe().

Standardize all features using StandardScaler to ensure uniform scaling.

2. Hierarchical Clustering

Apply Agglomerative Hierarchical Clustering.

Test different numbers of clusters (n_clusters) to determine optimal grouping.

Visualize clusters using scatter plots.

Generate a dendrogram to understand hierarchical relationships.

3. DBSCAN Clustering

Apply DBSCAN clustering algorithm.

Experiment with different eps and min_samples parameters to observe cluster formation.

Visualize clusters, highlighting noise points.

Evaluate clustering using metrics:

Silhouette Score

Homogeneity Score

Completeness Score

4. Analysis and Insights

Compare results between Hierarchical and DBSCAN clustering.

Discuss the effect of parameter selection on clustering outcomes.

Reflect on strengths and weaknesses of each algorithm based on observed results.

Tools and Libraries

Python 3

Jupyter Notebook / Google Colab

numpy, pandas, matplotlib, seaborn

sklearn (datasets, preprocessing, cluster, metrics)

scipy (for dendrogram visualization)

How to Run

Open the Jupyter Notebook or Google Colab file.

Run the code cells sequentially for data exploration, clustering, and evaluation.

Review visualizations for both Hierarchical and DBSCAN clustering results.

Note performance metrics for cluster quality evaluation.

Key Learnings

Standardizing features is critical for distance-based clustering algorithms.

Hierarchical clustering provides a dendrogram, useful for understanding nested cluster structures.

DBSCAN can detect noise points and does not require specifying the number of clusters upfront.

Parameter selection (n_clusters for Hierarchical, eps and min_samples for DBSCAN) greatly affects clustering outcomes.

Silhouette, Homogeneity, and Completeness metrics provide quantitative measures for evaluating clustering quality.

References

Pedregosa, F., Varoquaux, G., Gramfort, A., Michel, V., Thirion, B., Grisel, O., … Duchesnay, É. (2011). Scikit-learn: Machine learning in Python. Journal of Machine Learning Research, 12, 2825–2830.

Han, J., Pei, J., & Kamber, M. (2012). Data mining: Concepts and techniques (3rd ed.). Morgan Kaufmann.

Jain, A. K. (2010). Data clustering: 50 years beyond K-means. Pattern Recognition Letters, 31(8), 651–666.