
```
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
```

```python
class SimpleEmbedding(tf.keras.Model):
  def __init__(self, vocabulary, out_dim=32):
    super().__init__()
    self.embedding = tf.keras.Sequential([
        tf.keras.layers.StringLookup(vocabulary=vocabulary, mask_token=None),
        tf.keras.layers.Embedding(input_dim=len(vocabulary)+1, output_dim=out_dim)
    ])
  def call(self, id):
    return self.embedding(id)

movie_ids = [f"movie{i}" for i in range(100_000)]
movie_model = SimpleEmbedding(movie_ids)
movie_model.call(tf.constant(movie_ids[:3]))

user_ids = [f"user{i}" for i in range(3_000)]
user_model = SimpleEmbedding(user_ids)
user_model.call(tf.constant(user_ids[:3]))

ratings = [4, 5, 3, 2, 4]
```