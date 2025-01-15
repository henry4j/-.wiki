* 2022/11 [Building Airbnb Categories with ML and Human-in-the-Loop](https://medium.com/airbnb-engineering/building-airbnb-categories-with-ml-and-human-in-the-loop-e97988e70ebb)
* 2023/01 [Learning to Rank Diversely](https://medium.com/airbnb-engineering/learning-to-rank-diversely-add6b1929621), 2020/03 [Managing Diversity in Airbnb Search](https://arxiv.org/pdf/2004.02621)
  * Target distance and price diversity distributions. Also learn dissimilarity measures from pairs (unselected top, a selection) from search page impressions.
* 2019/02 [Machine Learning-Powered Search Ranking of Airbnb Experiences](https://medium.com/airbnb-engineering/machine-learning-powered-search-ranking-of-airbnb-experiences-110b4b1a0789)
* 2018/10 [Applying Deep Learning To Airbnb Search](https://arxiv.org/pdf/1810.09591)
  * 2-1. Dense(32, activation="relu", input_shape=...)
  * 2-2. Lambdarank NN, basically, [tfr.keras.losses.PairwiseHingeLoss](https://www.tensorflow.org/ranking/api_docs/python/tfr/keras/losses/PairwiseHingeLoss)
  * 2-3. NN out of {indices of leaf nodes from decision trees from GBDTs, factorization machine}.
  * 2-4. Deep NN: {195 features, 127 fully connected ReLUs, 83 fully connected ReLUs}.
    * Rental property attributes, price (base, smart), sims to booked and viewed properties.