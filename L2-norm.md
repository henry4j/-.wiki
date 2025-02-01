```python
class SimpleRetrievalTask:
  def __init__(self, metrics=None):
    self.metrics = metrics or []

  def __call__(self, query_embeddings, candidate_embeddings):
    query_embeddings = tf.math.l2_normalize(query_embeddings, axis=1)
    candidate_embeddings = tf.math.l2_normalize(candidate_embeddings, axis=1)
    scores = tf.matmul(query_embeddings, candidate_embeddings, transpose_b=True)
    batch_size = tf.shape(query_embeddings)[0]
    labels = tf.eye(batch_size)
    loss = tf.reduce_mean(
        tf.nn.softmax_cross_entropy_with_logits(labels=labels, logits=scores))
    for metric in self.metrics:
      metric.update_state(labels, scores)
    return loss```