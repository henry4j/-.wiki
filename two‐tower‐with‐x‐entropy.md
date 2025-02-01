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

class SimpleRetrieval(tf.keras.Model):
    def __init__(self, movie_ids, user_ids):
        super().__init__()
        self.movie_model = SimpleEmbedding(movie_ids)
        self.user_model = SimpleEmbedding(user_ids)
        self.loss = SimpleRetrievalLoss()

    def call(self, features): # The crucial call method!
        movie_embeddings = self.movie_model(features["movie_id"])
        user_embeddings = self.user_model(features["user_id"])
        print(f'{movie_embeddings.shape=}-----')
        return movie_embeddings, user_embeddings # Or return a combined tensor if needed

    def compute_loss(self, features, *args, **kwargs):
        movie_embeddings, user_embeddings = self(features) # Use the call method here
        return self.loss(movie_embeddings, user_embeddings)

loss = SimpleRetrievalLoss()
u16 = user_model.call(df.user_id[:16])
m16 = movie_model.call(df.movie_id[:16])
assert u16.shape[0] == m16.shape[0]
loss(u16, m16)
```