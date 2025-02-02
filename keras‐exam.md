Reference: [Deep Retrieval on Spotify](https://cloud.google.com/blog/products/ai-machine-learning/scaling-deep-retrieval-tensorflow-two-towers-architecture) | [Spotify MPD 2 tower on github](https://github.com/jswortz/spotify_mpd_two_tower) | [metrics/factorized_top_k.py](https://github.com/tensorflow/recommenders/blob/main/tensorflow_recommenders/metrics/factorized_top_k.py) | [tasks/retrieval.py](https://github.com/tensorflow/recommenders/blob/main/tensorflow_recommenders/tasks/retrieval.py) | [TFRS basic retrieval](https://www.tensorflow.org/recommenders/examples/basic_retrieval)

* https://www.tensorflow.org/guide/keras/functional_api#manipulate_complex_graph_topologies
* BinaryCrossentropy, CategoricalCrossentropy (y_true: one-hot), SparseCategoricalCrossentropy (y_true: integer), Accuracy, BinaryAccuracy, CategoricalAccuracy

```python
import keras
import numpy as np
import pandas as pd
import random
import tensorflow as tf
from keras import layers

def custom_loss_fn(y_true, y_pred):
  movie_embeddings, user_embeddings = tf.unstack(y_pred, axis=1)
  logits = tf.matmul(user_embeddings, movie_embeddings, transpose_b=True)
  labels = tf.eye(batch_size := tf.shape(user_embeddings)[0])
  return tf.reduce_mean(tf.nn.softmax_cross_entropy_with_logits(labels, logits))

def embedding_layer(vocabulary, out_dim=32):
  return tf.keras.Sequential([
      layers.StringLookup(vocabulary=vocabulary),
      layers.Embedding(input_dim=len(vocabulary)+1, output_dim=out_dim),
      layers.UnitNormalization(),
  ])

EXAMPLES = 10_000
movies = [f"movie{i}" for i in np.random.randint(10_000, size=EXAMPLES)]
users = [f"user{j}" for j in np.random.randint(3_000, size=EXAMPLES)]
df = pd.DataFrame({"movie_id": movies, "user_id": users})
ds = tf.data.Dataset.from_tensor_slices(
    (df.movie_id.values.tolist(), df.user_id.values.tolist())).batch(7).cache()

movie_model = embedding_layer(movie_ids := df.movie_id.unique())
user_model = embedding_layer(user_ids := df.user_id.unique())
movie_input = keras.Input(shape=(), dtype=tf.string)
user_input = keras.Input(shape=(), dtype=tf.string)
movie_embeddings = movie_model(movie_input)
user_embeddings = user_model(user_input)
stacked = layers.Concatenate(axis=-2)([
    layers.Reshape((1, 32))(movie_embeddings),
    layers.Reshape((1, 32))(user_embeddings)
])
model = keras.Model(inputs=[movie_input, user_input], outputs=[stacked])

adamw = keras.optimizers.AdamW(learning_rate=1/300, weight_decay=1/1000)
model.compile(optimizer=adamw, loss=custom_loss_fn)
model.fit(ds.map(lambda x, y: ((x, y), np.nan)), epochs=3)
```

---

https://www.tensorflow.org/guide/keras/preprocessing_layers

* layers.TextVectorization, layers.Normalization, layers.Discretization
* **layers.StringLookup(vocabulary=vocabulary)**
* layers.StringLookup(output_mode="one_hot")(gender)
* layers.IntegerLookup(output_mode="one_hot")(children_count)
* layers.CategoryEncoding(num_tokens=32, output_mode="multi_hot")(hasher(zip_code))
* **layers.LSTM(32)**(**layers.Embedding**(input_dim=**text_vectorizer.vocabulary_size()**, output_dim=32)(description))
* **keras.utils.to_categorical** to one-hot encode your target labels for multi-class classification.

---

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
