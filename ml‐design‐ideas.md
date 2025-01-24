Focus: 
* Data Science from Scratch -- Assessing your proficiency in ML model development and understanding of statistical principles.
* Ch 16. NLP / attention
* Ch 17. autoencoder

---

Practical guides, https://www.run.ai/guides

* Distributed training https://www.run.ai/guides/gpu-deep-learning/distributed-training
  * Data parallelism speeds up training – gradients from replicas are averaged and parameters on GPUs or PS.
  * ~~Model parallelism may speed up training and inference on some types of neural networks with some tweaks.~~
* Kubeflow basics https://www.run.ai/guides/kubernetes-architecture/kubeflow-pipelines-the-basics-and-a-quick-tutorial
* [LoRa](https://www.run.ai/guides/generative-ai/lora-fine-tuning) trains two more manageable low-rank matrices for weight adjustments ∆W on top of the original weight matrix W0.
* [RAG](https://cloud.google.com/use-cases/retrieval-augmented-generation) leverages powerful search algorithms to query external data such as knowledge bases. This augmented context enables the LLM to generate better responses.

---

What can cause prediction bias:
* Quantity and quality issues in dataset
  * Biased dataset, outliers & noises, insufficient features, and small, imbalanced dataset.
* Under-fitting and over-fitting models -- too simple, too complex, overly sensitive to examples.
* Bugs in the model training pipeline.

---

Traditional finetuning vs. RL fine tuning

* Takes a gradient descent to minimize loss (e.g., cross-entropy) with labeled datasets – maximum likelihood estimation.
* Adjust(?) a policy (from states to actions) to maximize cumulative reward from the environment – Sparse reward(?)

RL-HF on shopping recs.

* State: views, purchases, shopping carts, and lists, demos, time of day, and day of week.
* Actions: related items, top picks, top categories, a discount offer, and etc.
* Rewards: clicks, add to carts, purchases, ignored, hide, and not interested.

RL-HF on ads recs.

* choose the best subsets of ads for a user.
* revenue, user experience, and ROI for advertisers.
* state(s): user demos, historical data, profile (passions, intents), ...
* action(a): selecting a slate of ads from a pool of eligible candidates.
* reward: revenue, ux (engagement such as time spent & rating, not interested), ROI.
* policy DNN, reward DNN (feedback, preference), ...

---

Rules of thumb
* Redis 1M RPS/node, 500M RPS/cluster.
* Redis p50 <1ms, p99 <10ms.
* Amazon RDS and DynamoDB p50 <10ms, p99 <100ms.
* Gemini text, embedding model latencies p50 <30ms, p99 <300ms.

---

Practical guides for Defaults / Not Hard Rules

Hyperparameter | Try
--- | ---
Initializer | He initialization.
Activation | ReLU if shallow; Swish if deep.
Normalization | None if shallow; Batch norm if deep.
Regularization | Early stopping; weight decay if needed.
Optimizer | AdamW (adaptive moment estimation; weight decay decoupled) or Nesterov accelerated gradients.
Learning rate schedule | Performance scheduling or lcycle.

---

Hyperparameter | Multilabel binary classification | Multiclass classification
--- | --- | ---
\# hidden layers | Typically [1, 5] layers depending on the task | 〃
\# output neurons | 1 per binary label | 1 per class
Output layer activation | sigmoid | (sampled) softmax
Loss function | x-entropy | x-entropy

---

Hyperparameter | Typical values
--- | ---
\# hidden layers | [1, 5] layers x [10, 100] neurons per hidden layer
\# output neurons | 1 per prediction dimension
Hidden layer activation | ReLU
Output layer activation | None, ReLU/softplus (if positive outputs), or sigmoid/tanh (if bounded output)
Loss function | MSE, MAE, or Huber (quadratic for small errors for faster conversion; linear for outliers & large errors).

---

Ch 0. Lots of unlabeled data points – semi-supervised (pseudo labels of confident instances, similar instances, and synthetic instances by Gen AI), transfer learning (pretraining), data augmentation, and active learning (most informative data points) – Label propagation is copying some (or all) of the labels from labeled instances to similar unlabeled ones.

Ch 8. LLE (slowest), PCA, Incremental PCA (on less memory), random PCA (faster), random projection (fastest), or t-SNE.  
* Pros: speed up subsequent training; gain insights from visualization; Cons: model quality loss, added complexity.
* np.cumsum(PCA(n_components=None).explained_variance_ratio)  # for # PCs for preserving 95% variance.

Ch 9. K-means uses **elbow** and **silhouette** scores to the k-number of clusters.

Ch 5. Kernel trick makes it possible to train a nonlinear SVM model. This trick uses a special function to directly calculate the distances between the data points, as if they were in a higher-dimensional space.

* SVM is an algorithm (a machine) that leverages support vectors (crucial data points) close to decision boundaries and on and outside the epsilon tube.

Ch 7. Ensemble Learning and Random Forests: bagging, boosting (adaboost, gradient boost, xg-boost), and stacking.
* Better ensembles for different models (SVMs, d. trees, logistic regressors), and different instances (bagging).

Ch 10. MLP w/ output layer activation: sigmoid, softmax, tanh, ReLU/softplus; loss function: x-entropy, MSE, MAE, Huber.

* Logistic regressor can be made of a few neurons with sigmoid/softmax activation and x-entropy cost function.
* sparse_categorical_crossentropy, categorical_crossentropy, tf.keras.utils.to_categorical, or np.argmax(output, axis=1).
* non-trainable params, e.g., from a normalization layer.

Ch 11. Training DNN: Glorot/He initialization, ReLU activation, Better normalization, & Gradient clipping for exploding/vanishing gradients, and dying neurons. tanh activation for RNN, LSTM, and GRU.

* Glorot/He initialization makes the output SD as close as possible to the input SD, at the beginning of training.
* ReLU is usually a good default for the hidden layers, as it is fast and yields good results. Its ability to output precisely zero can also be useful in some cases. Moreover, it can sometimes benefit from optimized implementations as well as from hardware acceleration. The leaky ReLU variants of ReLU can improve the model's quality without hindering its speed too much compared to ReLU. The hyperbolic tangent (tanh) can be useful in the output layer if you need to output a number in a fixed range (by default between –1 and 1), but nowadays it is not used much in hidden layers, except in recurrent nets.

Ch 15. RNN, for long-range dependencies, LSTM/GRU, Conv1D(strides=2) for 2x range, WaveNet (dilation rate: 1, 2, 4, 8).
* D. patterns: sequence-to-sequence, sequence-to-vector (encoder), and optional vector-to-sequence (decoder).
* Seq-to-seq: time series (weather), machine translation, video captioning, speech to text, and music generation.
* Seq-to-vec: a music to a genre, a review to a sentiment, a preference to a playlist, a video from a watch history.
* SARIMA, ARIMA: hyperparams (p, q, d, P, Q, D, and s); try [0, 2] for p, q, P and Q. s: main seasonal period, e.g. 7D.
* To classify a video, take 1 image & 300 audio frames/s, run through Conv2D & Conv1D; get softmax after RNN.

```python
seq2vec_1d = tf.keras.Sequential([  # multivariate(5)
  tf.keras.layers.LSTM(32, input_shape=[None, 5]),
  tf.keras.layers.Dense(1)
])
seq2vec_14d = tf.keras.Sequential([
  tf.keras.layers.LSTM(32, input_shape=[None, 5]),
  tf.keras.layers.Dense(14)
])
seq2seq_14d = tf.keras.Sequential([
  tf.keras.layers.GRU(32, return_sequences=True, input_shape=[None, 5]),
  tf.keras.layers.Lambda(lambda x: x[:, -14:]),
  tf.keras.layers.Dense(14)
])
```

Ch 17. **autoencoder**: dimensionality reduction (dense representations), unsupervised pre-training, and anomaly detection.
* Train an autoencoder w/ reconstruction loss; train a classifier w/ lower layers transferred w/ scarce, labeled data.
* GAN (generative, adversarial network) has generator & discriminator parts. Diffusion: better in quality & diversity.

Ch 19. Training and Deploying TF models at Scale
* model.save(Path(model_name) / model_version, save_format="tf")
* AIP even has a matching engine service that lets you retrieve the approx. nearest neighbors.
* model = Model.upload(..., serving_container_image_uri=...)
* endpoint = Endpoint.create("text-embedding-005")
* endpoint.deploy(model, min_replica_count=1, …, machine_type="n1-standard-4", …, accelerator_count=2)
* with tf.device("/gpu:1"): …
tf.config.set_soft_device_placement(False)
* Model parallelism may speed up training and inference on some types of neural networks with some tweaks. 
* Data parallelism speeds up training – gradients from replicas are averaged and parameters on GPUs or PS.
* tf.distribute.MultiWorkerMirroredStrategy(), vs. MirroredStrategy(), or CentralStorageStrategy()

---

Ch 16. NLP / attention

* In practice, researchers focus on specific tasks: text summarization, question answering, classification, translation – Alan Turing chose to devise a chatbot capable of fooling humans into thinking that it was a human.
* Char-RNN (2016)
  * 0 (padding), 1 (unknown)
  * inputs and targets: "to be or not to b" and "o be not to be".
  * optimizer = nadam?
  * temperature, nucleus sampling, beam search vs. deep and wide GRU layers
  * rescale_logits(logits, temperature=(0, inf))  # as low as 0 (freezing) or argmax.
* Sentiment analysis (classification)
  * mask_zero=True
* NMT (neural machine translation)
  * tf.nn.sampled_softmax_loss()
* NMT enc-dec with added attention mechanism
  * encoder's hidden state, and the output at the previous step (or the target at the previous step).
  * all encoder outputs – to be aggregated by a weighted sum, a[t, i] has the weight for encoder i at step t.

Ch 18. Reinforcement learning.

* Unlike in supervised learning, the agent is not explicitly given the "right" answer. It does learn by trial and error.
* Unlike in unsupervised learning, it takes a form of supervision, through rewards – when making progress or failing.
* In some cases a replay buffer (memory) is used to ensure that the training algorithm gets fairly independent observations.
* An off-policy RL algorithm learns the value of the optimal policy (i.e., the sum of discounted rewards that can be expected for each state if the agent acts optimally) while the agent follows a different policy. Q-Learning is a good example of such an algorithm. In contrast, an on-policy algorithm learns the value of the policy that the agent actually executes, including both exploration and exploitation.