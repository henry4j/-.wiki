* [Distilled AI](https://aman.ai/primers/ai/), [Transformer](https://aman.ai/primers/ai/transformers/), [Encoder-Decoder Models](https://aman.ai/primers/ai/encoder-vs-decoder-models/)

---

* [GPT in 60 Lines of NumPy](https://jaykmody.com/blog/gpt-from-scratch)

---

* [Large-Scale Pretraining with Transformers](https://d2l.ai/chapter_attention-mechanisms-and-transformers/large-pretraining-transformers.html)
  * BERT has a bidirectional self-attention.
  * GPT has a unidirectional self-attention (causal, masked SA).

| Model         | Parameters | Bytes (FP32) |
| ------------- | ----------:| ------------:|
| BERT-Base     | 110M       | ~440 MB      |
| BERT-Large    | 340M       | ~1.36 GB     |
| DistilBERT    | 66M        | ~264 MB      |
| RoBERTa-Base  | 125M       | ~500 MB      |
| RoBERTa-Large | 355M       | ~1.42 GB     |
| ALBERT-Base   | 12M        | ~48 MB       |
| ALBERT-Large  | 18M        | ~72 MB       |

---

* https://g.co/gemini/share/a5136bba5351
* https://amatria.in/blog/transformer-models-an-introduction-and-catalog-2d1e9039f376/
* https://www.marktechpost.com/2023/01/24/what-are-transformers-concept-and-applications-explained/
* https://jalammar.github.io/illustrated-transformer/

---

* https://datasciencedojo.com/blog/transformer-models-types-their-uses/
* https://vitalflux.com/transformer-architecture-types-explained-with-examples/

Transformer | Usecase
--- | ---
Encoder-only | encode input sequence for classification and analysis tasks, e.g., extractive question answering.
Decoder-only | generate text iteratively using self-attention, e.g., extractive summarization
Encoder-decoder | convert input sequences to meaningful output sequences, e.g., abstractive summarization, generative question answering

* [How BERT constructs state-of-the-art embeddings](https://towardsdatascience.com/bert-3d1bf880386a/)