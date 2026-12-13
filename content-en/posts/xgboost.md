---
title: "XGBoost: An Old Algorithm's Engineering Victory"
description: "It invented no new statistical idea, yet a decomposable objective, second-order-weighted split points and feature-level parallelism rebuilt a teenager-aged gradient boosting into a machine — an account of why XGBoost won, and what exactly it won on."
date: 2026-12-13
tags: ["Machine Learning", "Gradient Boosting"]
comments: true
ShowToc: true
TocOpen: false
math: true
---

In 2016 something happened on Kaggle that made statisticians a little uncomfortable: a library called XGBoost began showing up in more and more winning solutions, and by 2017 it was the default starting point for tabular-data competitions. The idea behind it — gradient boosting — had been laid out systematically by Friedman back in 1999. XGBoost invented no new statistical idea. What it did was rewrite gradient boosting from a piece of runnable pseudocode into a precision engineering machine.

Two questions sit inside this. First: how did a teenage algorithm suddenly come to dominate competitions in 2016? Second: if it is "just engineering optimisation", why does that optimisation produce a visibly large performance gap — enough that many people reach for it instead of statistically prettier models?

The first half of this piece answers the first question, about what XGBoost actually changed. The second half answers the second, about why the "sweet spot" of tabular data favours this kind of engineered implementation.

**One caveat up front: the derivation of the objective function here follows the original paper by Chen & Guestrin (2016). The judgement about "how much the second derivative contributes" sits in contested territory in the literature, and the text marks clearly which claims are facts and which are interpretation.**

## 1. What "extreme" means

XG stands for eXtreme Gradient Boosting. But the title of the authors' 2016 KDD paper is more honest: *XGBoost: A Scalable Tree Boosting System* — the subtitle is "a scalable system". What the paper emphasises is not a new algorithm but a scalable system.

"Extreme" lands in three places:

- **A decomposable objective**: writing a tree in terms of leaf weights turns "how good is this tree" into a scalar you can score directly and differentiate with respect to the structure.
- **Parallelisable splits**: features are pre-sorted by value and stored in blocks, so multiple threads can scan different features within a single tree.
- **Resources counted carefully**: missing values take a learned "default direction", out-of-core computation handles data that will not fit in memory, and cache hits are explicitly optimised.

None of these three things is statistical theory. All of them are engineering. Together, they are the thing that makes competitors feel the gap with their own eyes.

## 2. The objective: from "fitting residuals" to "direct optimisation"

The first threshold to understanding XGBoost is to give up the intuitive textbook line: "each tree fits the residual of the previous round." That is an approximate description of gradient boosting; XGBoost takes another path — straight at the objective function.

At round $t$, the model is the sum of the first $t-1$ rounds plus a new tree $f_t$:

$$
\hat{y}_i^{(t)} = \hat{y}_i^{(t-1)} + f_t(\mathbf{x}_i)
$$

The objective is loss plus regularisation:

$$
\text{Obj}^{(t)} = \sum_i l\left(y_i, \hat{y}_i^{(t)}\right) + \sum_k \Omega(f_k)
$$

Do a second-order Taylor expansion around $\hat{y}_i^{(t-1)}$, treating the new tree $f_t(\mathbf{x}_i)$ as the increment:

$$
\text{Obj}^{(t)} \approx \sum_i \left[ g_i f_t(\mathbf{x}_i) + \tfrac{1}{2} h_i f_t^2(\mathbf{x}_i) \right] + \Omega(f_t) + \text{const}
$$

where $g_i$ and $h_i$ are the first and second derivatives of the loss with respect to the prediction:

$$
g_i = \frac{\partial\, l(y_i, \hat{y}^{(t-1)})}{\partial \hat{y}}, \qquad
h_i = \frac{\partial^2 l(y_i, \hat{y}^{(t-1)})}{\partial \hat{y}^2}
$$

The key step comes next. Split the tree into a "structure $q$" and "leaf weights $w$": $f_t(\mathbf{x}) = w_{q(\mathbf{x})}$, where $q$ maps a sample to a leaf and $w$ is the value of each leaf. Let the regularisation term be $\Omega(f) = \gamma T + \tfrac{1}{2}\lambda \sum_j w_j^2$ ($T$ is the number of leaves). Group samples by leaf, write $I_j$ for the set of samples falling into leaf $j$, $G_j = \sum_{i \in I_j} g_i$ and $H_j = \sum_{i \in I_j} h_i$, and the objective becomes:

$$
\text{Obj}^{(t)} = \sum_j \left[ G_j w_j + \tfrac{1}{2}(H_j + \lambda) w_j^2 \right] + \gamma T
$$

Minimising over $w_j$ gives the optimal weight for each leaf:

$$
w_j^{*} = -\frac{G_j}{H_j + \lambda}
$$

Substituting back, the minimum of the whole objective depends only on the structure of the tree:

$$
\text{Obj}^{*} = -\tfrac{1}{2} \sum_j \frac{G_j^2}{H_j + \lambda} + \gamma T
$$

**This line is the heart of XGBoost.** It compresses "how good is this tree" into a scalar: each leaf contributes $G^2/(H+\lambda)$, and the more leaves there are, the larger the penalty $\gamma T$. Split decisions no longer rely on the indirect notion of "fitting residuals"; they look directly at whether the objective will decrease.

## 3. The meaning and limits of the second derivative

Traditional GBDT uses only the first derivative (the gradient); XGBoost uses both first and second. The theoretical benefit is clear: the second-order term carries information about the curvature of the loss, bringing each update closer to the true objective — faster and more accurate convergence.

But here is the first counter-intuitive point, and the most contested one: **"using the second derivative" is not the main reason XGBoost wins.** On a large number of real tasks the gain from second-order information is limited; what really opens the gap is the engineering in Sections 4 to 6. Attributing the victory to "second order is more advanced than first order" is a popular but unsupported explanation — in many comparative experiments, removing second-order information hurts performance far less than swapping out the quantile algorithm or the missing-value handling.

The second derivative also has two concrete constraints:

- **It requires the loss to be twice differentiable.** Squared error qualifies naturally, and so does logistic logloss, but some ranking losses or custom objectives require you to supply first- and second-derivative functions yourself, raising the barrier to entry.
- **`h_i` must be non-negative**, otherwise the `h_i`-weighted quantile algorithm in the next section does not hold. This seemingly technical condition actually limits the range of usable losses.

## 4. Regularisation as a first-class citizen

`Ω(f) = γT + ½λ Σ w_j²` is not regularisation stuck on afterwards; it is written into the objective and takes part in every split decision:

- `γ` penalises the number of leaves, effectively setting a threshold for a split;
- `λ` penalises the square of leaf weights, keeping any single leaf's value from becoming too aggressive.

Substituting the optimal leaf weight back before and after a split gives the split gain:

$$
\text{Gain} = \tfrac{1}{2}\left[ \frac{G_L^2}{H_L+\lambda} + \frac{G_R^2}{H_R+\lambda} - \frac{(G_L+G_R)^2}{H_L+H_R+\lambda} \right] - \gamma
$$

Only `Gain > 0` is worth splitting on; `γ` here is the "minimum gain threshold".

**The second counter-intuitive point**: this is not the same thing as `min_samples_split` or `max_depth` in sklearn's GBDT. The latter are external constraints on the tree — "the tree may not grow beyond 5 levels"; `γ` and `λ` are split criteria derived from the objective — "how much did this split lower the objective?" One prescribes a shape by hand, the other lets the data decide. It may sound like a mere implementation difference, but in practice tuning feels completely different.

## 5. Finding split points: weighted quantiles and parallelism

You cannot enumerate every split point. XGBoost uses an approximate algorithm: pick a batch of candidate split points by quantiles of the feature values, then choose the one with the largest gain.

But the key detail is **which quantiles**. The answer is weighted by $h_i$, not counted by samples. The reason hides in the second-order Taylor expansion: the objective is approximately $\sum_i \tfrac{1}{2} h_i \left(f(\mathbf{x}_i) - r_i\right)^2$ (with $r_i$ the current residual), so a sample with large $h_i$ carries more weight in the objective and its position is more deserving of being kept as a candidate split point. The paper calls this a weighted quantile sketch and provides a proof with error bounds — it is not a heuristic invented on a whim.

Parallelism also happens here, and not where many people think. **The third counter-intuitive point**: boosting trees grow one after another in series; there is no parallelism between trees. XGBoost's parallelism lives inside a single tree — each feature is pre-sorted by value into a column block, and at split time multiple threads each scan a batch of features. It is **feature-level parallelism**, not tree-level parallelism. Getting this straight is what keeps you from misreading the name "parallel boosting".

## 6. Engineering details: the real moat

The previous sections are the "talkable" part. This section is the "rarely discussed but genuinely gap-opening" part.

- **Sparsity awareness**: missing values no longer follow the old path of "fill with mean or median". At split time, missing samples are put to the left to compute a gain, then to the right to compute another, and the direction with the larger gain becomes the default. This is a strategy learned from the data, not a human prescription.
- **Cache awareness**: a column block stores sorted indices, so sequential access jumps around memory. XGBoost allocates an internal buffer per thread to accumulate gradient statistics, turning random writes into sequential ones.
- **Out-of-core computation**: when data will not fit in memory, blocks are compressed and read in batches, with a dedicated thread prefetching so computation overlaps with disk I/O.
- **Default combination**: column subsampling, learning rate (shrinkage) and early stopping — things that look standard today — are integrated by XGBoost into a combination that works out of the box and is already strong at default values.

There is an easily overlooked judgement here: what really opens the gap is the whole system of missing-value handling, `h_i`-weighted quantiles, and cache and memory optimisation — not any one prettier formula. This judgement is an induction from the paper's experiments and subsequent practice, not a quote from the paper; it is placed here to correct the "second-order determinism" impression mentioned in the previous section.

## 7. Why it wins on Kaggle

Not because it is statistically optimal, but because it lands exactly in the sweet spot of tabular data:

- **The data type matches**: hundreds of thousands to millions of rows, mostly numeric features with a few categorical ones — precisely the scale where a tree's inductive bias is most comfortable.
- **Defaults are good enough**: a decent baseline needs little tuning, and the tuning space itself is clear (`max_depth`, `min_child_weight`, `subsample`, `colsample_bytree`, `eta`).
- **Insensitive to preprocessing**: no feature scaling needed, missing values handled internally, monotonic transformations do not change split results.
- **Fast iteration**: training speed and memory efficiency directly decide how many ideas you can try in a day during a competition.

The contrast makes it clearer: deep learning wins on images, text and speech because data there has structures like grids and sequences that match the priors of neural networks. Tabular data has no such prior — there is no natural spatial or temporal relationship between columns — so a tree's threshold-splitting is the more appropriate inductive bias. **XGBoost's victory is half an engineering victory and half having picked the right inductive bias.**

## 8. Four things that are often told wrong

**One: "XGBoost beats GBDT because of the second derivative."** The main cause is engineering (sparsity handling, quantile algorithm, parallelism, memory efficiency); the second derivative contributes little, see Section 3.

**Two: "XGBoost is a parallelisable boosting."** Only at the feature-split level; the boosting process itself is strictly serial, see Section 5.

**Three: "XGBoost does not overfit."** Quite the opposite — with default parameters it overfits rather easily. Depth, minimum child weight, row subsampling, column subsampling, learning rate and early stopping must be tuned together; looking only at training error is meaningless.

**Four: "feature importance is feature importance."** XGBoost ships three kinds of importance — `weight` (split count), `gain` (average gain) and `cover` (samples covered) — each with its own bias: `weight` favours high-cardinality features, `gain` favours the few features that sharply reduce loss. Do not mix them, and certainly do not treat them as causal evidence.

## 9. When not to use it

- **Lots of categorical features**: CatBoost handles high-cardinality categoricals natively and is usually less trouble and better performing.
- **Very large data, very sparse features**: LightGBM's histogram algorithm and leaf-wise growth are often better on speed and memory.
- **Well-calibrated probabilities needed**: probabilities output by tree models often deviate from true probabilities; risk estimation needs separate calibration (Platt scaling or isotonic regression).
- **Statistical inference or causal explanation needed**: feature importance is not a causal effect, and tree models provide neither confidence intervals nor p-values.

A one-line rule of thumb: if the main contradiction is "predictive accuracy on medium-sized tabular data", use XGBoost; if it is "categorical structure, very large scale, or interpretability", reach for another tool.

## 10. A minimal working example

The snippet below runs a binary-classification baseline through XGBoost's native interface and shows where a few parameters from earlier sections land. `min_child_weight` corresponds to the minimum sum of `H_j` in a leaf, `gamma` is the split threshold from Section 4, and `colsample_bytree` is column subsampling.

```python
import xgboost as xgb
from sklearn.datasets import make_classification
from sklearn.model_selection import train_test_split
from sklearn.metrics import roc_auc_score

X, y = make_classification(n_samples=20000, n_features=40,
                           n_informative=12, random_state=0)
X_tr, X_va, y_tr, y_va = train_test_split(X, y, test_size=0.2, random_state=0)

# DMatrix is XGBoost's internal data format; it pre-sorts features into column blocks
dtr = xgb.DMatrix(X_tr, label=y_tr)
dva = xgb.DMatrix(X_va, label=y_va)

params = {
    "objective": "binary:logistic",
    "eval_metric": "auc",
    "max_depth": 5,             # external constraint: maximum tree depth
    "min_child_weight": 5,      # minimum leaf sum of H_j, controls overfitting
    "gamma": 0.1,               # split-gain threshold, the criterion above
    "subsample": 0.8,           # row subsampling
    "colsample_bytree": 0.8,    # column subsampling, also the granularity of parallel scans
    "eta": 0.05,                # learning rate (shrinkage)
    "tree_method": "hist",      # histogram-based approximate splitting
    "nthread": 4,               # threads for feature-level parallelism
}

model = xgb.train(
    params, dtr, num_boost_round=1000,
    evals=[(dva, "valid")],
    early_stopping_rounds=50, verbose_eval=False,  # newer XGBoost: use callbacks=[xgb.callback.EarlyStopping(rounds=50)]
)

pred = model.predict(dva)
print("AUC:", roc_auc_score(y_va, pred))
```

`min_child_weight` is worth noting: it controls the sum of second derivatives `H_j` in a leaf, not the number of samples. That is exactly the "weighted by `h_i`" view from Section 3 showing up as a parameter — how much a sample gets to speak is decided by its `h_i`.

## 11. References

- Chen, T., & Guestrin, C. (2016). XGBoost: A Scalable Tree Boosting System. *Proceedings of the 22nd ACM SIGKDD International Conference on Knowledge Discovery and Data Mining*.
- Friedman, J. H. (2001). Greedy function approximation: a gradient boosting machine. *The Annals of Statistics*, 29(5).
- Breiman, L. (1996). Bagging predictors. *Machine Learning*, 24(2).
- Ke, G., Meng, Q., Finley, T., et al. (2017). LightGBM: A Highly Efficient Gradient Boosting Decision Tree. *NIPS*.
- Prokhorenkova, L., Gusev, G., Vorobev, A., et al. (2018). CatBoost: unbiased boosting with categorical features. *NIPS*.
- Lundberg, S. M., & Lee, S.-I. (2017). A Unified Approach to Interpreting Model Predictions. *NIPS*.
- Chen, T. et al. *XGBoost Documentation*. <https://xgboost.readthedocs.io/>

*Note: notation and derivation follow Chen & Guestrin (2016), in which `H_j` denotes the sum of second derivatives in both the text and the paper; the judgement that second-order contributions are limited is an induction from several comparative experiments rather than a claim in the paper; comparisons between XGBoost, LightGBM and CatBoost are empirical conclusions for typical scenarios — verify against your own task.*
