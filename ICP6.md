Video Link: https://youtu.be/565yMtJ_qpo

In this ICP, it teaches how applying a K means clustering in a dataset of a case which is developing a customer segmentation to define marketing strategy. The aim is summarising the usage factor of active credit card holders. Several Machine Learning algorithms and techniques have been used in this ICP to fulfilled the requirements. They are KMeans Clustering, Standard Scaler, Principal Component Analysis (PCA) and Pandas. Begging with removing any null values before applying KMeans, this step has been done after checking where are the null values are located in the dataset and they were removed, specifically, they are replaced by mean. Finally, the elbow method is used to find a good number of clustering which 16 fitting KMeans algorithm, after that, the Silhouette was calculated above the clustering as result the score was 0.35.

![](https://github.com/aha85b/CS5590PDL/blob/main/ICP6/screenshots/1.png?raw=true)  

Second task was to try feature scaling then apply it to KMeans using scaled features. Yes, it does show improvement with Silhouette score. 

![](https://github.com/aha85b/CS5590PDL/blob/main/ICP6/screenshots/2.png?raw=true)

Last task was to apply KMeans algorithm on PCA using the same dataset. In order to apply PCA it required a scaling the features. Yes, there was an improvement on the dataset as the Silhouette Score is 26. 

![](https://github.com/aha85b/CS5590PDL/blob/main/ICP6/screenshots/3.png?raw=true)  