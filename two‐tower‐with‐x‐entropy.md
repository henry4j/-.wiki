```python
class SimpleRetrieval(tf.keras.Model):
  def __init__(self, movie_ids, user_ids):
    super().__init__()
    self.movie_model = SimpleEmbedding(movie_ids)
    self.user_model = SimpleEmbedding(user_ids)
    self.loss = SimpleRetrievalLoss()
  def compute_loss(self, features, training=False):
    movie_embeddings = self.movie_model(features[0])
    user_embeddings = self.user_model(features[1])
    return self.loss(movie_embeddings, user_embeddings)

class SimpleRetrievalLoss:
  def __init__(self, metrics=None):
    self.metrics = metrics or []
  def __call__(self, user_embeddings, candidate_embeddings):
    normalize = partial(tf.math.l2_normalize, axis=1)  # from functools import partial
    labels = tf.eye(batch_size := tf.shape(user_embeddings)[0])
    logits = tf.matmul(
        normalize(user_embeddings), normalize(candidate_embeddings), transpose_b=True)
    loss = tf.reduce_mean(
        tf.nn.softmax_cross_entropy_with_logits(labels=labels, logits=logits))
    for metric in self.metrics:
      metric.update_state(labels, logits)
    return loss

class SimpleEmbedding(tf.keras.Model):
  def __init__(self, vocabulary):
    super().__init__()
    self.embedding = tf.keras.Sequential([
        tf.keras.layers.StringLookup(vocabulary=vocabulary, mask_token=None),
        tf.keras.layers.Embedding(input_dim=len(vocabulary)+1, output_dim=32)
    ])
  def call(self, id):
    return self.embedding(id)

# LR (PT=1/300, FT=1/30,000), decay (S=1/100, M=1/1000, L=1/10000)
model = SimpleRetrieval(movie_ids, user_ids)
model.compile(optimizer=tf.keras.optimizers.AdamW(1/300, 1/1000))

train_dataset = tf.data.Dataset.from_tensor_slices(
  ({"movie_id": movie_ids_data, "user_id": user_ids_data}, labels))
train_dataset = train_dataset.batch(32)
model.fit(train_dataset, epochs=3)
```