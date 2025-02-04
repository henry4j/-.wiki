Resource: [Colab](https://t.ly/rRlX0), [Deep Retrieval on Spotify](https://cloud.google.com/blog/products/ai-machine-learning/scaling-deep-retrieval-tensorflow-two-towers-architecture) | [Spotify towers on github](https://github.com/jswortz/spotify_mpd_two_tower) | [factorized_top_k.py](https://github.com/tensorflow/recommenders/blob/main/tensorflow_recommenders/metrics/factorized_top_k.py) | [retrieval.py](https://github.com/tensorflow/recommenders/blob/main/tensorflow_recommenders/tasks/retrieval.py) | [TFRS basic retrieval](https://www.tensorflow.org/recommenders/examples/basic_retrieval)

* https://www.tensorflow.org/guide/keras/functional_api#manipulate_complex_graph_topologies
* BinaryCrossentropy, CategoricalCrossentropy (1-hot), SparseCategoricalCrossentropy (y_true: integer), Accuracy, BinaryAccuracy, CategoricalAccuracy

```python
# @title Put Together Two Towers
import keras as k
import keras.layers as kl
import tensorflow as tf

MODEL_DIM = 9  # -- @param {type:"raw"}

def custom_loss_fn(_unused_y_true, y_pred):  # in-batch implicit negatives.
  item_user_embeddings = tf.unstack(y_pred, axis=1)
  logits = tf.matmul(*item_user_embeddings, transpose_b=True)
  labels = tf.eye(batch_size := tf.shape(y_pred)[0])
  return tf.reduce_mean(tf.nn.softmax_cross_entropy_with_logits(labels, logits))

def embedding_layer(vocabulary, out_dim):
  return k.Sequential([
      kl.StringLookup(vocabulary=vocabulary),
      kl.Embedding(input_dim=len(vocabulary)+1, output_dim=out_dim),
  ])

def feedforward(x, *layer_dims):
  for d in layer_dims[:-1]:
    x = kl.Dense(d, activation="relu")(x)
  return kl.Dense(layer_dims[-1])(x)

ds = tf.data.Dataset.from_tensor_slices((
    df.item_id.values.tolist(), df.user_id.values.tolist(),  #
    df.gender_id.values.tolist(), df.age.values.tolist(),
    df.title.values.tolist())).batch(7).cache()

item_id = embedding_layer(item_ids := df.item_id.unique(), MODEL_DIM)
user_id = embedding_layer(user_ids := df.user_id.unique(), MODEL_DIM)
text_vectorizer = kl.TextVectorization(output_mode="int")
text_vectorizer.adapt(text_split)
gender_id = kl.IntegerLookup(output_mode="one_hot", num_oov_indices=0)
gender_id.adapt(genders)
age_bucket = kl.Discretization(bin_boundaries=[0, 18, 31, 53])

item_input = k.Input(shape=(), dtype=tf.string)
user_input = k.Input(shape=(), dtype=tf.string)
gender_input = k.Input(shape=(), dtype=tf.int16)
age_input = k.Input(shape=(), dtype=tf.int16)
title_input = k.Input(shape=(None,), dtype=tf.int64)

vocab_size = text_vectorizer.vocabulary_size()
m_title = kl.Embedding(input_dim=vocab_size, output_dim=7)(title_input)
m_title = kl.GlobalAveragePooling1D()(m_title)  # not Dense(1)(GRU(7)(x))?
m_item_id = item_id(item_input)
m_item = feedforward(kl.Concatenate()([m_item_id, m_title]), 48, 24, MODEL_DIM)

m_gender = gender_id(gender_input)
m_age = age_bucket(age_input)
m_user_id = user_id(user_input)
m_user = kl.Concatenate()([m_user_id, m_gender, kl.Reshape([1])(m_age)])
m_user = feedforward(m_user, 48, 24, MODEL_DIM)
m_towers = kl.Concatenate(axis=-2)([
    kl.Reshape([1, MODEL_DIM])(kl.UnitNormalization()(m_item)),
    kl.Reshape([1, MODEL_DIM])(kl.UnitNormalization()(m_user))
])
model = k.Model(
    inputs=[item_input, user_input, gender_input, age_input, title_input],
    outputs=[m_towers])

adamw = k.optimizers.AdamW(learning_rate=1 / 300, weight_decay=1 / 1000)
model.compile(optimizer=adamw, loss=custom_loss_fn)
model.fit(ds.map(lambda *x: ((*x[:-1], text_vectorizer(x[-1])), np.nan)), epochs=2)
```

```python
# @title Put together examples
import pandas as pd
import numpy as np
import random

EXAMPLES = 10_000
items = [f"item{i}" for i in np.random.randint(10_000, size=EXAMPLES)]
users = [f"user{j}" for j in np.random.randint(3_000, size=EXAMPLES)]
genders = np.random.randint(3, size=EXAMPLES, dtype=np.int16)
ages = np.random.randint(100, size=EXAMPLES, dtype=np.int16)
text_split = "the quick brown fox jumps over the lazy dog".split(" ")
titles = [
    " ".join(random.choices(text_split, k=random.randint(3, 10)))
    for _ in range(EXAMPLES)
]
df = pd.DataFrame({
    "item_id": items,
    "user_id": users,
    "title": titles,
    "gender_id": genders,
    "age": ages,
})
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
model_9_class_softmax = k.Sequential([model_base, kl.Dense(9, activation="softmax")])
model_2_class_softmax = k.Sequential([model_base, kl.Dense(2, activation="softmax")])
model_2_class_softmax.compile(loss="categorical_crossentropy", metrics=["accuracy"])
#
model_2_class_sigmoid = k.Sequential([model_base, kl.Dense(1, activation="sigmoid")])
model_2_class_sigmoid.compile(loss="binary_crossentropy", metrics=["accuracy"])
```

---

YouTube has had watch-time (WT) estimating log loss. Positive impressions (clicks) are WT-weighted, and negative impressions are unit-weighted. The odds are SUM(watch time) / non-clicks. In simpler terms, E(WT) / p(non-click), when both the dividend and divisor are divided by the number of impressions. The odds (=np.exp(logit)) estimates the expected WT, since p(non-click) is close to 100%.

```python
logistic = lambda logits: 1 / (1 + np.exp(-logits))  # get a prob. from a logit.
logit = lambda probs: np.log((p := np.clip(probs, 1e-9, 1-1e-9)) / (1-p))

@keras.saving.register_keras_serializable()
class WatchTimeLogisticHead(keras.layers.Layer):  # Copyright lee1premium@
  def __init__(self, name=None):
    super().__init__(name=name)
    self.loss_fn = keras.losses.BinaryCrossentropy(from_logits=True)

  def call(self, targets, logits, watch_times=None):
    loss = self.loss_fn(targets, logits, np.maximum(watch_times, 1))
    self.add_loss(loss)
    odds = lambda logits: np.exp(np.clip(logits, -709, 709))
    return odds(logits)  # E(watch time), not tf.nn.softmax(logits).

def log_loss(y_true, y_pred):
  y_pred = np.clip(y_pred, 1e-15, 1-1e-15)
  return -np.mean(y_true * np.log(y_pred) + (1-y_true) * np.log(1-y_pred))
```

```python
def sampled_softmax_loss(y_true, y_pred):
  loss = tf.nn.sampled_softmax_loss(
      weights,
      biases,
      labels=tf.reshape(y_true, [-1, 1]),
      inputs=y_pred,
      num_sampled=1_000,
      num_classes=1_500_000)
  return tf.reduce_mean(loss)
```