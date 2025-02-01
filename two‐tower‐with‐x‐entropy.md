https://www.tensorflow.org/recommenders/examples/basic_retrieval

* Accuracy, BinaryAccuracy, BinaryCrossentropy, CategoricalAccuracy, CategoricalCrossentropy

```python
import pandas as pd
import random

m, u, n = 10_000, 1_000, 3_000  # m movies, u users, n examples
movies = [f"movie{random.randrange(m)}" for _ in range(n)]
users = [f"user{random.randrange(u)}" for _ in range(n)]
df = pd.DataFrame({"movie_id": movies, "user_id": users})
d_ = tf.data.Dataset.from_tensor_slices({
    "movie_id": df.movie_id.values,
    "user_id": df.user_id.values,
})
ds = d_.batch(32).cache()

class SimpleEmbedding(tf.keras.Model):
  def __init__(self, vocabulary, out_dim=32):
    super().__init__()
    self.embedding = tf.keras.Sequential([
        tf.keras.layers.StringLookup(vocabulary=vocabulary, mask_token=None),
        tf.keras.layers.Embedding(input_dim=len(vocabulary)+1, output_dim=out_dim)
    ])
  def call(self, id):
    return self.embedding(id)

movie_model = SimpleEmbedding(df.movie_id.unique())
user_model = SimpleEmbedding(df.user_id.unique())

class SimpleRetrievalLoss:
  def __init__(self, metrics=None):
    self.metrics = metrics or []
  def __call__(self, user_embeddings, candidate_embeddings):
    normalize = partial(tf.math.l2_normalize, axis=1)
    embeddings = (normalize(e) for e in (user_embeddings, candidate_embeddings))
    batch_size = tf.shape(user_embeddings)[0]
    labels = tf.eye(batch_size)  # TODO: better negative examples.
    logits = tf.matmul(*embeddings, transpose_b=True)
    loss = tf.reduce_mean(
        tf.nn.softmax_cross_entropy_with_logits(labels=labels, logits=logits))
    for metric in self.metrics:
      metric.update_state(labels, probabilities := tf.nn.softmax(logits))
    return loss

loss = SimpleRetrievalLoss()
u16 = user_model.call(df.user_id[:16])
m16 = movie_model.call(df.movie_id[:16])
assert u16.shape[0] == m16.shape[0]
loss(u16, m16)
```