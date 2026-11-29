
# Gradient Boosting and XGBoost

> [!abstract] Big idea
> Build a strong predictor by adding many small decision trees **sequentially**. Each new tree is trained to correct what the current ensemble still gets wrong. Gradient boosting generalizes “correct the residuals” by following the negative gradient of a chosen loss function. XGBoost is a highly regularized, optimized implementation of this idea.

## 1. Start from a single decision tree
A decision tree repeatedly asks questions such as:

- Is `age < 35`?
- Is `income > 50,000`?
- Is `account_age < 3 months`?

Each terminal node (leaf) produces a prediction. For regression, a leaf might predict the average target value among the training examples in that leaf. For classification, it might predict a class probability or a score that is later converted into a probability.

### Why not simply grow one enormous tree?
A deep tree can fit complicated patterns, but it is often unstable and prone to overfitting:

- A small change in training data can change early splits and therefore much of the tree.
- Deep leaves may contain very few observations.
- The tree can memorize noise and outliers.
- A shallow tree is stable but may underfit.

Ensemble methods address this by combining several trees.

> [!question] Cross-question
> If a depth-1 tree—one split and two leaves—is weak, why might hundreds of such weak trees become powerful?

**Expected direction:** Different trees can contribute different small pieces of the pattern. Their combined output can represent a much more complex function.

---

## 2. Ensemble learning: bagging versus boosting

### Bagging

Bagging trains multiple models mostly **independently** on resampled data, then averages or votes.

Random forest adds randomness in both:

- rows: bootstrap samples;
- features: only a random subset is considered at each split.

Its main effect is often to reduce **variance**.

### Boosting

Boosting trains models **sequentially**:

1. Train a small model.
2. Examine what the current ensemble gets wrong.
3. Train the next model to improve those mistakes.
4. Add the new model to the ensemble.
5. Repeat.

Its main effect is often to reduce **bias**, although regularization is still needed to control variance.

| Property | Bagging / Random Forest | Boosting |
|---|---|---|
| Relationship between trees | Mostly independent | Sequential and dependent |
| Can train trees in parallel? | Largely yes | Not across boosting rounds |
| Combination | Average or vote | Weighted sum |
| Each new tree focuses on | A resampled view of the data | Remaining error of the ensemble |
| Typical tree size | Often deeper | Usually shallow |
| Main intuition | Average unstable models | Correct mistakes step by step |
| Noise sensitivity | Usually moderate | Can be higher without regularization |

> [!question] Cross-question
> A random forest contains 500 trees. A boosted model also contains 500 trees. Are the 300th trees solving the same kind of task?

**Answer:** No. In a random forest, the 300th tree is another largely independent predictor. In boosting, the 300th tree is trained in the context of the first 299 and tries to improve the current ensemble.

---

## 3. The core intuition: a team editing a draft

Imagine a team writing an answer:

- The first person writes a rough draft.
- The second person does not start over; they add corrections.
- The third person sees the revised draft and fixes what remains.
- Each editor is constrained to make only a small change.

The final answer is:

$$
\text{final draft}
= \text{initial draft}
+ \text{correction}_1
+ \text{correction}_2
+ \cdots
$$

Likewise, a boosted model is an **additive model**:

$$
F_M(x) = F_0(x) + \sum_{m=1}^{M} \eta\,h_m(x)
$$

where:

- $F_0(x)$ is the initial prediction;
- $h_m(x)$ is the $m$-th small tree;
- $M$ is the number of boosting rounds;
- $\eta$ is the learning rate, also called shrinkage;
- $F_M(x)$ is the final raw prediction or score.

Each tree is a correction function. The learning rate controls how much of that correction we accept.

### Why small steps?

Suppose a new tree suggests a correction of $+10$.

- With $\eta=1$, add all $10$.
- With $\eta=0.1$, add only $1$.

Small steps are slower, but often generalize better because the model is less likely to overreact to one tree.

> [!tip] Teaching analogy
> “Many cautious edits” usually beat “a few dramatic rewrites.” This is the intuition behind a small learning rate and more trees.

---

## 4. Gradient boosting for regression: fitting residuals

Begin with squared-error regression because the mathematics becomes concrete.

Given training data $(x_i,y_i)$, use the loss

$$
L(y_i,F(x_i)) = \frac{1}{2}(y_i-F(x_i))^2.
$$

The factor $\tfrac12$ is included only because it makes the derivative cleaner.

### Step 1: initialize the model

Choose the constant prediction that minimizes total squared error:

$$
F_0(x)
= \arg\min_c \sum_{i=1}^{n}\frac12(y_i-c)^2
= \bar y.
$$

So the initial prediction for every row is the mean target.

### Step 2: calculate residuals

At boosting round $m$, the residual for example $i$ is

$$
r_{im}=y_i-F_{m-1}(x_i).
$$

It answers: **How far is the current prediction from the correct answer, and in which direction?**

- Positive residual: prediction is too low.
- Negative residual: prediction is too high.
- Near-zero residual: prediction is already close.

### Step 3: fit a small tree to the residuals

Train $h_m(x)$ so that

$$
h_m(x_i) \approx r_{im}.
$$

This tree learns systematic patterns in the current errors. For example:

- The model underpredicts expensive houses with large floor area.
- It overpredicts small old houses far from the city.

### Step 4: update the ensemble

$$
F_m(x)=F_{m-1}(x)+\eta h_m(x).
$$

Then recompute errors and repeat.

### Tiny numerical example

Suppose the targets are:

$$
y=[10,20,30].
$$

The initial prediction is the mean:

$$
F_0(x)=20.
$$

| Row | Target $y_i$ | Initial prediction | Residual $y_i-F_0(x_i)$ |
|---:|---:|---:|---:|
| 1 | 10 | 20 | -10 |
| 2 | 20 | 20 | 0 |
| 3 | 30 | 20 | +10 |

Imagine the first tree predicts corrections $[-8,0,+8]$. With $\eta=0.5$:

$$
F_1 = [20,20,20] + 0.5[-8,0,8] = [16,20,24].
$$

New residuals are:

$$
[-6,0,+6].
$$

The errors have become smaller, but one tree did not have to solve the entire problem.

> [!question] Cross-question
> If the first correction tree perfectly predicts the residuals and $\eta=1$, what happens to training error under squared loss?

**Answer:** It becomes zero on the training set. This is not necessarily good—perfectly fitting residuals may mean fitting noise.

---

## 5. Why “gradient” boosting?

Residual fitting seems tied to squared error. Gradient boosting extends the same idea to any suitable differentiable loss.

We want to minimize empirical risk:

$$
\mathcal{L}(F)=\sum_{i=1}^{n}L(y_i,F(x_i)).
$$

Ordinary gradient descent updates a parameter vector in the direction opposite the gradient. Gradient boosting performs a similar operation, but it updates a **function** by adding a tree.

At round $m$, compute the negative gradient for every training example:

$$
r_{im}
=-
\left[
\frac{\partial L(y_i,F(x_i))}{\partial F(x_i)}
\right]_{F=F_{m-1}}.
$$

These values are called **pseudo-residuals**. Fit the next tree to them, then update:

$$
F_m(x)=F_{m-1}(x)+\eta\,\rho_m h_m(x),
$$

where $\rho_m$ may be chosen by line search to determine the best step size. Some implementations instead optimize a separate value for each leaf.

### Squared error is a special case

For

$$
L(y,F)=\frac12(y-F)^2,
$$

the derivative is

$$
\frac{\partial L}{\partial F}=F-y.
$$

Therefore, the negative gradient is

$$
-\frac{\partial L}{\partial F}=y-F,
$$

which is exactly the ordinary residual.

> [!important] Key connection
> A residual is not an arbitrary trick. Under squared error, it is the direction that most rapidly reduces loss. “Fit the residuals” is a special case of “fit the negative gradient.”

### Function-space view

In parameter-based gradient descent:

$$
\theta_m=\theta_{m-1}-\eta\nabla_\theta \mathcal L.
$$

In gradient boosting:

$$
F_m=F_{m-1}+\eta h_m,
$$

where $h_m$ is trained to approximate the negative gradient. The new tree acts as an available step direction in function space.

---

## 6. Binary classification intuition

For binary classification, the ensemble usually produces a raw score (logit) $F(x)$ rather than directly predicting a label.

Convert the score to a probability with the sigmoid function:

$$
p(x)=\sigma(F(x))=\frac{1}{1+e^{-F(x)}}.
$$

Using binary cross-entropy/log loss,

$$
L(y,F)=-\left[y\log p+(1-y)\log(1-p)\right].
$$

The derivative with respect to the raw score is

$$
\frac{\partial L}{\partial F}=p-y.
$$

Therefore the negative gradient is

$$
y-p.
$$

Interpretation:

- If $y=1$ but $p=0.2$, then $y-p=0.8$: strongly push the score upward.
- If $y=0$ but $p=0.9$, then $y-p=-0.9$: strongly push it downward.
- If $y=1$ and $p=0.98$, then $y-p=0.02$: only a small correction is needed.

### Initial score for binary classification

If the positive-class rate is $\bar y$, the best constant probability is $\bar y$. The corresponding initial raw score is the log-odds:

$$
F_0=\log\left(\frac{\bar y}{1-\bar y}\right).
$$

> [!question] Cross-question
> Why do we add trees to the raw score rather than directly adding numbers to a probability?

**Expected direction:** A probability must remain in $[0,1]$, whereas the raw score can take any real value. The sigmoid safely maps the final score back to a valid probability.

---

## 7. Generic gradient boosting methodology

Given a differentiable loss $L$:

1. **Initialize** with the best constant model:

   $$
   F_0(x)=\arg\min_c\sum_{i=1}^{n}L(y_i,c).
   $$

2. For $m=1,\ldots,M$:

   1. Compute pseudo-residuals:

      $$
      r_{im}=-\left[\frac{\partial L(y_i,F(x_i))}{\partial F(x_i)}\right]_{F=F_{m-1}}.
      $$

   2. Fit a small regression tree $h_m(x)$ to $(x_i,r_{im})$.
   3. Determine a step size, globally or per leaf.
   4. Update:

      $$
      F_m(x)=F_{m-1}(x)+\eta\rho_mh_m(x).
      $$

3. Return $F_M(x)$.

### What each component controls

| Component | Role |
|---|---|
| Loss function | Defines what “wrong” means |
| Tree learner | Finds feature regions sharing similar correction needs |
| Learning rate | Scales each correction |
| Number of trees | Determines how many correction rounds are allowed |
| Tree constraints | Limit the complexity of each correction |
| Early stopping | Stops when validation improvement ends |

---

## 8. From gradient boosting to XGBoost

**XGBoost** means **Extreme Gradient Boosting**. It is not a completely different family of model; it is a powerful, regularized system for gradient-boosted decision trees.

Important ideas include:

- first- and second-order derivative information;
- an explicit regularized objective;
- optimized split scoring;
- row and feature subsampling;
- shrinkage;
- handling of sparse and missing values;
- efficient histogram/quantile-based tree construction in common configurations;
- parallel work within tree construction, although boosting rounds remain sequential;
- engineering for speed, memory efficiency, and scalability.

> [!warning] Common misconception
> XGBoost does not generally train all trees in parallel. Tree $m$ depends on the ensemble from rounds $1$ through $m-1$. Work **within** a round—such as evaluating candidate splits—can be parallelized.

---

## 9. The XGBoost objective

At boosting round $t$, add a new tree $f_t$:

$$
\hat y_i^{(t)}=\hat y_i^{(t-1)}+f_t(x_i).
$$

XGBoost minimizes an objective containing training loss and model complexity:

$$
\mathrm{Obj}^{(t)}
=\sum_{i=1}^{n}L\left(y_i,\hat y_i^{(t-1)}+f_t(x_i)\right)
+\Omega(f_t).
$$

A common tree regularizer is

$$
\Omega(f)=\gamma T+\frac{\lambda}{2}\sum_{j=1}^{T}w_j^2,
$$

where:

- $T$ is the number of leaves;
- $w_j$ is the score/value assigned to leaf $j$;
- $\gamma$ penalizes creating additional leaves;
- $\lambda$ is L2 regularization on leaf weights.

Some configurations also use L1 regularization:

$$
+\alpha\sum_{j=1}^{T}|w_j|.
$$

### Intuition for the regularization terms

- More leaves make a more complicated tree, so $\gamma T$ charges a complexity cost.
- Large leaf scores create aggressive corrections, so the L2 term discourages extreme updates.
- L1 regularization can push weak leaf contributions toward zero.

The model must earn enough loss reduction to justify extra complexity.

---

## 10. Why XGBoost uses second-order information

Let

$$
g_i=\frac{\partial L(y_i,\hat y_i)}{\partial \hat y_i}
\quad\text{and}\quad
h_i=\frac{\partial^2 L(y_i,\hat y_i)}{\partial \hat y_i^2}.
$$

Here:

- $g_i$ is the gradient: direction and strength of error;
- $h_i$ is the Hessian term: local curvature of the loss.

Use a second-order Taylor approximation around the current prediction:

$$
L(y_i,\hat y_i+f_t(x_i))
\approx
L(y_i,\hat y_i)
+g_i f_t(x_i)
+\frac12h_i f_t(x_i)^2.
$$

Ignoring constants that do not depend on the new tree gives:

$$
\widetilde{\mathrm{Obj}}^{(t)}
=\sum_{i=1}^{n}
\left[g_i f_t(x_i)+\frac12 h_i f_t(x_i)^2\right]
+\Omega(f_t).
$$

### Intuition

A first derivative says which way is downhill. A second derivative describes how sharply the surface curves. Using both provides a more informed local approximation of how a candidate update changes the loss.

---

## 11. Optimal leaf weights

Suppose a fixed tree structure assigns examples to leaves. Let $I_j$ be the set of examples in leaf $j$. Define:

$$
G_j=\sum_{i\in I_j}g_i,
\qquad
H_j=\sum_{i\in I_j}h_i.
$$

For a leaf with weight $w_j$, its approximate contribution is

$$
G_jw_j+\frac12(H_j+\lambda)w_j^2.
$$

Differentiate with respect to $w_j$ and set the derivative to zero:

$$
G_j+(H_j+\lambda)w_j=0.
$$

Therefore the optimal leaf weight is

$$
w_j^*=-\frac{G_j}{H_j+\lambda}.
$$

Interpretation:

- A large accumulated gradient $|G_j|$ calls for a stronger correction.
- A large $H_j$ makes the update more conservative.
- Increasing $\lambda$ shrinks the leaf weight toward zero.

Substituting optimal weights back into the objective produces the quality score for a fixed tree:

$$
\mathrm{Score}
=-\frac12\sum_{j=1}^{T}\frac{G_j^2}{H_j+\lambda}+\gamma T.
$$

Lower objective is better; equivalent implementations often express improvement as a positive gain.

---

## 12. Split gain in XGBoost

Consider splitting one parent leaf into left and right children. Let $(G_L,H_L)$ and $(G_R,H_R)$ be their gradient and Hessian sums. The gain is

$$
\mathrm{Gain}
=\frac12
\left[
\frac{G_L^2}{H_L+\lambda}
+\frac{G_R^2}{H_R+\lambda}
-\frac{(G_L+G_R)^2}{H_L+H_R+\lambda}
\right]
-\gamma.
$$

### Read the equation in words

$$
\text{gain}
=\text{quality of left child}
+\text{quality of right child}
-\text{quality before split}
-\text{cost of extra complexity}.
$$

If gain is not sufficiently positive, the split is not worthwhile.

> [!question] Cross-question
> If increasing $\gamma$ makes every candidate split pay a larger cost, what happens to the trees?

**Answer:** Fewer splits are accepted, so trees tend to be simpler.

---

## 13. Important hyperparameters and their intuition

### `n_estimators` / boosting rounds

Number of trees added.

- Too few: underfitting.
- Too many: can overfit and increases compute.
- Choose with validation and early stopping, not training error alone.

### `learning_rate` / `eta`

Scales each tree’s contribution.

- Smaller values usually need more trees.
- Smaller steps often improve generalization.
- Extremely small values may be unnecessarily slow.

The learning rate and number of trees must be tuned together.

### `max_depth`

Maximum tree depth.

- Small depth: learns low-order interactions, smoother model.
- Large depth: learns complex interactions but can memorize.

A tree of depth $d$ can, roughly, represent interactions involving up to $d$ sequential split decisions, though the practical interpretation is not exact.

### `min_child_weight`

Requires a minimum sum of Hessian weights in a child.

- Larger value makes splitting more conservative.
- Helps prevent leaves based on too little effective evidence.
- It is not always literally a minimum row count.

### `gamma` / `min_split_loss`

Minimum objective improvement required for a split.

- Larger value produces fewer splits.
- Acts like a pruning/complexity control.

### `subsample`

Fraction of training rows used in each boosting round.

- Below 1 introduces randomness.
- Can reduce overfitting and computation.
- Too low can make training unstable or discard too much signal.

### `colsample_bytree`, `colsample_bylevel`, `colsample_bynode`

Fractions of features available at different stages.

- Reduce correlation among trees/splits.
- Can improve generalization and speed.
- Too much feature sampling can hide important predictors.

### `reg_lambda`

L2 regularization on leaf weights.

- Shrinks large leaf outputs.
- Larger values make corrections more conservative.

### `reg_alpha`

L1 regularization on leaf weights.

- Encourages sparse or zero-ish leaf contributions.
- Can help when the model is overly complex.

### `early_stopping_rounds`

Stop after the validation metric has failed to improve for a chosen number of rounds.

- Helps estimate an appropriate number of trees.
- Requires a validation set that was not used to fit the trees.
- The test set should not be repeatedly consulted for early stopping or tuning.

### Class-imbalance parameters

`scale_pos_weight` can give more weight to positive examples in binary classification. A commonly tried starting point is

$$
\frac{\text{number of negative examples}}{\text{number of positive examples}},
$$

but this is a heuristic, not a universal optimum. Select it using the real business cost and validation metric.

---

## 14. Bias–variance view

### Sources of bias

- Too few trees.
- Trees that are too shallow for the interactions present.
- Learning rate so small that the allotted rounds cannot learn enough.
- Excessive regularization.

### Sources of variance / overfitting

- Too many rounds without early stopping.
- Trees that are too deep.
- Leaves with too few observations or too little Hessian mass.
- Large learning rate.
- Little regularization.
- Leakage, noisy labels, and fitting outliers.

### Common balancing pattern

Use:

- shallow or moderately sized trees;
- a modest learning rate;
- enough rounds;
- row/feature subsampling;
- regularization;
- validation-based early stopping.

> [!question] Cross-question
> Training loss keeps decreasing, but validation loss begins rising. Should we add more trees because training is improving?

**Answer:** No. This is evidence of overfitting. Keep the iteration with the best validation performance.

---

## 15. Assumptions: fewer does not mean none

Tree boosting does **not** require the classic assumptions of ordinary linear regression such as:

- a linear relationship between features and target;
- normally distributed predictors;
- normally distributed residuals for point prediction;
- equal error variance for ordinary point prediction;
- no interaction terms unless manually specified.

Trees naturally learn nonlinear thresholds and interactions. But practical assumptions remain.

### 15.1 Representative and sufficiently large training data

Training and future data should come from similar enough processes. If customer behavior, sensor calibration, policy, or product design changes, performance can degrade.

### 15.2 Independent prediction units—or validation that respects dependence

Boosted trees can be trained on correlated rows, but random train/test splitting may give misleading results when rows are grouped or ordered:

- multiple visits from the same patient;
- transactions from the same customer;
- observations over time;
- nearby spatial measurements.

Use group-aware, time-aware, or spatial validation when needed.

### 15.3 A meaningful loss and metric

The training objective must reflect the task. The model optimizes what you specify, not necessarily what the organization actually values.

Examples:

- Squared error strongly penalizes large regression errors.
- Logistic loss optimizes probabilistic classification fit.
- AUC measures ranking, not probability calibration.
- Accuracy can be misleading with severe class imbalance.

### 15.4 Features available at prediction time

Every input used in training must be obtainable at the moment a prediction will be made. Otherwise there is data leakage.

### 15.5 Stable labels and reasonable label quality

Boosting can aggressively learn systematic label errors and noise. More trees cannot rescue an incorrectly defined target.

### 15.6 Interpolation is safer than extrapolation

Tree predictions are piecewise constant within leaves. Trees usually do not extrapolate smooth numeric trends well beyond the observed feature range.

Example: if sales increase approximately linearly with advertising spend, a tree ensemble may model the observed range well but cannot be trusted to continue that line far beyond the largest training value.

### 15.7 Enough evidence in local regions

Complex trees assume that fine-grained subgroups contain useful, repeatable patterns. Minimum-child constraints and regularization protect against tiny, unreliable regions.

### 15.8 The data-generating process is compatible with additive corrections

The final model is a sum of tree functions. This is highly expressive, but its success still depends on being able to approximate the relevant signal with a finite set of tree-based corrections.

> [!important] Better phrasing
> Say “XGBoost makes fewer **parametric** assumptions” rather than “XGBoost makes no assumptions.”

---

## 16. Merits

### Strong performance on tabular data

Gradient-boosted trees are often excellent for structured data containing numeric, binary, ordinal, and appropriately encoded categorical information.

### Learns nonlinear relationships

No polynomial terms are required to learn thresholds, saturation, or piecewise effects.

### Learns interactions automatically

A path such as

`income > threshold` → `age < threshold` → `region = category`

represents an interaction without manually creating a product term.

### Limited preprocessing for numeric features

Trees usually do not require feature standardization. Splits depend on order and thresholds, so changing kilograms to grams does not fundamentally change the available partitions.

### Flexible losses

The gradient boosting framework supports regression, classification, ranking, count outcomes, survival-related objectives, and custom differentiable objectives, subject to implementation support.

### Built-in regularization in XGBoost

Shrinkage, tree constraints, row/column subsampling, and leaf penalties offer several ways to control complexity.

### Handles missing/sparse patterns in implementation-aware ways

XGBoost can learn a default direction for missing values at splits. This is useful, but missingness should still be understood; it may encode a process artifact or future leakage.

### Useful diagnostics

Feature importance, partial dependence, permutation importance, and SHAP values can help investigate behavior—though none automatically proves causality.

---

## 17. Demerits and failure modes

### More tuning complexity

Learning rate, number of trees, depth, child constraints, sampling, and regularization interact. Defaults are a baseline, not a guarantee.

### Sequential training

Later trees depend on earlier predictions, limiting parallelism across boosting rounds.

### Can overfit noise

Boosting repeatedly focuses on remaining errors. Eventually, the remaining “signal” may be label noise, outliers, or accidental quirks.

### Less interpretable than a single tree

Hundreds of trees cannot be summarized with one path. Post-hoc explanations can help but do not make the model intrinsically simple.

### Poor extrapolation

Tree ensembles are generally not ideal when reliable prediction far beyond the training range is essential.

### Probability calibration may be imperfect

Good ranking does not guarantee that predicted probabilities correspond to observed frequencies. Check calibration curves and metrics such as log loss or Brier score; calibrate on separate data if needed.

### High-cardinality categoricals need care

One-hot encoding can create many features. Target encoding can leak information if not performed inside training folds. Native categorical support varies by library, version, and configuration.

### Importance can mislead

Split-based feature importance may favor variables with many possible split points. Correlated features can share or mask importance. Use multiple diagnostics and domain knowledge.

### Computational and memory cost

Large datasets, deep trees, many rounds, and wide feature matrices can be expensive.

### Vulnerable to leakage and distribution shift

High-capacity models often exploit tiny leaked signals extremely well, making flawed validation appear spectacular.

---

## 18. A disciplined modeling methodology

### 18.1 Define the prediction moment and target

Write down:

- What exactly is predicted?
- At what moment is the prediction made?
- Which features exist at that moment?
- What error is most costly?

This prevents many leakage and metric mistakes.

### 18.2 Split before learning from the data

Create train, validation, and test sets before target-dependent transformations.

- Use a time split for future prediction.
- Use a group split when entities repeat.
- Stratify classification splits when appropriate.
- Keep the test set untouched until final evaluation.

### 18.3 Establish simple baselines

Compare against:

- mean/median predictor for regression;
- majority class or prevalence-based probabilities for classification;
- linear/logistic regression;
- a single tree;
- often a random forest.

A sophisticated model that barely beats a simple baseline may not justify the added complexity.

### 18.4 Build a leakage-safe preprocessing pipeline

- Learn imputations and encodings only from training folds.
- Avoid target encoding on the full dataset.
- Track feature availability at prediction time.
- Scaling is usually unnecessary for trees, though a shared pipeline may include it for other models.

### 18.5 Train a conservative first model

Start with:

- modest tree depth;
- a moderate/small learning rate;
- more maximum rounds than likely needed;
- early stopping on validation data;
- a task-appropriate metric.

### 18.6 Tune in an intelligible order

One reasonable order is:

1. Choose validation strategy and metric.
2. Set broad tree complexity (`max_depth`, `min_child_weight`).
3. Tune row and column subsampling.
4. Tune regularization (`gamma`, `reg_alpha`, `reg_lambda`).
5. Reduce learning rate and allow more rounds.
6. Confirm stability across folds/seeds when practical.

This is a heuristic workflow, not a mathematical requirement.

### 18.7 Diagnose, not just score

Inspect:

- training versus validation learning curves;
- errors by important subgroups;
- confusion matrix or residual distribution;
- calibration for probabilities;
- performance under time or domain shift;
- feature leakage;
- explanation stability across folds.

### 18.8 Evaluate once on the held-out test set

If the test result causes further tuning, it has become another validation set. A new untouched test set is then needed for an unbiased final estimate.

### 18.9 Monitor after deployment

Monitor:

- feature drift;
- prediction drift;
- missing-value patterns;
- delayed ground-truth metrics;
- calibration;
- subgroup performance;
- latency and resource use.

---

## 19. Missing values and categorical features

### Missing values

At a candidate split, XGBoost can learn which branch missing values should follow based on training loss reduction. This provides convenient missing-value handling.

But ask:

- Does missing mean “not measured,” “not applicable,” or “system failed”?
- Will the same missingness mechanism exist in production?
- Did the value become missing only after an outcome occurred?

Missingness may itself carry signal, but it can also carry leakage.

### Categorical features

Possible approaches include:

- one-hot encoding;
- ordinal encoding when a true order exists;
- leakage-safe target or frequency encoding;
- native categorical handling when supported and correctly configured.

Never assign arbitrary numeric codes such as red = 1, blue = 2, green = 3 and assume the tree will treat them as unordered categories. Threshold splits impose artificial groupings such as “code < 2.5.”

> [!question] Cross-question
> Why does one-hot encoding not need standardization for a tree model?

**Answer:** A binary indicator already has only two ordered values, and tree splitting depends on partitions rather than distance magnitude.

---

## 20. Choosing metrics

### Regression

| Metric | Useful when | Caution |
|---|---|---|
| MAE | Absolute error has linear cost; robustness matters | Less sensitive to rare large errors |
| RMSE | Large errors are especially costly | Sensitive to outliers |
| $R^2$ | Relative variance explained is useful | Can hide operational error magnitude |
| RMSLE / log-based metrics | Relative errors matter and target is nonnegative | Must handle zeros/domain carefully |

### Classification

| Metric | Useful when | Caution |
|---|---|---|
| Accuracy | Classes and costs are fairly balanced | Misleading under imbalance |
| Precision | False positives are costly | Ignores many aspects of false negatives |
| Recall | False negatives are costly | Can be increased by predicting more positives |
| F1 | Need a precision–recall balance | Ignores true negatives |
| ROC AUC | Overall ranking across thresholds | Can look strong under severe imbalance |
| PR AUC | Positive class is rare and important | Baseline depends on prevalence |
| Log loss | Probability quality matters | Strongly penalizes confident wrong predictions |
| Brier score | Probability accuracy/calibration matters | Mixes calibration and refinement |

Training objective and evaluation metric can differ, but they should not contradict the real goal.

---

## 21. Comparison with related algorithms

| Model | Main idea | Typical strengths | Typical weaknesses |
|---|---|---|---|
| Single decision tree | Recursive feature splits | Simple, visual, nonlinear | Unstable; often lower accuracy |
| Random forest | Average many randomized trees | Robust baseline; low tuning burden; parallelizable | Larger models; can be less accurate than boosting on some tabular tasks |
| AdaBoost | Increase focus/weight on misclassified examples | Historically important; intuitive reweighting | Sensitive to noise/outliers; less flexible than modern GBDTs |
| Gradient boosting | Fit negative gradients of a loss | Flexible objectives; strong accuracy | Sequential; tuning and overfitting risk |
| XGBoost | Regularized, second-order gradient-boosted trees | Strong tabular performance; efficient; many controls | Many hyperparameters; less transparent |

### AdaBoost versus gradient boosting

AdaBoost is often explained as changing **example weights**, causing later weak learners to focus on misclassified examples. Gradient boosting instead fits the negative gradient of a chosen loss. AdaBoost can also be viewed through an additive-loss perspective, but “reweight mistakes” and “fit loss gradients” are useful beginner-level distinctions.

### XGBoost versus gradient boosting

“Gradient boosting” is the general method. “XGBoost” is a specific library/algorithmic system with regularization, second-order optimization, missing/sparse handling, and performance engineering.

---

## 22. Feature importance and explanation

### Built-in split importance

Common variants include:

- **weight/frequency:** how often a feature is used in splits;
- **gain:** average or total objective improvement from its splits;
- **cover:** amount of data/effective Hessian mass affected.

These answer different questions and may rank features differently.

### Permutation importance

Shuffle one feature in validation data and measure the performance drop.

- Larger drop suggests greater predictive dependence.
- Correlated features can substitute for each other, hiding importance.
- Use held-out data, not just training data.

### SHAP values

For an individual prediction, SHAP-style explanations allocate the difference between a baseline prediction and the actual prediction across features:

$$
f(x)=\mathbb{E}[f(X)]+\sum_{j=1}^{p}\phi_j.
$$

Here $\phi_j$ is the contribution assigned to feature $j$ under the chosen explanation framework/background distribution.

> [!warning] Prediction is not causation
> A feature can be highly useful for prediction because it is correlated with the outcome, is a proxy for another factor, or even contains leakage. Feature importance does not prove that intervening on the feature changes the outcome.

---

## 23. Common misconceptions

### “Each tree predicts the target.”

Only the ensemble produces the final prediction. Later trees usually predict corrections in gradient/Hessian terms, not the original target directly.

### “Residual means absolute error.”

An ordinary residual is signed: $y-\hat y$. Its sign tells the correction direction.

### “More trees always improve the model.”

Training loss generally decreases, but validation performance may eventually worsen.

### “Trees do not need preprocessing, so data preparation is irrelevant.”

Scaling may be unnecessary, but leakage prevention, feature availability, categorical handling, target construction, group/time splitting, and missingness analysis remain crucial.

### “XGBoost automatically solves imbalance.”

It provides weights and custom objectives, but the practitioner must still choose metrics, thresholds, sampling, and costs.

### “A high AUC means probabilities are accurate.”

AUC evaluates ranking. Calibration evaluates whether, for example, predictions near 0.8 are positive about 80% of the time.

### “Feature importance explains cause.”

It explains predictive use or association under a chosen method—not causal effect.

### “XGBoost is always the best model.”

No model wins universally. Dataset size, modality, noise, deployment constraints, interpretability, extrapolation, and maintenance all matter.

---

## 24. Teaching demo: manually perform two boosting rounds

Use a tiny one-feature regression dataset:

| $x$ | $y$ |
|---:|---:|
| 1 | 4 |
| 2 | 6 |
| 3 | 10 |
| 4 | 12 |

### Initial model

$$
F_0=\bar y=8.
$$

Residuals:

| $x$ | $y$ | $F_0$ | $r_1=y-F_0$ |
|---:|---:|---:|---:|
| 1 | 4 | 8 | -4 |
| 2 | 6 | 8 | -2 |
| 3 | 10 | 8 | +2 |
| 4 | 12 | 8 | +4 |

Fit a stump that splits at $x<2.5$:

- left leaf predicts mean residual $-3$;
- right leaf predicts mean residual $+3$.

With $\eta=0.5$:

- rows on the left receive $-1.5$;
- rows on the right receive $+1.5$.

New predictions:

$$
F_1=[6.5,6.5,9.5,9.5].
$$

New residuals:

$$
r_2=[-2.5,-0.5,+0.5,+2.5].
$$

Now fit another stump to these new residuals. The exercise reveals that:

- the target for each new tree changes every round;
- previous trees are never discarded;
- the ensemble prediction is the sum of the initial prediction and scaled corrections.

> [!question] Ask learners
> Why did we not train the second tree on the original targets $[4,6,10,12]$?

**Answer:** Its role is to improve the current ensemble, so it must learn what remains wrong after the first update.

---

## 25. Suggested in-class cross-questions

### Concept checks

1. What makes boosting sequential?
2. What does a positive residual mean in regression?
3. Why is squared-error residual equal to the negative gradient?
4. Why can a small learning rate require more trees?
5. What happens when trees are too deep?
6. What is the difference between an objective and an evaluation metric?
7. Why should the test set not be used for early stopping?
8. Why can random splitting be wrong for time-series-like data?
9. Does missing-value handling remove the need to understand why values are missing?
10. Why is XGBoost poor at extrapolating far outside the training range?

### “Predict what happens” questions

1. Increase `max_depth` while keeping everything else fixed.
   - Training fit generally improves; overfitting risk and computation increase.
2. Reduce `learning_rate` from 0.3 to 0.03 without increasing rounds.
   - Likely underfitting.
3. Increase `gamma` greatly.
   - Fewer splits; possibly underfitting.
4. Set `subsample` below 1.
   - Adds randomness; may improve generalization but increases variance between runs.
5. Use accuracy for a dataset with 1% positives.
   - A model predicting all negatives gets 99% accuracy yet is useless for finding positives.
6. Fit target encoding before the train/test split.
   - Leakage; evaluation becomes overly optimistic.

### Discussion prompts

- When would a linear model be preferable despite lower validation accuracy?
- When might random forest be preferred over XGBoost?
- Which is worse: a slightly lower AUC or poorly calibrated probabilities? What does the application require?
- If a model uses “hospital ID” heavily, is that meaningful signal, a proxy, or leakage?

---

## 26. Practical checklist

### Before training

- [ ] Define the target and prediction time.
- [ ] Remove post-outcome features.
- [ ] Choose group/time-aware splitting if required.
- [ ] Select a metric aligned with real costs.
- [ ] Establish simple baselines.
- [ ] Inspect class balance, missingness, outliers, and label quality.

### During training

- [ ] Use a validation set or cross-validation.
- [ ] Start with conservative tree complexity.
- [ ] Couple learning rate with number of rounds.
- [ ] Use early stopping.
- [ ] Record random seed and preprocessing.
- [ ] Compare training and validation curves.

### After training

- [ ] Evaluate on untouched test data.
- [ ] Check subgroup performance.
- [ ] Check probability calibration if probabilities matter.
- [ ] Investigate errors, not only aggregate metrics.
- [ ] Treat feature explanations as associations, not causes.
- [ ] Plan drift and performance monitoring.

---

## 27. Compact equation sheet

### Additive ensemble

$$
F_M(x)=F_0(x)+\sum_{m=1}^{M}\eta h_m(x).
$$

### Negative gradient / pseudo-residual

$$
r_{im}=-\left[\frac{\partial L(y_i,F(x_i))}{\partial F(x_i)}\right]_{F=F_{m-1}}.
$$

### Squared-error residual

$$
r_{im}=y_i-F_{m-1}(x_i).
$$

### Binary probability

$$
p(x)=\frac{1}{1+e^{-F(x)}}.
$$

### Binary-log-loss negative gradient

$$
-\frac{\partial L}{\partial F}=y-p.
$$

### XGBoost tree regularization

$$
\Omega(f)=\gamma T+\frac{\lambda}{2}\sum_{j=1}^{T}w_j^2.
$$

### Second-order approximation

$$
\widetilde{\mathrm{Obj}}^{(t)}
=\sum_i\left[g_if_t(x_i)+\frac12h_if_t(x_i)^2\right]+\Omega(f_t).
$$

### Optimal leaf weight

$$
w_j^*=-\frac{G_j}{H_j+\lambda}.
$$

### Split gain

$$
\mathrm{Gain}
=\frac12\left[
\frac{G_L^2}{H_L+\lambda}
+\frac{G_R^2}{H_R+\lambda}
-\frac{(G_L+G_R)^2}{H_L+H_R+\lambda}
\right]-\gamma.
$$

---

## 28. One-minute summary

1. A boosted model is a sum of small trees.
2. Trees are added sequentially to improve the current ensemble.
3. For squared-error regression, new trees fit residuals.
4. More generally, new trees fit negative gradients of the loss.
5. XGBoost uses gradients, Hessians, explicit tree regularization, shrinkage, sampling, and optimized tree construction.
6. Learning rate, number of trees, and tree complexity must be balanced.
7. Early stopping and honest validation are central—not optional extras.
8. XGBoost makes fewer parametric assumptions, but still assumes representative data, meaningful loss/metrics, available features, and a reasonably stable data-generating process.
9. It is powerful for tabular prediction, but weaker for extrapolation and harder to interpret than simple models.
10. Great validation scores do not protect against leakage, shift, poor calibration, or a badly defined target.

---

## 29. Exit ticket

Ask each learner to answer in two or three sentences:

1. Why is gradient boosting called “gradient” boosting?
2. What roles do the learning rate and early stopping play?
3. Name one important assumption or limitation that remains even though boosted trees do not assume linearity.

> [!success] Model answer
> Gradient boosting adds a tree that approximates the negative gradient of the loss, so each round moves predictions in a loss-reducing direction. The learning rate makes each move smaller, while early stopping limits how long the ensemble continues fitting. The method still relies on representative, leakage-free data and usually cannot extrapolate reliably beyond the observed range.

