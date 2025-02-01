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

user_ids = [f"user{i}" for i in range(100_000)]
user_model = SimpleEmbedding(user_ids)
user_model.call(tf.constant(user_ids[:3]))
```