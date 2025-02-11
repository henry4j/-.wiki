[Data Scientist Interview Guide](https://datalemur.com/blog/microsoft-data-science-interview), [100 Qs](https://g.co/gemini/share/21cc11aef09b) for Frequentist and Bayesian

---

Think of cross-entropy as the "cost" of the model's mistakes, and perplexity as the "effective number of choices" the model is struggling with. perplexity := 2<sup>**cross-entropy**</sup>; cross-entropy: **-Σ y<sub>i</sub>log(p<sub>i</sub>)** 
* If perplexity is 2, the model is as confused as if it were choosing between 2 equally likely options.
* If perplexity is 1, the model is perfectly confident and always correct.

---

* Model debugging process? missing values, outliers, scaling, encoding, embedding, feature importance, learning curve, cross-validation, wins & losses.
  * Missing values: reasonable default, delete rows/columns, impute (statistical measure, machine-learned measure), add presence flags. 
* Feature selection process? PCA, t-SNE, [partial dependency](https://scikit-learn.org/stable/modules/partial_dependence.html), L1/L2 regularization, XGBoost (feature importance; insensitive to scale; less sensitive to multicollinearity).
* rule of thumb: a vocabulary of 2**32 videos requires an embedding of 256 floats (=`min(8, 4th root of 2**32)`).
* You design an experiment to go beyond correlation, and establish causation, i.e., conclude that >0.05 p value suggests a higher engagement - 
  * Casual inference process determines cause-and-effect relationship between variables beyond mere correlation.
  * For stable learning and improved interpretability, you can combine features with multicollinearity; try weighted mean, sum, ratio, or PCA.
* CLT states that the distribution of sample means approximates a normal distribution as the sample size increases. This theorem enables parametric tests (t-tests, ANOVA, linear regression) and inferential statistics (confidence intervals, sample means).
  * Figure out the reasonable sample size (cost) to aim for statistical power of 80% of correctly rejecting the H0 (null hypothesis).  
  * Write Chi-squared test (non-parametric, predictor & outcome both categorical), see if age (18-25, 26-40, 41+) influences brand preference.
  * Non-parametric models, such as K-nearest neighbors (K-NN), decision trees, and kernel density estimation (KDE), do not rely on predefined distribution parameters.

```python
standard_error = sample_std / sqrt(n)
critical_value = t_value if n < 30 else z_value
em = error_margin = critical_value * standard_error
confidence_interval = (sample_mean - em, sample_mean + em)
```

* p-value of 5% -- there is a 5% probability of observing data as extreme or more extreme than the current results, assuming the null hypothesis (the default assumption) is true.
* Common distributions: normal (contiguous height, or weight), binomial (counting events, coin tosses, or defects in a produce batch), poisson (counting events over time, e.g, visitor's arrivals at a store, or a website).
* Type 1 error (false positive) implies acting on a false effect. Type 2 error (false negative) implies missing a real effect.
* You need to balance bias-variance (two common sources of errors) between overfitting complex models (high variance, low bias) and under-fitting simple models -- get more examples, regularize further, dropouts in nn, or get more relevant features (moderate bias and variance).
  * L1 regularization creates a sparse model where some weights become zero. L2 regularization shrinks weights to small values. 
* Bagging (bootstrap aggregating) reduces overfitting (high variance) by averaging predictions from multiple models trained on different data subsets. Boosting reduces underfitting (high bias) by sequentially training models that focus on correcting the errors of previous models.
  * In short: Bagging = parallel training, reduces variance. Boosting = sequential training, reduces bias.
  * Random forest (a kind of bagging) trains decision trees, each tree using a subset of examples and a subset of features.
* Cross validation (k-fold, leave-one-out, reliable model quality estimate on unseen data): train a model using k-1 parts out of k equal parts and test against the remaining part, and then average k results for a more reliable model quality estimate.
* XGBoost uses gradient-based optimization to learn residuals from previous models, that CART produces -- CART finds splits that minimize the entropy (0: perfect purity; all data points in one class).
  * eXtreme: optimizations (aggressive pruning with DFS), and enhancements (impute missing values for maximum loss reduction).
* Given imbalanced data, I use resampling (over-, under-sampling), class weights, SMOTE (synthetic data), augmentation, metrics such as F1, PR, and [AUC (area under ROC)](https://developers.google.com/machine-learning/crash-course/classification/roc-and-auc).
* GD (non-adaptive gradient descent), or **AdamW (adaptive moment estimation with decoupled weight decay, exponentially weighted moving average)** for faster, more stable convergence. This method leverages gradient descent to adjust model weights in a direction that minimizes the loss function effectively.
  * x-entropy (0: perfect alignment between true & predicted distributions), not entropy (0: perfect purity; all data points in 1 class).
* Model optimization ideas
  * Pruning -- Remove least important weights (connections).
  * Low-rank decomposition: Approximate a weight matrix with smaller matrices.
  * Knowledge distillation: Train a smaller student model to mimic a larger teacher model.
  * Quantization: Converts weights and activation to 8-bit integers.
* data cleaning tasks: typos, dates, currency, dedupe, rescale, handling (outliers, missing values). Some algorithms (XGBoost) handle missing values in a way that optimizes the objective function (=loss function + regularization term).
* [Star schema](https://learn.microsoft.com/en-us/power-bi/guidance/star-schema): a mature modeling approach for data that classifies a table as either a dimension or a fact
  * dimensions (dd_channel), facts (agg_lifetime_activity_date_bits, s_agg_daily_channel_rention_cohort_pii).
* PCA selects the top k principal components (eigenvectors), that capture a significant portion of the total variance (e.g., 90% or 95%).
  * PCA tries to give you a map of a continent, showing the relative positions of countries. t-SNE tries to show you the layout of cities within each country, but the relative positions of the countries on the continent might be completely distorted.
  * LDA for classification finds a way to project data into a lower-dimensional space, that maximizes the ratio of separation between classes to spread within each class.
* Success, engagement, SAT, dSAT metrics (product usage logs, and surveys): DAU/MAU, new and returning users, session duration, feature usages.
* Naive Bayes: a family of probabilistic classifiers, fast, effective on high-dimensional data (e.g., a text with 100,000 unique words or features), and surprisingly robust to its **"naive" independence assumption**, particularly with large datasets.
* TF-IDF usecases: information retrieval, text classification, keyword extraction, document similarity, summarization.

```python
df = reduce(lambda df, d: df.update(set(d)) or df, corpus, Counter())
idf = {term: log(len(corpus) / count) for term, count in df.items()}
```