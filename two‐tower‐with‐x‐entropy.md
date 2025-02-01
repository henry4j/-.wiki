

```python
class SimpleRetrieval:
  def __init__(self, metrics=None):
    self.metrics = metrics or []
  def __call__(self, user_embeddings, candidate_embeddings):
    normalize = partial(tf.math.l2_normalize, axis=1)  # from functools import partial
    labels = tf.eye(batch_size := tf.shape(query_embeddings)[0])
    logits = tf.matmul(normalize(user_embeddings), normalize(candidate_embeddings), transpose_b=True)
    loss = tf.reduce_mean(
        tf.nn.softmax_cross_entropy_with_logits(labels=labels, logits=logits))
    for metric in self.metrics:
      metric.update_state(labels, logits)
    return loss
```

```python
class SimpleEmbedding(tf.keras.Model):
  def __init__(self, vocabulary):
    super().__init__()
    self.embedding = tf.keras.Sequential([
        tf.keras.layers.StringLookup(vocabulary=vocabulary, mask_token=None),
        tf.keras.layers.Embedding(input_dim=len(vocabulary)+1, output_dim=32)
    ])
  def call(self, id):
    return self.embedding(id)
```