* https://eng.snap.com/machine-learning-snap-ad-ranking
* https://medium.com/pinterest-engineering/advancements-in-embedding-based-retrieval-at-pinterest-homefeed-d7d7971a409e
  * PInterest has DCN (deep feature-crossing network) in serial and parallel ways.
  * Pinterest builds its Pin vocabulary by a time-decayed sum of user engagements.
  * Pinterest leverages multiple embeddings from clusters of a user's historical interactions, each cluster representing a distinct intent.
* https://medium.com/pinterest-engineering/establishing-a-large-scale-learned-retrieval-system-at-pinterest-eb0eaf7b92c5
  * Pinterest uses a two-tower model for item retrieval, framing the problem as extreme multi-class classification and employing sampled softmax for efficient training.  This system optimizes user engagement by learning user and item embeddings, addressing the computational challenges of a massive item corpus.
---