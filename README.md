# Credit Card Customer Segmentation using K-Means Clustering

## About K-Means Clustering

K-Means Clustering is an unsupervised machine learning algorithm used to group similar data points into clusters based on their characteristics. Unlike supervised learning, it does not require a target variable. The algorithm works by assigning data points to the nearest centroid and repeatedly updating the centroids until the clusters become stable. K-Means is widely used for customer segmentation, market analysis, recommendation systems, image compression, and pattern discovery.

---

## About the Dataset

The project uses the **Credit Card Customer Dataset**, which contains information about **8,950 active credit card customers** with **17 numerical features**. The dataset includes customer financial information such as account balance, purchases, cash advances, credit limits, payments, purchase frequency, and tenure over a six-month period. Since the dataset does not contain a target variable, it is ideal for applying K-Means Clustering.

---

## Work Done

- Loaded and explored the dataset.
- Checked and handled missing values.
- Removed the `CUST_ID` column.
- Standardized all numerical features using **StandardScaler**.
- Determined the optimal number of clusters using the **Elbow Method**.
- Evaluated clustering performance using the **Silhouette Score**.
- Trained the K-Means Clustering model.
- Assigned cluster labels to each customer.
- Analyzed the characteristics of each customer segment.
- Applied **Principal Component Analysis (PCA)** for two-dimensional visualization of clusters.
- Saved the trained model and clustered dataset for future use.

---

## Conclusion

The K-Means Clustering model successfully segmented customers into **three meaningful groups** based on their credit card usage patterns. The identified clusters represent premium customers, regular customers, and customers who frequently use cash advances. These insights can help financial institutions improve customer segmentation, design targeted marketing campaigns, and provide personalized financial services. This project demonstrates the practical application of unsupervised learning for solving real-world business problems.