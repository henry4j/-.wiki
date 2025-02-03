Resource: [Colab](https://t.ly/rRlX0), [Deep Retrieval on Spotify](https://cloud.google.com/blog/products/ai-machine-learning/scaling-deep-retrieval-tensorflow-two-towers-architecture) | [Spotify towers on github](https://github.com/jswortz/spotify_mpd_two_tower) | [factorized_top_k.py](https://github.com/tensorflow/recommenders/blob/main/tensorflow_recommenders/metrics/factorized_top_k.py) | [retrieval.py](https://github.com/tensorflow/recommenders/blob/main/tensorflow_recommenders/tasks/retrieval.py) | [TFRS basic retrieval](https://www.tensorflow.org/recommenders/examples/basic_retrieval)

* https://www.tensorflow.org/guide/keras/functional_api#manipulate_complex_graph_topologies
* BinaryCrossentropy, CategoricalCrossentropy (1-hot), SparseCategoricalCrossentropy (y_true: integer), Accuracy, BinaryAccuracy, CategoricalAccuracy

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

def embedding_layer(vocabulary, out_dim):
  return tf.keras.Sequential([
      layers.StringLookup(vocabulary=vocabulary),
      layers.Embedding(input_dim=len(vocabulary)+1, output_dim=out_dim),
      layers.UnitNormalization(),
  ])

def feedforward(x, *layer_dims):
  for d in layer_dims[:-1]:
    x = layers.Dense(d, activation="relu")(x)
  return layers.Dense(layer_dims[-1])(x)

MODEL_DIM = 11
EXAMPLES = 10_000
movies = [f"movie{i}" for i in np.random.randint(10_000, size=EXAMPLES)]
users = [f"user{j}" for j in np.random.randint(3_000, size=EXAMPLES)]
genders = np.random.randint(3, size=EXAMPLES, dtype=np.int16)
ages = np.random.randint(100, size=EXAMPLES, dtype=np.int16)
text_split = "the quick brown fox jumps over the lazy dog".split(" ")
titles = [
    " ".join(random.choices(text_split, k=random.randint(3, 10)))
    for _ in range(EXAMPLES)
]

df = pd.DataFrame({
    "movie_id": movies,
    "user_id": users,
    "gender_id": genders,
    "age": ages,
    "title": titles
})
ds = tf.data.Dataset.from_tensor_slices((
    df.movie_id.values.tolist(), df.user_id.values.tolist(),  #
    df.gender_id.values.tolist(), df.age.values.tolist(),
    df.title.values.tolist())).batch(7).cache()

movie_id = embedding_layer(movie_ids := df.movie_id.unique(), MODEL_DIM)
user_id = embedding_layer(user_ids := df.user_id.unique(), MODEL_DIM)
text_vectorizer = layers.TextVectorization(output_mode="int")
text_vectorizer.adapt(text_split)
gender_id = layers.IntegerLookup(output_mode="one_hot", num_oov_indices=0)
gender_id.adapt(genders)
age_bucket = layers.Discretization(bin_boundaries=[0, 20, 40, 55])

movie_input = keras.Input(shape=(), dtype=tf.string)
user_input = keras.Input(shape=(), dtype=tf.string)
gender_input = keras.Input(shape=(), dtype=tf.int16)
age_input = keras.Input(shape=(), dtype=tf.int16)
title_input = keras.Input(shape=(None,), dtype=tf.int64)

vocab_size = text_vectorizer.vocabulary_size()
m_title = layers.Embedding(input_dim=vocab_size, output_dim=7)(title_input)
m_title = layers.GlobalAveragePooling1D()(m_title)  # layers.Dense(1)(layers.GRU(7)(x))?
m_model = movie_id(movie_input)
m_model = feedforward(layers.Concatenate()([m_model, m_title]), 48, 24, MODEL_DIM)

m_gender = gender_id(gender_input)
m_age = age_bucket(age_input)
m_user = user_id(user_input)
m_user = layers.Concatenate()([m_user, m_gender, layers.Reshape([1])(m_age)])
m_user = feedforward(m_user, 48, 24, MODEL_DIM)
stacked = layers.Concatenate(axis=-2)(
    [layers.Reshape([1, MODEL_DIM])(m_model),
     layers.Reshape([1, MODEL_DIM])(m_user)])
model = keras.Model(
    inputs=[movie_input, user_input, gender_input, age_input, title_input],
    outputs=[stacked])

adamw = keras.optimizers.AdamW(learning_rate=1 / 300, weight_decay=1 / 1000)
model.compile(optimizer=adamw, loss=custom_loss_fn)
model.fit(ds.map(lambda *x: ((*x[:-1], text_vectorizer(x[-1])), np.nan)), epochs=2)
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

* Precision(threshold=0.95), PrecisionAtRecall(recall=0.95)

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
