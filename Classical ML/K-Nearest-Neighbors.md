
> [!abstract] The central idea
> To predict something about a new example, find similar examples whose answers we already know, and combine their answers.
>
> **KNN turns “similar examples tend to have similar outcomes” into a prediction rule.**

## 1. Begin with a familiar decision
Imagine a new student joins a course. You want to predict whether they will prefer **project-based learning** or **theory-based learning**.

You know the preferences of past students. You also know two features for each student:
- How much they enjoy hands-on experimentation.
- How much they enjoy reading mathematical explanations.


## 2. What exactly is KNN?
**K-nearest neighbors** is a supervised learning method. “Supervised” means our reference examples have known target values.

| Term | Meaning | Example |
| --- | --- | --- |
| Example / observation | One row of data | One student |
| Feature | Input used to compare examples | Experimentation score |
| Target | Answer we want to predict | Learning preference |
| Query | New example needing a prediction | New student |
| Neighbor | A stored example close to the query | A similar past student |
| $k$ | Number of neighbors consulted | $k=5$ |

KNN supports two common tasks:

| Task | Target type | How neighbors usually combine |
| --- | --- | --- |
| Classification | A category | Vote for a class |
| Regression | A number | Average their target values |

Examples of classification include identifying a type of flower or a document category. Examples of regression include predicting a numerical rating or a measured quantity.

> [!important] Features and targets have different jobs
> We calculate distances using **features**. We consult the neighbors’ **targets** only after finding the neighbors. Including the target in the distance calculation leaks the answer.

### What does “learning” mean here?
Many models fit coefficients during training. Basic KNN stores the training examples and does most of its work when a query arrives.
- **Instance-based:** predictions refer directly to stored examples.
- **Lazy learning:** much of the computation is deferred until prediction.
- **Non-parametric:** KNN does not assume a fixed finite-dimensional equation such as a straight line for the prediction function.

“Non-parametric” does **not** mean “no settings.” KNN still has hyperparameters such as $k$, the distance metric, and the weighting rule. Its stored representation can grow with the training set.

## 3. Build the method before writing the formula
For one new query:
1. Represent the query using the same features and preprocessing as the training data.
2. Calculate its distance to the training examples.
3. Find the $k$ examples with the smallest distances.
4. Combine their targets: vote for classification, average for regression.
5. Return the prediction.


## 4. Worked classification example
Use two numeric features on a common scale. Treat these as abstract scores so students can focus on geometry.
Our query is:
$$
\mathbf{x}_q=(3,3)
$$
We have five labeled training examples:

| Example | Feature 1 | Feature 2 | Class |
| ------- | --------: | --------: | ----- |
| P       |         2 |         3 | A     |
| Q       |         3 |         5 | B     |
| R       |         6 |         3 | B     |
| S       |         3 |         7 | A     |
| T       |         8 |         3 | A     |

Use ordinary straight-line, or **Euclidean**, distance:
$$
d(\mathbf{x},\mathbf{z})=\sqrt{(x_1-z_1)^2+(x_2-z_2)^2}
$$
For point Q:
$$
d((3,3),(3,5))=\sqrt{(3-3)^2+(3-5)^2}=2
$$
The sorted distances are:

| Rank | Example | Distance to query | Class |
| --- | --- | ---: | --- |
| 1 | P | 1 | A |
| 2 | Q | 2 | B |
| 3 | R | 3 | B |
| 4 | S | 4 | A |
| 5 | T | 5 | A |

Now vary only $k$:

| $k$ | Selected labels | Prediction |
| ---: | --- | --- |
| 1 | A | A |
| 3 | A, B, B | B |
| 5 | A, B, B, A, A | A |

> [!important] Teaching point
> The data did not change. The query did not change. Our definition of how much neighborhood evidence to use changed.

## 5. The classification equation
Introduce the notation only after learners can do the example.

| Symbol | Meaning |
| --- | --- |
| $n$ | Number of training examples |
| $p$ | Number of features |
| $\mathbf{x}_i$ | Features of training example $i$ |
| $y_i$ | Its known target |
| $\mathbf{x}_q$ | Query features |
| $N_k(\mathbf{x}_q)$ | Indices of the $k$ selected nearest examples |
| $\mathcal C$ | Set of possible classes |
| $\mathbb{1}(\text{condition})$ | 1 when the condition is true, otherwise 0 |

The predicted class is:
$$
\hat y(\mathbf{x}_q)=
\underset{c\in\mathcal C}{\arg\max}
\sum_{i\in N_k(\mathbf{x}_q)}\mathbb{1}(y_i=c)
$$

Read it aloud:
> For each candidate class, count how many selected neighbors belong to it. Return a class with the largest count.

For the $k=3$ example, class A gets one vote and class B gets two.

The local vote fraction is:
$$
\hat P(Y=c\mid\mathbf{x}_q)=
\frac{1}{k}\sum_{i\in N_k(\mathbf{x}_q)}\mathbb{1}(y_i=c)
$$

Here, the fraction for B is $2/3$.

> [!warning] A vote fraction needs careful interpretation
> A fraction of $2/3$ describes the selected neighbors. It is a local estimate of class probability, not a guarantee that the prediction has a calibrated 66.7% chance of being correct.

### Ties need an explicit rule
There are two different ties:
- **Distance tie:** multiple examples are equally far away at the neighborhood cutoff. Which enter the chosen $k$?
- **Vote tie:** selected neighbors give equal support to multiple classes.

Choose a reproducible policy. Examples include a stable ordering for distance ties and a predeclared class rule for vote ties. Policies can affect results.

Odd $k$ prevents an equal-count vote tie for **binary, uniformly weighted** classification. It does not prevent all multiclass ties, distance ties, or weighted-vote ties.

## 6. Regression: same search, different combination
Keep the same query and nearest-neighbor search. Suppose the closest three examples now have numeric targets:

| Neighbor | Distance | Numeric target |
| --- | ---: | ---: |
| P | 1 | 12 |
| Q | 2 | 18 |
| R | 3 | 24 |

With uniform weighting:
$$
\hat y(\mathbf{x}_q)=\frac{1}{k}\sum_{i\in N_k(\mathbf{x}_q)}y_i
$$
Therefore:
$$
\hat y=\frac{12+18+24}{3}=18
$$
Classification asks, “Which label has most support?” Regression asks, “What numerical value summarizes these nearby targets?”

## 7. Distance defines similarity
### Euclidean distance
For $p$ numeric features:
$$
d_2(\mathbf{x},\mathbf{z})=
\sqrt{\sum_{j=1}^{p}(x_j-z_j)^2}
$$
Intuition: straight-line distance. Squaring makes a large difference in one coordinate contribute strongly.

### Manhattan distance
$$
d_1(\mathbf{x},\mathbf{z})=
\sum_{j=1}^{p}|x_j-z_j|
$$
Intuition: total movement along coordinate directions, like walking along a rectangular street grid.

For $(1,1)$ and $(4,5)$:
$$
d_2=\sqrt{3^2+4^2}=5,\qquad d_1=3+4=7
$$
These distances use different definitions; the numerical values are not directly comparable quality scores. The useful question is whether the resulting neighbors help predict the target.

### Optional depth: Minkowski distance
$$
d_r(\mathbf{x},\mathbf{z})=
\left(\sum_{j=1}^{p}|x_j-z_j|^r\right)^{1/r},\qquad r\geq1
$$
Euclidean and Manhattan distance are special cases with $r=2$ and $r=1$.

### Different data may need different comparisons

| Representation | Possible comparison | Important consideration |
| --- | --- | --- |
| Continuous measurements | Euclidean or Manhattan | Units and scaling |
| Binary attributes | Hamming distance | Whether all mismatches mean the same thing |
| Text or embedding vectors | Cosine similarity / cosine distance | Direction may matter more than magnitude; zero vectors need handling |
| Mixed numeric and categorical features | A suitable mixed-data distance | Encoding and relative feature contributions |

For nonzero vectors, cosine similarity is:
$$
\operatorname{sim}_{\cos}(\mathbf{x},\mathbf{z})=
\frac{\mathbf{x}^{\top}\mathbf{z}}{\|\mathbf{x}\|_2\|\mathbf{z}\|_2}
$$
A commonly used cosine distance is $1-\operatorname{sim}_{\cos}$. It is useful for ranking similarity, although it does not satisfy every mathematical metric property in general.

> [!warning] Numeric codes can invent geometry
> Encoding red = 1, blue = 2, green = 3 makes green appear twice as far from red as blue is. Nominal categories do not naturally have those distances. Choose an encoding and comparison that respect their meaning.

## 8. Feature scaling: changing units can change the answer
Suppose we compare people using weekly study hours and annual income:

| Person | Study hours | Income |
| --- | ---: | ---: |
| Query | 5 | 50,000 |
| A | 8 | 50,000 |
| B | 5 | 51,000 |

Using raw Euclidean distance:
$$
d(q,A)=3,\qquad d(q,B)=1000
$$
A is closer. Now express income in thousands:
$$
d(q,A)=3,\qquad d(q,B)=1
$$
B is closer—even though the people did not change.

> [!important] Intuition
> Without deliberate scaling, our measurement units silently decide the relative influence of the features.

### Standardization
For feature $j$:
$$
x'_{ij}=\frac{x_{ij}-\mu_j}{\sigma_j}
$$
Here $\mu_j$ and $\sigma_j$ are that feature’s mean and standard deviation **estimated from the training data**. A difference of one transformed unit corresponds to one training standard deviation.

For Euclidean distance, standardization makes feature contributions proportional to:
$$
d^2(\mathbf{x}',\mathbf{z}')=
\sum_{j=1}^{p}\frac{(x_j-z_j)^2}{\sigma_j^2}
$$

This makes scaling an explicit choice about geometry. It does not prove that every feature deserves equal predictive importance.

### Other choices
- **Min–max scaling:** $(x-a_j)/(b_j-a_j)$ using training minima $a_j$ and maxima $b_j$. Future values can fall outside $[0,1]$.
- **Robust scaling:** often centers by the median and scales by the interquartile range; useful when extreme values distort ordinary scale estimates.
- **Domain-based scaling:** uses meaningful units or feature weights when justified by the problem.

Constant features require special handling because their standard deviation and range are zero. Removing an uninformative constant feature is a simple option.

## 9. Choosing $k$: local detail versus stability
Think of $k$ as the size of the committee consulted for each query.

| Choice | Typical behavior | Main risk |
| --- | --- | --- |
| Small $k$ | Very local, flexible predictions | Noise or mislabeled examples can dominate |
| Large $k$ | More averaging and smoother decisions | Distinct local patterns can be washed out |

### Bias and variance, in plain language
- **Bias:** systematic error caused by simplifying the underlying relationship too much.
- **Variance:** how much predictions would change if we collected a different training sample.

As a general tendency, ==small $k$ has lower bias and higher variance; large $k$ has higher bias and lower variance==. This is a tendency, not a guarantee for every dataset or query.

### Two revealing extremes
- **$k=1$:** each query follows its nearest stored example. A mislabeled point can create a small region of incorrect predictions.
- **$k=n$ with uniform weighting:** classification returns the global majority class, subject to ties; regression returns the global target mean. The query’s location no longer changes the prediction.

The $k=n$ conclusion depends on **uniform** weighting. Distance-weighted predictions can still depend on query location.

### How to choose $k$ in practice
Try a reasonable range of candidate values, compare validation performance, and choose based on the intended task. Ensure every candidate $k$ is no larger than the available training fold.

There is no universally best $k$. Rules such as $k\approx\sqrt n$ are starting heuristics, not guarantees or replacements for validation.

## 10. Distance weighting: should the closest neighbor count more?
Uniform voting treats the nearest and the $k$th-nearest selected examples equally. That may be undesirable when their distances differ substantially.

One possible distance-weighting rule is:
$$
w_i=\frac{1}{d(\mathbf{x}_q,\mathbf{x}_i)+\varepsilon},\qquad\varepsilon>0
$$
Closer examples receive larger weights. The small positive $\varepsilon$ avoids division by zero; its value is part of the chosen rule.

Weighted classification:
$$
\hat y(\mathbf{x}_q)=
\underset{c\in\mathcal C}{\arg\max}
\sum_{i\in N_k(\mathbf{x}_q)}w_i\mathbb{1}(y_i=c)
$$
Weighted regression:

$$
\hat y(\mathbf{x}_q)=
\frac{\sum_{i\in N_k(\mathbf{x}_q)}w_i y_i}
{\sum_{i\in N_k(\mathbf{x}_q)}w_i}
$$

### Revisit the classification example
For a hand calculation, use exact inverse-distance weights $w_i=1/d_i$; all three distances are nonzero here.

| Neighbor | Class | Distance | Weight |
| --- | --- | ---: | ---: |
| P | A | 1 | 1 |
| Q | B | 2 | $1/2$ |
| R | B | 3 | $1/3$ |
Uniform $k=3$ predicted B. With inverse-distance weighting:
$$
\operatorname{score}(A)=1,\qquad
\operatorname{score}(B)=\frac12+\frac13=\frac56
$$
Now A wins.

> [!important] Tradeoff
> Weighting can emphasize the most relevant examples, but it can also amplify a very close mislabeled point. It is a modeling choice to validate.

For exact inverse-distance weighting, define zero-distance behavior explicitly. One policy is to use only exact matches and combine their targets; conflicting exact-match labels still need a rule.

## 11. Assumptions: what must be useful for KNN to work?
KNN does not require normally distributed features or a linear relationship. It still relies on meaningful conditions.

| Working assumption | Intuition | Failure example |
| --- | --- | --- |
| Locality is informative | Nearby inputs tend to have similar targets | Chosen features look similar but do not explain the target |
| Distance is meaningful | Feature representation captures relevant similarity | Arbitrary category codes or unscaled measurements distort neighborhoods |
| Reference data covers future queries | Queries have useful nearby examples | A new population appears far from all training data |
| There is enough local data | Neighbors represent a local pattern | A sparse region forces the method to consult distant examples |
| Labels and measurements are reasonably reliable | Nearby evidence is worth trusting | Duplicate errors or systematic mislabeling dominate a neighborhood |
| Evaluation reflects deployment | Held-out performance represents future use | Randomly splitting repeated measurements from the same person inflates results |

For regression, the locality idea often corresponds to a target function that changes reasonably smoothly nearby. For classification, local class probabilities should be informative; class boundaries can still be sharp.

## 12. A reliable modeling methodology
### Step 1: define the prediction task
Identify the target, available-at-prediction-time features, and the cost of different mistakes. Decide whether this is classification or regression.

### Step 2: reserve a final test set
Choose a split that resembles future use. Stratification can help preserve class proportions for classification. Grouped data may require group-aware splitting; time-dependent data may require chronological splitting.

Keep the final test set out of preprocessing decisions, feature selection, and hyperparameter selection.

### Step 3: construct a preprocessing-and-KNN pipeline
Handle missing values, encode categories, scale numeric features, and apply any learned feature transformation. Ordinary Euclidean distance does not directly handle missing entries without an appropriate strategy.

Every transformation that learns from data must be fitted on the relevant training portion only.

### Step 4: tune using validation or cross-validation
Compare candidates for $k$, weighting, and distance. If selecting features or dimensionality reduction, include those decisions within the same validation process.

For each cross-validation fold:
1. Fit imputation, scaling, and other learned transformations on that fold’s training subset.
2. Transform both subsets using those fitted transformations.
3. Store/search only that fold’s training examples for predictions.
4. Evaluate on the held-out fold.

Aggregate the validation results and select a configuration. A pipeline helps enforce these boundaries.

> [!warning] A common leakage mistake
> Scaling the whole dataset before cross-validation lets held-out examples influence the feature scales. Fit the scaler inside each training fold instead. The same rule applies to imputation, learned feature selection, and PCA.

### Step 5: refit and evaluate
Refit the selected pipeline on all development data. Evaluate it on the reserved test set to estimate generalization. Avoid repeatedly changing the model in response to the test score.

### Step 6: compare with a simple baseline

| Task           | Useful baseline                            | Example evaluation choices                                           |
| -------------- | ------------------------------------------ | -------------------------------------------------------------------- |
| Classification | Always predict the training majority class | Accuracy, confusion matrix, precision, recall, F1, balanced accuracy |
| Regression     | Always predict a training mean or median   | MAE, RMSE                                                            |

Choose metrics based on the task; not every metric is necessary. For imbalanced classification, inspect class-specific results because overall accuracy can hide poor minority-class performance.

### Step 7: inspect errors and operating costs
Review errors, minority-class behavior, distances for unfamiliar queries, memory use, and prediction latency. A good validation score alone does not establish that KNN fits the operational setting.

## 13. Merits and demerits
### Merits

| Merit | Why it helps |
| --- | --- |
| Simple central idea | Easy to explain and calculate by hand |
| Few assumptions about the global function shape | Can model nonlinear relationships |
| One search idea serves two tasks | Works for classification and regression |
| Little model fitting in the basic form | No iterative coefficient optimization is required |
| Local evidence is inspectable | We can inspect which examples influenced a prediction |
| Can incorporate new examples | Basic storage can be extended, though indexes and preprocessing may need updating |
Inspecting neighbors can explain the prediction mechanism, but does not establish causation or prove the features are appropriate.

### Demerits and responses

| Limitation | Why it happens | Possible response |
| --- | --- | --- |
| Slow prediction for large datasets | A brute-force query compares against all stored examples | Consider indexes, approximate search, or another model |
| High storage needs | Stored examples are part of the predictor | Reduce features, select representative examples, or choose a compact model |
| Sensitive to scale | Units determine feature contributions to distance | Fit suitable scaling on training data |
| Sensitive to irrelevant or redundant features | Distance includes differences that may not help the target | Validate feature selection or a suitable representation |
| Vulnerable to noise, especially at small $k$ | A few examples can control the answer | Improve data quality; validate $k$ and weighting |
| Can favor majority classes | Majority examples can dominate neighborhoods | Inspect per-class metrics; consider suitable sampling or decision rules |
| Struggles in sparse, high-dimensional spaces | Local evidence becomes harder to find | Reduce irrelevant dimensions or use a more suitable model |
| Uniform $k$ handles varying density imperfectly | Neighborhoods become tiny in dense regions and broad in sparse ones | Consider radius-based methods or other local approaches |
| Standard regression cannot extrapolate | Predictions average stored target values | Use a model suited to extrapolation if the task requires it |

These responses have tradeoffs. Distance weighting, for example, is not a general cure for imbalance or poor feature choice.

## 14. The curse of dimensionality
Start with a coverage thought experiment:

Suppose each feature spans $[0,1]$ and we divide each axis into 10 intervals.

| Features | Number of grid cells |
| ---: | ---: |
| 1 | $10$ |
| 2 | $10^2=100$ |
| 3 | $10^3=1{,}000$ |
| 10 | $10^{10}$ |

Keeping the same number of examples while adding dimensions leaves many more regions sparsely populated.

Under a simple uniform-data model, a cube with side length $\ell$ in $p$ dimensions contains a fraction:
$$
f=\ell^p
\qquad\Longrightarrow\qquad
\ell=f^{1/p}
$$

To capture 10% of the volume:
- In 1 dimension, $\ell=0.1$.
- In 2 dimensions, $\ell\approx0.316$.
- In 10 dimensions, $\ell\approx0.794$.

The region must span a much larger fraction of each coordinate’s range. “Enough neighbors” can stop meaning “a small local neighborhood.”

This is an illustration under uniform coverage, not a universal sample-size formula. Real data may occupy a much lower-dimensional structure. Under many common high-dimensional distributions, nearest and farthest distances also become less distinguishable relative to their scale.

## 15. Optional depth: computation and search methods
Let $n$ be the number of stored training examples and $p$ the number of features.

| Operation | Basic brute-force cost |
| --- | --- |
| Store feature matrix | $O(np)$ memory, plus targets |
| Compute distances for one query | $O(np)$ |
| Fully sort all distances | $O(n\log n)$ |
| Select nearest $k$ without a full sort | Can use expected $O(n)$ selection after distances, or a size-$k$ heap |
For a standard heap approach, selection costs $O(n\log k)$. A full sort is easy to teach, but is not required just to identify the nearest $k$.
Basic training mainly stores the data. Preprocessing and building search indexes can add meaningful training cost.

### Alternative search methodologies
- **Brute force:** directly compares a query with every training example; simple and exact.
- **KD-trees / ball trees:** use geometric structure to avoid some comparisons. Benefits depend on dimension, distribution, distance metric, and implementation.
- **Approximate nearest-neighbor search:** trades exact neighbor retrieval for faster search or lower cost. Because the retrieved neighbors may differ, evaluate the resulting predictions too.

There is no universal guarantee of logarithmic query time for exact nearest-neighbor search on arbitrary high-dimensional data.

## 16. Optional depth: close relatives and useful distinctions

### KNN versus radius neighbors

| Method | Fixed quantity | Quantity that adapts | Main issue |
| --- | --- | --- | --- |
| KNN | Number of neighbors $k$ | Neighborhood radius | Can include very distant examples |
| Radius neighbors | Maximum distance $r$ | Number of neighbors | Can find no neighbors at all |

### KNN versus K-means

| KNN | K-means |
| --- | --- |
| Usually used here for supervised prediction | Used for unsupervised clustering |
| Uses labeled reference examples | Does not need target labels |
| $k$ counts consulted neighbors | $k$ counts clusters |
| Predicts from nearby examples | Fits cluster centers and assigns examples to clusters |
The shared letter $k$ does not mean the algorithms solve the same problem.

## 17. Classroom checks with foldable answers
### Check A: a new vote
The nearest five labels are A, B, B, A, B in increasing distance order.
1. What is the uniform prediction for $k=1$?
2. What is it for $k=3$?
3. What is it for $k=5$?
4. Could distance weighting change the $k=3$ answer?

> [!success]- Answer
> 1. A.
> 2. B.
> 3. B.
> 4. Yes, if the nearest A receives more weight than the two B neighbors combined. Without distances, we cannot determine the weighted answer.

### Check B: regression by hand
The nearest targets are 10, 14, and 18, with distances 1, 2, and 2. Calculate the uniform and inverse-distance-weighted predictions.

> [!success]- Answer
> Uniform: $(10+14+18)/3=14$.
>
> Weights: $1,1/2,1/2$.
>
> Weighted: $(10+7+9)/(1+1/2+1/2)=26/2=13$.
>
> The prediction moves toward the closest target, 10.

### Check C: detect leakage
A student fits a scaler on all rows, then splits the scaled data into training and test sets. Is the test evaluation clean?

> [!success]- Answer
> No. The test rows influenced the fitted scaling statistics. Split first, then fit preprocessing on training data only. During cross-validation, repeat that rule inside each fold.

### Check D: challenge “more neighbors is better”
A dataset has 90 examples of A and 10 of B. What does uniform KNN predict with $k=n$? What training-set proportion does that rule classify correctly?

> [!success]- Answer
> It predicts A for every query. It classifies 90% of these training labels correctly while recognizing none of the B examples. This does not determine its accuracy on a future population.

### Check E: what if labels disagree at identical inputs?
Two stored examples have identical features but different labels. Does distance alone tell us which label is right?

> [!success]- Answer
> No. Distance cannot distinguish them. We need an aggregation/tie policy and may need to investigate label noise or missing explanatory features. Identical observed inputs do not always determine a unique outcome.

## 18. Common misconceptions to correct

| Misconception | Correction |
| --- | --- |
| “KNN has no assumptions.” | It relies on useful locality, meaningful distance, and representative data. |
| “No training means no computational cost.” | Storage and prediction can be expensive; preprocessing and indexing add work. |
| “The largest feature is the most important.” | Large units can dominate distance without being predictive. |
| “Standardization fixes every feature problem.” | Irrelevant features, poor encodings, and missing predictive information remain. |
| “Odd $k$ removes every tie.” | That shortcut applies only to equal-count binary voting, not all cases. |
| “The majority of the full dataset decides every prediction.” | Usually the selected neighborhood decides; uniform $k=n$ is a special case. |
| “A high vote fraction proves confidence.” | Nearby labels can agree even for an unfamiliar, distant query. |
| “KNN always overfits.” | Behavior depends on $k$, data, features, distance, and weighting. |
| “KNN learns clusters.” | Neighbor voting is a prediction rule; clustering is a different task. |


## Quick equation reference

| Purpose | Equation |
| --- | --- |
| Euclidean distance | $d_2(\mathbf{x},\mathbf{z})=\sqrt{\sum_{j=1}^{p}(x_j-z_j)^2}$ |
| Manhattan distance | $d_1(\mathbf{x},\mathbf{z})=\sum_{j=1}^{p}\lvert x_j-z_j\rvert$ |
| Standardization | $x'_{ij}=(x_{ij}-\mu_j)/\sigma_j$ |
| Uniform classification | $\hat y=\arg\max_{c\in\mathcal C}\sum_{i\in N_k(\mathbf{x}_q)}\mathbb{1}(y_i=c)$ |
| Uniform regression | $\hat y=\frac1k\sum_{i\in N_k(\mathbf{x}_q)}y_i$ |
| Example distance weight | $w_i=1/(d(\mathbf{x}_q,\mathbf{x}_i)+\varepsilon)$ |
| Weighted classification | $\hat y=\arg\max_{c\in\mathcal C}\sum_{i\in N_k(\mathbf{x}_q)}w_i\mathbb{1}(y_i=c)$ |
| Weighted regression | $\hat y=\frac{\sum_{i\in N_k(\mathbf{x}_q)}w_i y_i}{\sum_{i\in N_k(\mathbf{x}_q)}w_i}$ |

For the standard KNN setup, $1\leq k\leq n$. Define policies for missing inputs, distance ties, vote ties, and exact matches before using the method.
