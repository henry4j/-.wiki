Ch 0. Lots of unlabeled data points – semi-supervised (pseudo labels of confident instances, similar instances, and synthetic instances by Gen AI), transfer learning (pretraining), data augmentation, and active learning (most informative data points) – Label propagation is copying some (or all) of the labels from labeled instances to similar unlabeled ones.

Ch 7. Ensemble Learning and Random Forests: bagging, boosting (adaboost, gradient boost, xg-boost), and stacking.  
Better ensembles for different models (SVMs, d. trees, logistic regressors), and different instances (bagging).

Ch 8. LLE (slowest), PCA, Incremental PCA (on less memory), random PCA (faster), random projection (fastest), or t-SNE.  
* Pros: speed up subsequent training; gain insights from visualization; Cons: model quality loss, added complexity.
* np.cumsum(PCA(n_components=None).explained_variance_ratio)  # for # PCs for preserving 95% variance.

Ch 9. K-means uses elbow and silhouette scores to the k-number of clusters.

Ch 10. MLP w/ output layer activation: sigmoid, softmax, tanh, ReLU/softplus; loss function: x-entropy, MSE, MAE, Huber.
Logistic regressor can be made of a few neurons with sigmoid/softmax activation and x-entropy cost function.
sparse_categorical_crossentropy, categorical_crossentropy.
tf.keras.utils.to_categorical, or np.argmax(output, axis=1)
non-trainable params, e.g., from a normalization layer.

Ch 11. Training DNN: Glorot/He initialization, Better activation functions, Better normalization, and Gradient clipping.
* Glorot/He initialization makes the output SD as close as possible to the input SD, at the beginning of training.
* ReLU is usually a good default for the hidden layers, as it is fast and yields good results. Its ability to output precisely zero can also be useful in some cases. Moreover, it can sometimes benefit from optimized implementations as well as from hardware acceleration. The leaky ReLU variants of ReLU can improve the model's quality without hindering its speed too much compared to ReLU. The hyperbolic tangent (tanh) can be useful in the output layer if you need to output a number in a fixed range (by default between –1 and 1), but nowadays it is not used much in hidden layers, except in recurrent nets.
