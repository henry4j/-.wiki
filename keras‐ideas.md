
https://www.tensorflow.org/guide/keras/preprocessing_layers

* layers.TextVectorization, layers.Normalization, layers.Discretization
* **layers.StringLookup(vocabulary=vocabulary)**
* layers.StringLookup(output_mode="one_hot")(gender)
* layers.IntegerLookup(output_mode="one_hot")(children_count)
* layers.CategoryEncoding(num_tokens=32, output_mode="multi_hot")(hasher(zip_code))
* **layers.LSTM(32)**(**layers.Embedding**(input_dim=**text_vectorizer.vocabulary_size()**, output_dim=32)(description))
* **keras.utils.to_categorical** to one-hot encode your target labels for multi-class classification.

https://www.tensorflow.org/guide/keras/functional_api#manipulate_complex_graph_topologies

```python
model_10_classes = keras.Sequential([
  base_model, layers.Dense(10, activation="softmax")
])
model_2_classes_sigmoid = keras.Sequential([
  base_model, layers.Dense(1, activation="sigmoid")
])
model_2_classes_softmax = keras.Sequential([
  base_model, layers.Dense(2, activation="softmax")
])
model_2_classes_softmax.compile(loss="categorical_crossentropy", metrics=["accuracy"])
model_2_classes_sigmoid.compile(loss="binary_crossentropy", metrics=["accuracy"])
```

---

https://www.tensorflow.org/recommenders/examples/basic_retrieval

* BinaryCrossentropy, CategoricalCrossentropy (y_true: one-hot), SparseCategoricalCrossentropy (y_true: integer)
* Accuracy, BinaryAccuracy, CategoricalAccuracy

```python
import tensorflow as tf
import pandas as pd
import random
from functools import partial

class SimpleRetrieval(tf.keras.Model):
  def __init__(self, movie_ids, user_ids):
    super().__init__()
    self.movie_model = SimpleEmbedding(movie_ids)
    self.user_model = SimpleEmbedding(user_ids)
    self.loss = SimpleRetrievalLoss()
  def call(self, features):  # The crucial call method!
    movie_embeddings = self.movie_model(features["movie_id"])
    user_embeddings = self.user_model(features["user_id"])
    return movie_embeddings, user_embeddings
  def compute_loss(self, features, *args, **kwargs):
    movie_embeddings, user_embeddings = self(features)  # Use the call method here
    return self.loss(movie_embeddings, user_embeddings)

class SimpleRetrievalLoss:
  def __init__(self, metrics=None):
    self.metrics = metrics or []
  def __call__(self, user_embeddings, candidate_embeddings):
    normalize = partial(tf.math.l2_normalize, axis=1)
    embeddings = (normalize(e) for e in (user_embeddings, candidate_embeddings))
    labels = tf.eye(tf.shape(user_embeddings)[0])
    logits = tf.matmul(*embeddings, transpose_b=True)
    loss = tf.reduce_mean(
        tf.nn.softmax_cross_entropy_with_logits(labels=labels, logits=logits))
    for metric in self.metrics:
      metric.update_state(labels, probabilities := tf.nn.softmax(logits))
    return loss

class SimpleEmbedding(tf.keras.Model):
  def __init__(self, vocabulary, out_dim=32):
    super().__init__()
    self.embedding = tf.keras.Sequential([
        tf.keras.layers.StringLookup(vocabulary=vocabulary, mask_token=None),
        tf.keras.layers.Embedding(input_dim=len(vocabulary)+1, output_dim=out_dim)
    ])
  def call(self, id):
    return self.embedding(id)

m, u, n = 10_000, 1_000, 3_000  # m movies, u users, n examples
movies = [f"movie{random.randrange(m)}" for _ in range(n)]
users = [f"user{random.randrange(u)}" for _ in range(n)]
df = pd.DataFrame({"movie_id": movies, "user_id": users})
d_ = tf.data.Dataset.from_tensor_slices({
    "movie_id": df.movie_id.values,
    "user_id": df.user_id.values,
})
ds = d_.batch(32).cache()

model = SimpleRetrieval(df.movie_id.unique(), df.user_id.unique())
adamw = tf.keras.optimizers.AdamW(learning_rate=1 / 300, weight_decay=1 / 1000)
model.compile(optimizer=adamw)
model.fit(ds, epochs=3)
```