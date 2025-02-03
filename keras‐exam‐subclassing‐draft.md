```python
import tensorflow as tf
import pandas as pd
import random

class SimpleRetrieval(keras.Model):
  def __init__(self, movie_ids, user_ids):
    super().__init__()
    self.movie_model = embedding_layer(movie_ids)
    self.user_model = embedding_layer(user_ids)
    self.loss_fn = keras.losses.CategoricalCrossentropy(from_logits=True)
    self.loss_fn = lambda labels, logits: tf.reduce_mean(
        tf.nn.softmax_cross_entropy_with_logits(labels, logits))
  def call(self, features):
    movie_embeddings = self.movie_model(features[0])
    user_embeddings = self.user_model(features[1])
    movie_embeddings = tf.math.l2_normalize(movie_embeddings, axis=-1)
    user_embeddings = tf.math.l2_normalize(user_embeddings, axis=-1)
    logits = tf.matmul(user_embeddings, movie_embeddings, transpose_b=True)
    labels = tf.eye(batch_size := tf.shape(user_embeddings)[0])
    self.add_loss(self.loss_fn(labels, logits))
    return movie_embeddings, user_embeddings

def embedding_layer(vocabulary, out_dim=32):
  return keras.Sequential([
      layers.StringLookup(vocabulary=vocabulary),
      layers.Embedding(input_dim=len(vocabulary)+1, output_dim=out_dim)
  ])

m, u, n = 10_000, 1_000, 3_000  # m movies, u users, n examples
movies = [f"movie{random.randrange(m)}" for _ in range(n)]
users = [f"user{random.randrange(u)}" for _ in range(n)]
df = pd.DataFrame({"movie_id": movies, "user_id": users})
d_ = tf.data.Dataset.from_tensor_slices(
    ((df.movie_id.values.tolist(), df.user_id.values.tolist()),))
ds = d_.batch(32).cache()

model = SimpleRetrieval(df.movie_id.unique(), df.user_id.unique())
adamw = keras.optimizers.AdamW(learning_rate=1 / 300, weight_decay=1 / 1000)
model.compile(optimizer=adamw, metrics=[[], []])
model.fit(ds, epochs=3)
```