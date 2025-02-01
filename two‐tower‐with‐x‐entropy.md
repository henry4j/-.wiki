```python
import tensorflow as tf
from functools import partial

class SimpleRetrieval(tf.keras.Model):
    def __init__(self, movie_ids, user_ids):
        super().__init__()
        self.movie_model = SimpleEmbedding(movie_ids)
        self.user_model = SimpleEmbedding(user_ids)
        self.loss = SimpleRetrievalLoss()

    def compute_loss(self, features, training=False):
        movie_embeddings = self.movie_model(features["movie_id"]) # Access with dictionary key
        user_embeddings = self.user_model(features["user_id"])  # Access with dictionary key
        return self.loss(user_embeddings, movie_embeddings) # Correct order: user, candidate

class SimpleRetrievalLoss:
    def __init__(self, metrics=None):
        self.metrics = metrics or []

    def __call__(self, user_embeddings, candidate_embeddings):
        normalize = partial(tf.math.l2_normalize, axis=1)
        batch_size = tf.shape(user_embeddings)[0] # Calculate batch size here
        labels = tf.eye(batch_size) # Use calculated batch size
        logits = tf.matmul(
            normalize(user_embeddings), normalize(candidate_embeddings), transpose_b=True)
        loss = tf.reduce_mean(
            tf.nn.softmax_cross_entropy_with_logits(labels=labels, logits=logits))
        for metric in self.metrics:
            metric.update_state(labels, probabilities := tf.nn.softmax(logits))
        return loss

class SimpleEmbedding(tf.keras.Model):
    def __init__(self, vocabulary):
        super().__init__()
        self.embedding = tf.keras.Sequential([
            tf.keras.layers.StringLookup(vocabulary=vocabulary, mask_token=None),
            tf.keras.layers.Embedding(input_dim=len(vocabulary) + 1, output_dim=32)
        ])

    def call(self, id):
        return self.embedding(id)

# Examples
movie_ids = ["movie1", "movie2", "movie3"]
user_ids = ["user1", "user2", "user3"]
movie_ids_data = ["movie1", "movie2", "movie3", "movie1"]
user_ids_data = ["user1", "user2", "user1", "user2"]
labels = tf.keras.utils.to_categorical([0, 1, 0, 1], num_classes=2)

# LR (PT=1/300, FT=1/30,000), decay (S=1/100, M=1/1000, L=1/10000)
model = SimpleRetrieval(movie_ids, user_ids)
adamw = tf.keras.optimizers.AdamW(learning_rate=1/300, weight_decay=1/1000)
metrics = [tf.keras.metrics.CategoricalAccuracy()]
model.compile(optimizer=adamw, metrics=metrics)
train_dataset = tf.data.Dataset.from_tensor_slices(
  {"movie_id": movie_ids_data, "user_id": user_ids_data}, labels)
train_dataset = train_dataset.batch(32) # Batch size should be defined
model.fit(train_dataset, epochs=3)
```