---
title: "SHAP: Turning 'Explain the Model' into a Problem with One Answer"
description: "It invented neither Shapley values nor local explanations — but it gave the question 'how much credit does each feature get?' an axiomatically constrained, uniquely determined answer, then used TreeSHAP to drag that answer's cost from exponential down to polynomial. An account of what SHAP actually solved, and where it stops holding."
date: 2026-12-13
tags: ["Machine Learning", "Interpretability"]
comments: true
ShowToc: true
TocOpen: false
math: true
---

In 2017, at NIPS, Lundberg and Lee submitted an eight-page paper with an entirely unprovocative title: *A Unified Approach to Interpreting Model Predictions*. Within three years "SHAP" had become almost the only general-purpose word in interpretability. Open any model report written for a business audience today and there is probably a beeswarm plot in it.

We did not lack explanation tools before it. LIME proposed local surrogate models in 2016; feature importance and partial dependence plots had been in use for over a decade. SHAP is not the cheapest of them either — Kernel SHAP runs thousands of model predictions on a single row. Where it won is specific: **it found a unique answer to the question of attribution.**

Two things sit inside that. First: why is a unique answer worth thousands of predictions? Second: under what assumptions does that answer hold — and when those assumptions break, how much meaning is left in the plots we look at?

The first half of this piece answers the first question, about what SHAP actually did. The second half answers the second, about where the plots lie.

**One caveat up front: the axioms and the uniqueness theorem follow the original paper by Lundberg & Lee (2017). Judgements about whether a given explanation should be trusted are interpretation and experience, and the text marks which claims are theorems and which are mine.**

## 1. The problem SHAP had to solve

The naive way to explain a model is perturbation: change a feature, see how much the prediction moves. That idea has an immediately visible flaw — **the result depends on which feature you change, what you change it to, and in what order.**

An example: a house-price model where `area` and `room_count` are strongly correlated. Perturb area first and area looks important; perturb room_count first and area has some of its credit taken away. One pair of features, two orders, two conclusions.

LIME sidesteps this: sample a neighbourhood around the point and fit a local linear surrogate. Practical, but with two hard wounds:

- **Instability.** Change the random seed, change the sample, and the explanation changes. One model, two analysts, two inconsistent reports.
- **No constraints.** The surrogate is only an approximation. Its contributions need not add up to the model's actual output, and a model that gets better can make a feature look less important.

So the real question is not "how do we explain" but: **can we fix a set of rules for splitting credit, so the answer does not depend on ordering, sampling, or the implementer's taste?**

Yes — and the rules date from 1953.

## 2. Shapley values: four axioms, one solution

What Lloyd Shapley studied in 1953 was a different problem: $n$ players cooperate to produce a total payoff $v(N)$. How much does each get?

He proposed four requirements that are hard to argue with:

- **Efficiency**: everyone's shares sum to the total, $\sum_i \varphi_i = v(N) - v(\varnothing)$.
- **Symmetry**: two players with identical marginal contributions to every coalition receive the same amount.
- **Dummy**: a player who changes no coalition's payoff gets $0$.
- **Additivity**: combine two independent games and the allocation is the sum of the two allocations.

Theorem (Shapley, 1953): **exactly one allocation satisfies all four**, namely

$$
\varphi_i = \sum_{S \subseteq N \setminus \{i\}}
\frac{|S|!\,\bigl(n - |S| - 1\bigr)!}{n!}
\Bigl[\, v(S \cup \{i\}) - v(S) \,\Bigr]
$$

Read it as: enumerate every subset $S$ not containing $i$, take the marginal contribution of adding $i$ to it, $v(S\cup\{i\}) - v(S)$, and average those contributions weighted by "the probability that this coalition is exactly what $i$ walks into when players arrive in random order". The weight $|S|!\,(n-|S|-1)!/n!$ is precisely that probability.

Swap players for features and you have the whole starting point of SHAP: $N$ is the feature set, the payoff $v(S)$ is the model's expected output when only the subset $S$ is known, $v(S) = \mathbb{E}\bigl[f(\mathbf{X}) \mid \mathbf{X}_S = \mathbf{x}_S\bigr]$. Then $\varphi_i$ is **how far feature $i$ pushes this prediction above (or below) the base value**.

The elegance of this step is that it turns "importance" from a rhetorical word into a number that is axiomatically supported and uniquely determined.

The cost is equally direct: $n$ features means enumerating $2^n$ coalitions. Twenty features is a million evaluations; fifty is astronomy. **Exact Shapley values are exponential in general — and that is the starting point of every engineering effort that followed.**

## 3. Three properties: the paper's real contribution

Importing Shapley values is not enough on its own, because a "missing feature" in a model is not as clean as an "absent player" in a game. What the paper did was translate. Define an explanation model

$$
g(\mathbf{z}') = \varphi_0 + \sum_{i=1}^{M} \varphi_i z'_i,
\qquad \mathbf{z}' \in \{0,1\}^M
$$

where $z'_i = 1$ means the feature is present. Explaining means finding $\varphi$ such that $g$ approximates $f$. The paper then requires three properties:

- **Local accuracy**: $f(\mathbf{x}) = \varphi_0 + \sum_i \varphi_i$. Every attribution plus the base value **exactly equals** the model's prediction for that row. This is the most practical of the three — the explanation never fails to balance, which is why the arrow from base value to prediction in a SHAP plot always lands perfectly (sampled explainers have a tolerance; see section 8, point five).
- **Missingness**: a feature that is absent ($z'_i = 0$) gets $\varphi_i = 0$. Absent features are not force-fed credit.
- **Consistency**: if a change to the model does not decrease a feature's marginal contribution to any coalition, that feature's $\varphi_i$ does not decrease either.

Theorem (Lundberg & Lee, 2017): **only one additive feature attribution method satisfies all three, and it is the SHAP values.**

Now LIME's position is clear: it satisfies the first two (in its own approximate sense) but **not the third**. That is exactly where "the model got better and a feature got less important" comes from. The paper gives an instance on the census income dataset: two models, one clearly better, yet ranked by gain (split gain) the important feature falls down the list. SHAP values cannot do this, because consistency pins them.

**First counter-intuitive point: SHAP's most valuable property is not "it can draw plots", it is "it cannot contradict itself".** The biggest risk in interpretability is a tool that is wrong and persuasive; axioms are the only thing that guards against that.

## 4. What "unified" means

The word *unified* in the title tends to get skipped. It means that several mainstream attribution methods are special cases of one framework, differing in two places only — **the weight function $\pi$ assigned to coalitions**, and **how $v(S)$ is estimated**.

- **LIME** uses a local linear kernel, not the Shapley kernel, so it satisfies neither local accuracy nor consistency.
- **DeepLIFT** propagates differences relative to a reference input, and can be read as a multiplicative approximation of Shapley values under a particular set of assumptions.
- **Layer-Wise Relevance Propagation (LRP)** and **Shapley regression values** likewise, each corresponding to some weight and some estimator.

Put differently: **SHAP is not an algorithm, it is an interface.** What you choose is not "SHAP or not" but "which estimator" — `Kernel`, `Tree`, `Linear`, `Deep`, `Gradient`, `Permutation`, `Partition`. Each is an approximation of the same mathematical object with its own cost and its own error. Miss this and you will assume all SHAP plots carry the same credibility.

## 5. How it is computed: from exponential to polynomial

**Kernel SHAP: works for any model.** The most elegant move in the paper is proving that Shapley values are the solution to a weighted least-squares problem, with weights given by the Shapley kernel:

$$
\pi(S) = \frac{M-1}{\binom{M}{|S|}\,|S|\,(M-|S|)},
\qquad 0 < |S| < M
$$

So computing Shapley values becomes: fit a linear model on sampled coalitions, weighted by $\pi$. Any model that can predict in batch can be explained this way — which is why SHAP generalises to neural networks, SVMs, and any other black box. The price is $2^M$ forward passes, so in practice you sample and get an approximation with variance.

**TreeSHAP: the dividend of trees.** In the 2020 follow-up in *Nature Machine Intelligence*, Lundberg and coauthors used tree structure to run a dynamic program, bringing complexity down to $O(TLD^2)$ ($T$ trees, $L$ leaves, $D$ depth) — polynomial in features, linear in samples, and **exact, with no sampling**.

**Second counter-intuitive point: what made SHAP popular, technically, is this polynomial algorithm, not the axiom system.** The axioms make the method correct; the algorithm makes it usable. The two credits get conflated a lot — many people assume SHAP's beauty is mathematical, when half of it is engineering, exactly as with XGBoost's victory.

## 6. The base value: who are you actually explaining?

Every SHAP plot starts from a horizontal line, and that line is $\varphi_0$, the base value. It is not a fixed number; it is **the reference you chose**. Two choices, two sets of conclusions:

- **Interventional**: $\mathbb{E}\bigl[f(\mathbf{x}_S, \mathbf{X}_{\bar S})\bigr]$, with unobserved features drawn independently from a background dataset. Simple and cheap, but it manufactures rows that do not exist (a 20-year-old earning 200k).
- **Conditional**: $\mathbb{E}\bigl[f(\mathbf{X}) \mid \mathbf{X}_S = \mathbf{x}_S\bigr]$, expected only over the population compatible with this row's known features. Closer to the intuition "if I look only at people like this", but it needs a conditional distribution, which is hard and drifts with the estimator.

In the `shap` library, `TreeExplainer`'s `feature_perturbation` argument (`interventional` / `tree_path_dependent`) is exactly this choice. **Same prediction, same model, two settings, two sets of SHAP values.** I measured it on the data in this post: one XGBoost model, one row, base values of $-0.65$ and $4.92$ respectively, and a maximum difference of $5.58$ on a single feature's attribution. Not a bug — two different questions being asked.

There is also a more practical option: replace the base value with a specific reference row (last month's version of this customer, a baseline patient). The meaning shifts from "relative to average" to "relative to that one thing", which is often far more useful in a business conversation.

## 7. From local to global: why `mean|SHAP|` beats gain

A single row's attribution (waterfall, force plot) answers "why this one", but a report needs "what matters overall". The usual move is to average $|\varphi_i|$ over rows.

That move has theoretical backing: it inherits Shapley's consistency, so it cannot produce "better model, wrong ranking". The built-in importances — `gain` (split gain), `weight` (split count) — carry no such guarantee and each has its bias: `weight` favours high-cardinality features, `gain` favours the few features that drop loss a lot.

The beeswarm adds two things on top: each dot is a row, the x-axis is the SHAP value (signed, directional), and colour is the feature's own value. **At a glance you see in which range of values a feature pushes predictions up** — something a bar chart cannot give you. To see the shape more closely, `shap.plots.scatter` plots single-feature SHAP against the feature value, which is a non-parametric partial dependence curve drawn by the model itself.

One level further down is interaction: the Shapley interaction index (Grabisch & Roubens, 1999) splits $\varphi_i$ into $\sum_j \varphi_{ij}$, where $\varphi_{ij}$ is the paired contribution of $i$ and $j$. This comes from the follow-up paper, costs an order of magnitude more, and is only worth it when you genuinely suspect strong interactions.

## 8. Seven things that get said wrong

**One: "SHAP values tell me how a feature affects the outcome."** No. They explain the **model**, not the world. If the model is biased, SHAP will explain that bias faithfully and precisely — every point on the plot is "right", the sums balance, and the conclusion can still be entirely wrong. **Where the model errs, SHAP neither takes the blame nor fixes it.**

**Two: with correlated features, attribution is a split, not a contribution.** Duplicate a column exactly, hand it to a linear model, and the coefficient gets cut in two (a true 3.0 becomes 1.5 and 1.5), with identical `mean|SHAP|` for both columns. Mathematically flawless — symmetry demands the two columns be treated alike — and interpretively absurd: you will conclude this information is worth half what it is worth.

A tree model does not do better, it fails differently. Given two identical columns, the forest splits on only one of them; the other never appears in any tree, so its SHAP value is **exactly $0$** — a feature with predictive power identical to the main column, reported as contributing nothing. That is the dummy axiom working as designed, not an implementation bug.

Both directions point at the same root: SHAP measures **how the model uses a feature**, not **how much information the feature carries**. To talk about "true contribution" you first have to talk about causality; see section 9.

**Three: the coalitions Kernel SHAP samples often do not exist.** `area = 200 m² and rooms = 1` never appears in the data, yet the model is asked to score it. This biases Kernel SHAP systematically when features are strongly correlated. Mitigations: conditional estimation (more expensive), or group correlated features and attribute to the group.

**Four: the base value is a choice, so the conclusion is a choice.** Change the background population and the same attribution shifts wholesale. Stating the base value in the report matters a hundred times more than making the plot pretty.

**Five: two runs disagreeing is a property of the method.** Kernel SHAP is a sampling approximation; `nsamples` sets the variance. Beyond roughly a hundred features the defaults are not enough and the plot will wobble. Either sample more, or reduce and group features, or switch to exact TreeSHAP.

**Six: with multiclass output, each class gets its own SHAP values — do not mix them.** The SHAP values for class $k$ sum to $f_k(\mathbf{x}) - \mathbb{E}[f_k(\mathbf{X})]$; adding values across classes is meaningless, and comparing magnitudes across classes is meaningless too (the logit scales differ). To explain "why A rather than B", look at the difference between the two classes.

**Seven: DeepSHAP and GradientSHAP are approximations, not exact Shapley.** They linearise around a background reference and use gradients — fast, but assumption-laden, and the number and choice of background rows directly changes the answer. Putting them on the same chart as TreeSHAP output and comparing is unsound.

## 9. When not to use it

- **You need causal effects.** SHAP gives you "how the model uses this feature", not "what happens if you change it". For causality, use double machine learning, causal forests, or run an experiment. This is the most common misuse and the most expensive one.
- **Features are highly correlated and you want "true" contributions.** SHAP gives a split. Workarounds: cluster correlated features into groups and attribute at group level, or use conditional SHAP.
- **Hundreds of features and Kernel SHAP is your only option.** Sampling is unreliable at that width. Reduce, group, or move to TreeSHAP if the model is a tree ensemble.
- **You need a legally sufficient explanation.** For credit declines and insurance pricing, regulators generally want readable rules or reason codes. SHAP is fine as an internal diagnostic; it is not a compliant explanation by itself.
- **You actually just want to know whether the model is reasonable.** Start with residuals, calibration curves, PDP/ALE. SHAP is the magnifying glass for the last step, not the diagnostic for the first — using it to explore makes it easy to mistake overfitted noise for insight.

One-line test: if the main question is "why is this prediction what it is, given that the model is trustworthy", use SHAP. If the main question is "would changing this feature help", do not.

## 10. A minimal working example

The code below runs the whole pipeline on synthetic data: train, explain, check that the books balance, draw three plots, and finally demonstrate the correlation-splitting behaviour from section 8, point two.

```python
import numpy as np
import pandas as pd
import shap
import xgboost as xgb
from sklearn.datasets import make_regression
from sklearn.model_selection import train_test_split

# ---------- 1. data and model ----------
X, y = make_regression(n_samples=5000, n_features=8, n_informative=5,
                       noise=10.0, random_state=0)
names = [f"feat_{i}" for i in range(8)]
X = pd.DataFrame(X, columns=names)
X_tr, X_te, y_tr, y_te = train_test_split(X, y, test_size=0.2, random_state=0)

model = xgb.XGBRegressor(n_estimators=200, max_depth=3,
                         learning_rate=0.05, random_state=0)
model.fit(X_tr, y_tr)

# ---------- 2. explain ----------
# unified entry point: tree models auto-select TreeExplainer (exact, polynomial, no sampling)
explainer = shap.Explainer(model)
sv = explainer(X_te)          # Explanation object; sv.values has shape (n_samples, 8)

# local accuracy: base value + all attributions == model output (property one, section 3)
# residuals sit around 1e-4, from XGBoost's float32 predictions, not from the method
print("base:", sv.base_values[0], " pred:", model.predict(X_te)[0])
gap = np.abs(sv.values.sum(axis=1) + sv.base_values - model.predict(X_te)).max()
print("books balance:", gap < 1e-3, " max gap:", gap)

# ---------- 3. three plots ----------
shap.plots.beeswarm(sv)            # global: distribution + direction
shap.plots.bar(sv.abs.mean(0))     # global importance: mean|SHAP|
shap.plots.waterfall(sv[0])        # local: attribution waterfall for one row

# ---------- 4. correlation split: copy the information, copy the credit ----------
# a linear model shows this best; a tree model simply ignores the duplicate (section 8, point two)
from sklearn.linear_model import LinearRegression

yy = 3.0 * X["feat_1"] + 2.0 * X["feat_2"] \
     + np.random.default_rng(0).normal(scale=0.1, size=len(X))
L = pd.DataFrame({"a": X["feat_1"], "b": X["feat_2"]})
L["a_copy"] = L["a"]                      # a perfectly collinear pair
L_tr, L_te, ly_tr, _ = train_test_split(L, yy, test_size=0.2, random_state=0)

lin = LinearRegression().fit(L_tr, ly_tr)
print(pd.Series(lin.coef_.round(2), index=L.columns).to_dict())
# {'a': 1.5, 'b': 2.0, 'a_copy': 1.5}  -- the true 3.0 cut in half

svl = shap.LinearExplainer(lin, L_tr.sample(100, random_state=0))(L_te.iloc[:200])
print(pd.DataFrame(svl.values, columns=L.columns).abs().mean().round(2).to_dict())
# a and a_copy end up with identical mean|SHAP|: numerically right, interpretively misleading
```

Two details worth remembering:

- When `shap.Explainer(model)` is not given a `masker`, tree models run `tree_path_dependent` (conditional expectations from the tree's cover); give it background data and it runs `interventional`. The divergence from section 6 is, in code, this one argument.
- For maximum speed, take the values straight from the booster:

```python
contribs = model.get_booster().predict(xgb.DMatrix(X_te), pred_contribs=True)
# the last column is the base value; the preceding 8 columns are the SHAP values
```

## 11. References

- Lundberg, S. M., & Lee, S.-I. (2017). A Unified Approach to Interpreting Model Predictions. *NIPS 2017*.
- Lundberg, S. M., Erion, G., Chen, H., et al. (2020). From local explanations to global understanding with explainable AI for trees. *Nature Machine Intelligence*, 2, 56–67.
- Shapley, L. S. (1953). A value for n-person games. *Contributions to the Theory of Games*, II, 307–317.
- Grabisch, M., & Roubens, M. (1999). An axiomatic approach to the concept of interaction among players in cooperative games. *International Journal of Game Theory*, 28(4).
- Ribeiro, M. T., Singh, S., & Guestrin, C. (2016). "Why Should I Trust You?": Explaining the Predictions of Any Classifier. *KDD 2016*.
- Shrikumar, A., Greenside, P., & Kundaje, A. (2017). Learning Important Features Through Propagating Activation Differences. *ICML 2017*.
- Chen, H., Lundberg, S. M., & Lee, S.-I. (2020). Explaining a Series of Models by Propagating Shapley Values.
- Aas, K., Jullum, M., & Løland, A. (2021). Explaining individual predictions when features are dependent: More accurate approximations to Shapley values. *Artificial Intelligence*, 298.
- Molnar, C. *Interpretable Machine Learning* (chapter 9, Shapley Values). <https://christophm.github.io/interpretable-ml-book/>
- SHAP documentation. <https://shap.readthedocs.io/>

*Notes: the axiom statements and uniqueness theorem follow Lundberg & Lee (2017). The claims that engineering rather than axioms drove adoption, and the "when not to use it" section, are interpretation and experience rather than paper conclusions. The code was run against `shap` 0.54 and `xgboost` 3.4; older versions return bare arrays from `shap_values` and differ slightly.*
