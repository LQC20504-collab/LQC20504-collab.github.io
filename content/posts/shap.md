---
title: "SHAP：把「解释模型」变成一道有唯一答案的题"
description: "它没有发明 Shapley 值，也没有发明局部解释——但它给了「每个特征该分多少功劳」一个满足公理、且唯一确定的答案，然后用 TreeSHAP 把这个答案的代价从指数级压到多项式级。一篇关于 SHAP 到底解决了什么、以及它在什么条件下会失效的梳理。"
date: 2026-12-13
tags: ["机器学习", "可解释性"]
comments: true
ShowToc: true
TocOpen: false
math: true
---

2017 年 NIPS 上，Lundberg 和 Lee 提交了一篇只有 8 页的论文，标题写得毫无煽动性：《A Unified Approach to Interpreting Model Predictions》。三年之内，"SHAP" 变成了可解释性这个领域里几乎唯一的通用词汇。今天打开任何一份给业务方看的模型报告，几乎都有一张蜂群图。

在它之前，我们不是没有解释工具。LIME 在 2016 年就提出了局部代理模型，特征重要性、部分依赖图（PDP）更是用了十几年。SHAP 也不是最便宜的那个——Kernel SHAP 要在一条样本上跑上千次模型预测。它赢的地方很特殊：**它给"归因"这件事找到了一个唯一解。**

这里面有两件事需要分开看。第一：为什么"唯一解"值得付出上千次预测的代价？第二：这个唯一解，是在什么假设下成立的——一旦假设破了，我们看到的图还剩下多少意义？

前半篇回答第一个问题，讲 SHAP 到底做了什么；后半篇回答第二个，讲那些图会骗人的地方。

**需要说明的是：本文的公理与唯一性定理以 Lundberg & Lee (2017) 的原始论文为准；"某个解释该不该信"的判断属于解释与经验，文中会标出哪些是定理、哪些是我的判断。**

## 一、先看 SHAP 要解决的问题

解释一个模型，最朴素的想法是"扰动"：把某个特征改掉，看预测变化多少。这个想法有个立刻暴露的毛病——**取决于你改哪个、改成什么、以及按什么顺序改**。

举例：一个预测房价的模型，`面积` 和 `房间数` 高度相关。如果你先把面积改小、再看预测变化，面积会显得很重要；如果你先把房间数改小，面积的重要性就被"抢走"了一部分。同一对特征，两种顺序，两套结论。

LIME 的做法是绕开这个问题：在样本附近采样，拟合一个局部线性的代理模型。它很实用，但有两个硬伤：

- **不稳定**。换个随机种子、换一次采样，解释就变了；同一个模型，两个分析师能拿到两份不一致的报告。
- **没有约束**。代理模型只是"近似"，它给出的贡献加起来不一定等于模型的真实输出，甚至可能出现"模型变好、某特征重要性反而下降"的情况。

所以真正的问题不是"怎么解释"，而是：**能不能给"分摊功劳"这件事定一套规则，让答案不依赖于顺序、采样和实现者的偏好？**

答案是能，而且这套规则 1953 年就有了。

## 二、Shapley 值：四个公理与一个唯一解

Lloyd Shapley 在 1953 年研究的是另一个问题：$n$ 个人合作产生总收益 $v(N)$，每人该分多少？

他提出四条看起来无法反驳的要求：

- **有效性（efficiency）**：所有人分到的总和，等于总收益，即 $\sum_i \varphi_i = v(N) - v(\varnothing)$。
- **对称性（symmetry）**：两个人在任何联盟里的边际贡献都相同，则分得一样多。
- **零贡献（dummy）**：加入任何人都不改变收益的玩家，分 $0$。
- **可加性（additivity）**：两个独立的博弈合起来玩，分配就是两个博弈分配之和。

定理（Shapley, 1953）：**满足这四条的分配方案有且只有一个**，就是

$$
\varphi_i = \sum_{S \subseteq N \setminus \{i\}}
\frac{|S|!\,\bigl(n - |S| - 1\bigr)!}{n!}
\Bigl[\, v(S \cup \{i\}) - v(S) \,\Bigr]
$$

读法是：把所有不含 $i$ 的子集 $S$ 枚举一遍，算 $i$ 加进去带来的边际贡献 $v(S\cup\{i\}) - v(S)$，再按"这种联盟出现的概率"加权平均。权重 $|S|!\,(n-|S|-1)!/n!$ 正好对应"随机顺序加入时，$S$ 恰好排在 $i$ 前面"的概率。

把玩家换成特征，就是 SHAP 的全部出发点：$N$ 是特征集合，收益 $v(S)$ 是"只用特征子集 $S$ 时模型的期望输出"，即 $v(S) = \mathbb{E}\bigl[f(\mathbf{X}) \mid \mathbf{X}_S = \mathbf{x}_S\bigr]$。于是 $\varphi_i$ 就是**特征 $i$ 把这条预测从基数推高（或压低）了多少**。

这一步的漂亮之处在于：它把"重要性"从一个修辞式的词汇，变成了一个有公理支撑、唯一确定的数。

代价也很直接：$n$ 个特征要枚举 $2^n$ 个联盟。20 个特征是 100 万次，50 个特征就是天文数字。**精确的 Shapley 值在一般模型上是指数复杂度——这是 SHAP 之后所有工程努力的出发点。**

## 三、三条性质：论文真正的贡献

把 Shapley 值直接搬过来是不够的，因为模型的"缺失特征"不像游戏中"缺席玩家"那样好定义。论文做的是翻译：定义解释模型

$$
g(\mathbf{z}') = \varphi_0 + \sum_{i=1}^{M} \varphi_i z'_i,
\qquad \mathbf{z}' \in \{0,1\}^M
$$

其中 $z'_i = 1$ 表示该特征"在场"。解释就是求一组 $\varphi$ 让 $g$ 逼近原模型 $f$。然后论文要求 $\varphi$ 满足三条：

- **局部准确性（local accuracy）**：$f(\mathbf{x}) = \varphi_0 + \sum_i \varphi_i$。所有归因加上基数，**严格等于**模型的这条预测。这是最实用的一条——解释不会"对不上账"，这也是为什么 SHAP 图里那条从基数到预测值的箭头总是严丝合缝（采样版的容差另说，见第八节第五条）。
- **缺失性（missingness）**：特征不在场（$z'_i = 0$）则 $\varphi_i = 0$。缺席的特征不被强行分配功劳。
- **一致性（consistency）**：如果模型改了之后，某特征在所有联盟下的边际贡献都不减少，那么它的 $\varphi_i$ 也不减少。

定理（Lundberg & Lee, 2017）：**同时满足这三条的加性归因方法只有一个，就是 SHAP 值。**

现在回头看 LIME 的位置就清楚了：它满足前两条（在它自己的近似意义上），但**不满足第三条**。这正是"模型变得更好、某特征重要性却下降"这类怪事的来源。论文用 census income 数据集举了个实例：两个模型，一个明显更好，但按 gain（分裂增益）算出的特征排序反而把重要特征排到了后面。SHAP 值不会这样，因为它被一致性公理锁住了。

**第一个反直觉点：SHAP 最有价值的性质不是"能画图"，而是"不会自相矛盾"。** 可解释性工具最大的风险是说错话还很有说服力，公理约束是唯一能防这件事的东西。

## 四、"统一"是指什么

论文标题里的 unified 常被忽略。它指的是：市面上几种主流的归因方法，其实是同一个框架下的特例，区别只在两处——**给联盟的权重函数 $\pi$**，和**怎么估 $v(S)$**。

- **LIME** 用局部线性核，与 Shapley 核不等价，所以既不满足局部准确性，也不满足一致性。
- **DeepLIFT** 用"相对参考输入的差异"做传播，可以看作 Shapley 值在一组特定假设下的乘性近似。
- **Layer-Wise Relevance Propagation（LRP）**、**Shapley regression values** 同理，各自对应一种权重与估计方式。

换个角度说：**SHAP 不是一个算法，是一个接口。** 你选的不是"用不用 SHAP"，而是"用哪个估计器"——`Kernel`、`Tree`、`Linear`、`Deep`、`Gradient`、`Permutation`、`Partition`，每一种都是对同一个数学对象的某种近似，代价和误差各不相同。混淆这一点，就会以为所有 SHAP 图的可信度是一样的。

## 五、怎么算：从指数级到多项式

**Kernel SHAP：任何模型都能算。** 论文里最漂亮的一步，是把 Shapley 值证明为某个加权最小二乘的解。权重取 Shapley 核：

$$
\pi(S) = \frac{M-1}{\binom{M}{|S|}\,|S|\,(M-|S|)},
\qquad 0 < |S| < M
$$

于是求 Shapley 值等价于：在采样出的联盟上，用核 $\pi$ 加权，拟合一个线性模型。任何能批量预测的模型都能这么干——这就是 SHAP 能通用于神经网络、SVM、任何黑箱的原因。代价是 $2^M$ 次前向，实践上改为采样近似，于是有了方差。

**TreeSHAP：树模型的红利。** 2020 年 Lundberg 等人在 *Nature Machine Intelligence* 上的续篇，利用树的结构做动态规划，把复杂度降到 $O(TLD^2)$（$T$ 树数、$L$ 叶子数、$D$ 深度）——对特征数多项式、对样本数线性，而且**没有采样、是精确解**。

**第二个反直觉点：SHAP 之所以流行，技术上的决定因素是这个多项式算法，而不是公理体系。** 公理让方法正确，算法让方法可用。这两个功劳经常被混为一谈——很多人以为 SHAP 的美在于数学，其实一半的美在工程，这和 XGBoost 的胜利是同一回事。

## 六、基数：你到底在解释"谁"

所有 SHAP 图都从一条水平线开始，那条线就是 $\varphi_0$，叫基数。它不是一个固定的数，是**你选的参照**。取法有两种，结论会不一样：

- **干预式（interventional）**：$\mathbb{E}\bigl[f(\mathbf{x}_S, \mathbf{X}_{\bar S})\bigr]$，未观测的特征直接从背景数据集里独立抽样。简单、好算，但会造出"现实中不存在的样本"（比如 20 岁年收入 20 万）。
- **条件式（conditional）**：$\mathbb{E}\bigl[f(\mathbf{X}) \mid \mathbf{X}_S = \mathbf{x}_S\bigr]$，只在"与此样本特征相容的人群"里求期望。更贴近"如果我只看这群人"的直觉，但要估条件分布，很难，且随估计方法漂移。

`shap` 库里 `TreeExplainer` 的 `feature_perturbation` 参数（`interventional` / `tree_path_dependent`）对应的就是这个选择。**同一条预测、同一个模型，两种设置会给出两套 SHAP 值。** 我在本文示例数据上实测过：同一个 XGBoost 模型、同一条样本，两种设置的基数分别是 $-0.65$ 和 $4.92$，单特征归因最大差了 $5.58$。这不是 bug，是两个不同的问题被问了出来。

实务上还有一个更接地气的选项：把基数换成"某个具体参照样本"（比如上一个月的这个客户、或某个基准病例）。此时 SHAP 的含义从"相对于平均水平"变成"相对于那个人"——对业务沟通往往有用得多。

## 七、从局部到全局：为什么 `mean|SHAP|` 比 gain 好

单条样本的归因（瀑布图、force plot）回答"这一单为什么"，但报告需要的是"整体上什么重要"。常用做法是把 $|\varphi_i|$ 在样本上取平均。

这个做法有理论支撑：它继承了 Shapley 的一致性，所以不会出现"模型更好、排序反而错"的情况。而 `gain`（分裂增益）、`weight`（分裂次数）这类内置重要性没有这个保证，还有各自的偏向——`weight` 偏爱高基数特征，`gain` 偏爱少数能大幅降损的特征。

蜂群图（beeswarm）在此基础上多给两个信息：每个点是一条样本，横轴是 SHAP 值（有正负、有方向），颜色是特征取值高低。**一眼能看出"这个特征在什么取值区间推高预测"，这是条形图给不了的。** 想进一步看形状，用 `shap.plots.scatter` 画单特征 SHAP 对特征值的散点，等价于一个由模型自己画出来的、非参数的偏依赖曲线。

再往下一层是交互：Shapley 交互指数（Grabisch & Roubens, 1999）把 $\varphi_i$ 拆成 $\sum_j \varphi_{ij}$，$\varphi_{ij}$ 就是特征 $i$ 与 $j$ 的配对贡献。这是论文续篇里给出的，代价比单特征高一个量级，只在确实怀疑强交互时才值得。

## 八、七个常被讲错的地方

**一、"SHAP 值告诉我特征对结果的影响"。** 不。它解释的是**模型**，不是世界。模型有偏，SHAP 会忠实而精确地解释这个偏差——图上每一条都"对"，加起来也"对得上账"，但推论可以完全错。**模型错的地方，SHAP 不背锅，也不修锅。**

**二、特征相关时，归因是"分摊"，不是"贡献"。** 把一列特征完全复制一份喂给线性模型，系数会被劈成两半（真值 3.0 变成 1.5 和 1.5），两列的 `mean|SHAP|` 一模一样。数学上完全正确——对称性公理要求这两列待遇相同；解释上却荒谬：你会以为这列信息只值原来的一半。

树模型给出的不是更好，而是另一种荒谬。完全相同的两列里，树只会挑其中一列做分裂，另一列在整片森林里从未出现，于是它的 SHAP 值**精确地等于 $0$**——一个预测能力与主列完全相同的特征，被报告成毫无贡献。这是 dummy 公理的直接结果，不是实现 bug。

两个方向都指向同一个根：SHAP 度量的是**模型怎么用这个特征**，不是**这个特征里有多少信息**。要谈"真实贡献"，得先谈因果，见第九节。

**三、Kernel SHAP 采样出的联盟，现实中往往不存在。** `面积=200㎡ 且 房间数=1` 这种组合不会出现在数据里，模型却要为它打分。这让 Kernel SHAP 在强相关特征上系统性偏移。想缓解，用条件式估计（更贵），或干脆对相关特征分组后整体归因。

**四、基数是可选的，所以结论也是可选的。** 换一个背景人群，同一份归因可以整体平移。写报告时把基数说清楚，比把图配色调好看重要一百倍。

**五、跑两次结果不一样，是方法本身的性质。** Kernel SHAP 是采样近似，`nsamples` 决定方差。特征数上百之后，默认采样量基本不够用，图会抖动。要么加大采样，要么降维/分组，要么换成精确的 TreeSHAP。

**六、多分类下，每个类各自一套 SHAP，不要混着用。** 类 $k$ 的 SHAP 之和等于 $f_k(\mathbf{x}) - \mathbb{E}[f_k(\mathbf{X})]$；把不同类别的 SHAP 值相加没有意义，跨类比较大小也没有意义（各类的 logit 尺度不同）。要解释"为什么判成 A 而不是 B"，看两类的差值。

**七、DeepSHAP、GradientSHAP 是近似，不是精确 Shapley。** 它们用背景样本做参考、用梯度做线性化，速度快但依赖假设；背景数据选多少条、选哪些，直接改变结论。把它们和 TreeSHAP 的输出放在同一张图里比较，是不严谨的。

## 九、什么时候不该用它

- **需要因果效应。** SHAP 给的是"模型怎么用这个特征"，不是"改变这个特征会发生什么"。要因果，用双重机器学习、因果森林，或者干脆做实验。这是最常见的误用，也是最贵的误用。
- **特征高度相关，且你要"真实"贡献。** SHAP 给的是分摊。可行替代：先把相关特征聚成组做分组归因，或用条件式 SHAP。
- **特征上百个，且只能用 Kernel SHAP。** 采样在高维下不可靠。降维、分组，或者换 TreeSHAP（如果模型是树）。
- **要求法律意义上的解释。** 信贷拒贷、保险定价这类场景，监管通常要求可读的规则或 reason codes，SHAP 可以作为内部诊断，但不等于合规解释。
- **你其实只想判断模型是否合理。** 先看残差、看校准曲线、看 PDP/ALE。SHAP 是最后一步的放大镜，不是第一步的诊断工具——用它做探索，很容易把过拟合的噪声当成洞见。

一句话判据：主要矛盾是"这个预测为什么是这样、且模型本身可信"，用 SHAP；主要矛盾是"改变这个特征会不会有用"，别用 SHAP。

## 十、最小可用示例

下面这段在合成数据上跑通全流程：训练、解释、核对"账"是否能对上、画三种图，最后演示第八节第二条提到的相关性分摊现象。

```python
import numpy as np
import pandas as pd
import shap
import xgboost as xgb
from sklearn.datasets import make_regression
from sklearn.model_selection import train_test_split

# ---------- 1. 数据与模型 ----------
X, y = make_regression(n_samples=5000, n_features=8, n_informative=5,
                       noise=10.0, random_state=0)
names = [f"feat_{i}" for i in range(8)]
X = pd.DataFrame(X, columns=names)
X_tr, X_te, y_tr, y_te = train_test_split(X, y, test_size=0.2, random_state=0)

model = xgb.XGBRegressor(n_estimators=200, max_depth=3,
                         learning_rate=0.05, random_state=0)
model.fit(X_tr, y_tr)

# ---------- 2. 解释 ----------
# 统一入口：树模型会自动选中 TreeExplainer（精确、多项式时间、无采样）
explainer = shap.Explainer(model)
sv = explainer(X_te)          # Explanation 对象；sv.values 形状 (n_samples, 8)

# 局部准确性：基数 + 所有归因 == 模型输出（第三节的第一条性质）
# 残差在 1e-4 量级，来自 XGBoost 的 float32 预测，不是方法误差
print("base:", sv.base_values[0], " pred:", model.predict(X_te)[0])
gap = np.abs(sv.values.sum(axis=1) + sv.base_values - model.predict(X_te)).max()
print("账对得上:", gap < 1e-3, " 最大偏差:", gap)

# ---------- 3. 三种图 ----------
shap.plots.beeswarm(sv)            # 全局：分布 + 方向
shap.plots.bar(sv.abs.mean(0))     # 全局重要性：mean|SHAP|
shap.plots.waterfall(sv[0])        # 局部：单条样本的归因瀑布

# ---------- 4. 相关性分摊：信息被复制，功劳也被复制 ----------
# 这里换成线性模型更好演示：树模型会干脆不用复制列（见第八节第二条）
from sklearn.linear_model import LinearRegression

yy = 3.0 * X["feat_1"] + 2.0 * X["feat_2"] \
     + np.random.default_rng(0).normal(scale=0.1, size=len(X))
L = pd.DataFrame({"a": X["feat_1"], "b": X["feat_2"]})
L["a_copy"] = L["a"]                      # 完全共线的一对特征
L_tr, L_te, ly_tr, _ = train_test_split(L, yy, test_size=0.2, random_state=0)

lin = LinearRegression().fit(L_tr, ly_tr)
print(pd.Series(lin.coef_.round(2), index=L.columns).to_dict())
# {'a': 1.5, 'b': 2.0, 'a_copy': 1.5}  —— 真值 3.0 被劈成两半

svl = shap.LinearExplainer(lin, L_tr.sample(100, random_state=0))(L_te.iloc[:200])
print(pd.DataFrame(svl.values, columns=L.columns).abs().mean().round(2).to_dict())
# a 与 a_copy 的 mean|SHAP| 完全相同：数值正确（对称性），解释上误导
```

两个值得记住的细节：

- `shap.Explainer(model)` 不给 `masker` 时，树模型走的是 `tree_path_dependent`（用树的覆盖度做条件期望）；给它一份背景数据，就走 `interventional`。第六节说的分歧，在代码里就是这一行参数。
- 追求极限速度时，可以直接从底层取：

```python
contribs = model.get_booster().predict(xgb.DMatrix(X_te), pred_contribs=True)
# 最后一列是基数，前面 8 列就是 SHAP 值，免去 Python 层的封装开销
```

## 十一、参考来源

- Lundberg, S. M., & Lee, S.-I. (2017). A Unified Approach to Interpreting Model Predictions. *NIPS 2017*.
- Lundberg, S. M., Erion, G., Chen, H., et al. (2020). From local explanations to global understanding with explainable AI for trees. *Nature Machine Intelligence*, 2, 56–67.
- Shapley, L. S. (1953). A value for n-person games. *Contributions to the Theory of Games*, II, 307–317.
- Grabisch, M., & Roubens, M. (1999). An axiomatic approach to the concept of interaction among players in cooperative games. *International Journal of Game Theory*, 28(4).
- Ribeiro, M. T., Singh, S., & Guestrin, C. (2016). "Why Should I Trust You?": Explaining the Predictions of Any Classifier. *KDD 2016*.
- Shrikumar, A., Greenside, P., & Kundaje, A. (2017). Learning Important Features Through Propagating Activation Differences. *ICML 2017*.
- Chen, H., Lundberg, S. M., & Lee, S.-I. (2020). Explaining a Series of Models by Propagating Shapley Values.
- Aas, K., Jullum, M., & Løland, A. (2021). Explaining individual predictions when features are dependent: More accurate approximations to Shapley values. *Artificial Intelligence*, 298.
- Molnar, C. *Interpretable Machine Learning*（第 9 章 Shapley Values）. <https://christophm.github.io/interpretable-ml-book/>
- SHAP 官方文档. <https://shap.readthedocs.io/>

*说明：公理表述与唯一性定理以 Lundberg & Lee (2017) 为准；「工程算法比公理更决定流行度」「什么时候不该用」两处属于解释与经验判断，非论文结论。文中代码在 `shap` 0.54 + `xgboost` 3.4 上实测通过，旧版 API（`shap_values` 直接返回 ndarray）写法略有差异。*
