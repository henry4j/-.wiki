Ch 0. Lots of unlabeled data points – semi-supervised (pseudo labels of confident instances, similar instances, and synthetic instances by Gen AI), transfer learning (pretraining), data augmentation, and active learning (most informative data points) – Label propagation is copying some (or all) of the labels from labeled instances to similar unlabeled ones.  
Ch 7. Ensemble Learning and Random Forests: bagging, boosting (adaboost, gradient boost, xg-boost), and stacking.  
Better ensembles for different models (SVMs, d. trees, logistic regressors), and different instances (bagging).  
Ch 8. LLE (slowest), PCA, Incremental PCA (on less memory), random PCA (faster), random projection (fastest), or t-SNE.  
* Pros: speed up subsequent training; gain insights from visualization; Cons: model quality loss, added complexity.
* np.cumsum(PCA(n_components=None).explained_variance_ratio)  # for # PCs for preserving 95% variance.
Ch 9. K-means uses elbow and silhouette scores to the k-number of clusters.  
