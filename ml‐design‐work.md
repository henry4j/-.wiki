[How to answer ML system design](https://towardsdatascience.com/how-to-answer-any-machine-learning-system-design-interview-question-a98656bb7ff0), [Visual search](https://bytebytego.com/courses/machine-learning-system-design-interview/visual-search-system)

---

Q: Do you see any crucial features, pieces, edge cases, that I might be missing?

* Clarify requirements
  * AB experience booking
* Frame problem as an ML task
  * binary classification, weighted logit (booking value), ...
* Identify data sources and their availability
  * logs, imbalance, sythethize, SMOTE (sync, mino, over-sampl, tech).
* Model development
  * GBDT, PD, DNN
* Serve predictions
  * TF serving
* Observability
* Future revisions

---

* Clarifying: Retrieve images similar to the query image; no video, no text, no metadata, no hashtags, no p13n. Candidate: 100b images. You may collect user interactions.
* Framing as a ranking problem -- Embedding, i.e., cross-modal, semantics-, similarity-preserving representation.
* Data sources and availability -- abundant implicit user-image interactions {type of impression | click, position at}.
  * Preprocess operations: resize, color mode, rescale (normalize, standardize) 
* Select and train models: ResNet, ViT, ..., loss (point-wise, pair-wise, list-wise).
  * Constructing datasets: Human-labeled, User-interactions, Synthesize/Augment, ...
  * Choosing loss functions: softmax, cross-entropy, ...
  * Offline eval: Recall@k, Precision@k, MAP (mean avg precision), nDCG, ...
  * Online eval: ctr, engagement (duration), ...
* Serving: ScanNN (approx nearest neighbors index) + re-rank (diversify).
* Observability & future revisions.

---

* Recommendations https://theaisummer.com/recommendation-systems/
 
---

* https://bytebytego.com/courses/machine-learning-system-design-interview/visual-search-system
* Faciltate generalization by normalizations such as standardization, or log1p.
  * log1p(latitude offset) & log1p(longitude offset) make smooth distributions.
  * occupancy rate is better understood, when you discovered median stay duration.
  * Weight matrix W in [deep, cross network (DCN)](https://www.tensorflow.org/recommenders/examples/dcn) efficiently discovers important feature crosses (2nd or 3rd order).
  * Embedding: cross-modal, semantic & similarity understanding, and adv. feature engineering.
  * Encode a high-dimensionality categorical feature from a listing location to represent a neighborhood.

---

---

* property value: fair, good, great deals.
* property view duration and engagement
  * duration (m: minutes): 1/4m, 1m, 3m, 10m
  * engagement none 0, poor 1, fair 2, good 3, great 4, perfect 5
    * interactions
    * how many photos seen.
* related models:
  * host's accepting a request
  * a guest's 5 star ratings.

---

* Retrieval stage https://www.tensorflow.org/recommenders/examples/basic_retrieval
  * `query_model, candidate_model = Sequential([StringLookup(...), Embedding(n_queries, n_dims), …`
     * [tfrs Retrievel task loss](https://www.tensorflow.org/recommenders/api_docs/python/tfrs/tasks/Retrieval) maximizes the affinity of these query, candidate pairs, while minimizing other pairs. 
  * retrieval_model = model_w_gradient_step(q_model, c_model)  # top-k retrieval metrics & loss (retrieval task).
  * approx_index, brutal_index = [e.index_from_dataset(...) for e in [ScaNN(query_model), BruteForce(q_model)])
* Ranking stage https://www.tensorflow.org/recommenders/examples/basic_ranking
  * ranking_model = model_w_dense_layers_on_non_trainable_embedding_models  # loss (RMSE on ratings).
* Sequence retrieval model https://www.tensorflow.org/recommenders/examples/sequential_retrieval
```
query_model = tf.keras.Sequential([
    tf.keras.layers.StringLookup(vocabulary=unique_movie_ids, mask_token=None),
    tf.keras.layers.Embedding(len(unique_movie_ids), embedding_dimension), 
    tf.keras.layers.GRU(embedding_dimension),
])
```
* Deep retrieval model([128, 64, 32]) https://www.tensorflow.org/recommenders/examples/deep_recommenders
* https://www.tensorflow.org/recommenders/examples/listwise_ranking
ListMLELambdaWeight(rank_discount_fn=log2_inverse) given list of scores for n pairs (query, candidate).
---

* Launched YouTube video metrics prediction ML pipelines (RNN & attention; loss: weighted MAE).
    * to select popular videos for expensive transcoding; to boost-rank newsy/perishable videos.
* Launched Tv film purchase probability ML pipeline using D.Belief & TFX (loss: x-entropy).
    * Maximize paid-content sales given an impression budget on YouTube home and promos.
* Launched Tv film recommendations ML pipelines on movies.youtube.com (loss: listMLE).
    * Same recs, but to maximize paid-content sales – YouTube recommendations on DNN.

---

* Deep Neural Networks for YouTube Recommendations http://research.google.com/pubs/archive/45530.pdf

---

* For monitoring over system metrics: Prometheus +Grafana +PagerDuty https://youtu.be/BTjxUS_PylA?t=267
* For realtime monitoring, use Flink keeps detailed logs for critical operations, while sampling routine events.
  * Use OpenTelemetry to identify performance & scaling bottlenecks across components.
* For [data pipelines](https://youtu.be/kGT4PcTEPP8), use Spark to ingest (data load, message queue), store, compute, and consume.

---

ML system design resource
* https://github.com/alirezadir/Machine-Learning-Interviews/blob/main/src/MLSD/ml-system-design.md
* https://www.trybackprop.com/blog/ml_system_design_interview
* https://www.trybackprop.com/blog/system_design_interview
* https://ckaestne.medium.com/architectural-components-in-ml-enabled-systems-78cf76b29a92
* https://eugeneyan.com/writing/system-design-for-discovery/
* https://medium.com/double-pointer/system-design-interview-recommendation-system-design-as-used-by-youtube-netflix-etc-c457aaec3ab
* https://uqcodewall.com/?page_id=3189
* https://github.com/khangich/machine-learning-interview/blob/master/appliedml.md#AirBnb
* https://getsdeready.com/top-airbnb-system-design-interview-questions-and-insights/
* Partial dependency (PD), SK-learn [PartialDependenceDisplay.from_estimator](https://scikit-learn.org/stable/modules/partial_dependence.html), marginalizing over all other input features.
* t-SNE (t-SNE)