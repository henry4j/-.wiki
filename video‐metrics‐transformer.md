* https://is.gd/HujJ69
* https://cameronrwolfe.substack.com/p/decoder-only-transformers-the-workhorse

> give graphviz output (bottom to top; not left to right); give a transformer architecture diagram of ML model architecture that predicts a video's view count given 60 previous video's view counts. it uses a decoding with 1 time step for the newly uploaded video. do not give a 3D diagram. it must be 2D diagram.

```python
attention_num_layers=2,
attention_num_heads=2,
attention_key_dim=8,
attention_inner_dim=256,
num_dense_hidden_layers=2,
dense_layer_num_units=512,
#
learning_rate=0.036,
batch_size=64,
```