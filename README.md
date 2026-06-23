# Retail Customer Segmentation Using Hierarchical and K-Means Clustering

## Project Overview

This project applies Hierarchical Clustering and K-Means Clustering techniques to segment retail customers based on purchasing behavior and identify meaningful customer groups for targeted business strategies.

## Dataset Features

* Annual Spend
* Visit Frequency
* Average Basket Size
* Category Diversity

## Objectives

* Perform customer segmentation using clustering methods
* Detect and handle outliers
* Evaluate cluster quality using silhouette scores
* Compare Hierarchical and K-Means results
* Generate actionable marketing strategies

## Methods Used

**Hierarchical Clustering**

* Ward's linkage method
* Dendrogram analysis

**K-Means Clustering**

* Elbow Method for selecting K value
* Silhouette score validation

## Results

* Hierarchical Clustering:

  * Optimal clusters: 2
  * Silhouette Score: 0.4830
  * Produced highly imbalanced groups

* K-Means Clustering:

  * Optimal clusters: 4
  * Silhouette Score: 0.4058
  * Generated balanced and meaningful customer segments:

    * Premium Shoppers
    * Moderate Regulars
    * Occasional Browsers
    * Budget Shoppers

## Conclusion

K-Means clustering proved more effective for practical retail customer segmentation by producing balanced and actionable customer groups, while Hierarchical clustering was useful for structure analysis and outlier detection.

## Future Scope

* Include demographic and seasonal features
* Explore DBSCAN and Gaussian Mixture Models
* Build advanced customer behavior models
