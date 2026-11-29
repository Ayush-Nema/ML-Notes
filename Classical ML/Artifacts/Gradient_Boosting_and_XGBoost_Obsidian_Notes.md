---
aliases:
- Gradient Boosting
- XGBoost
tags:
- machine-learning
- supervised-learning
- ensemble-learning
- gradient-boosting
- xgboost
title: Gradient Boosting and XGBoost
---

# Gradient Boosting and XGBoost

> \[!abstract\] Session goal Build an intuitive understanding of **why
> boosting works**, how Gradient Boosting improves predictions step by
> step, and what XGBoost adds. These notes are written for beginners and
> include explanations, equations, worked examples, practical guidance,
> and questions to ask during a mentoring session.

## Learning outcomes

By the end of this topic, students should be able to:

1.  Explain the difference between bagging and boosting.
2.  Describe how a sequence of small decision trees can form a strong
    predictive model.
3.  Explain residuals, loss functions, gradients, and pseudo-residuals
    in simple terms.
4.  Work through a small Gradient Boosting regression example.
5.  Explain the purpose of important Gradient Boosting hyperparameters.
6.  Describe what XGBoost adds: regularization, second-order
    information, efficient tree construction, and missing-value
    handling.
7.  Understand the main XGBoost equations without needing to memorize
    every derivation.
8.  Build and evaluate a basic XGBoost model in Python.

------------------------------------------------------------------------

# 1. Before boosting: the basic ideas

## 1.1 What is a machine learning model trying to do?

A supervised machine learning model learns a relationship between input
features and a target.

For example, we may have information about houses:

  Feature                             Example
  --------------------------- ---------------
  Area                          1,500 sq. ft.
  Number of bedrooms                        3
  Distance from city centre              5 km
  Age of house                        8 years
  Target: price                      ₹80 lakh

The model learns from examples where the correct target is known. It
then uses the learned relationship to predict the target for new houses.

-   **Features (`X`)**: Information used to make a prediction.
-   **Target (`y`)**: The value or class we want to predict.
-   **Prediction (`ŷ`)**: The model's estimate of the target.

A model is useful when its predictions are accurate not only on examples
it has seen, but also on new examples. This ability is called
**generalization**.

## 1.2 What is a decision tree?

A decision tree makes a prediction by asking a sequence of questions
about the features.

For example, a tree predicting house prices might ask:

-   Is the area greater than 1,500 sq. ft.?
-   Is the house in a premium location?
-   Is the house older than 10 years?

Each question splits the data into smaller groups. The final groups are
called **leaves**, and each leaf produces a prediction.

A tree can be used for:

-   **Regression**: Predicting a number, such as house price.
-   **Classification**: Predicting a category, such as whether a
    customer will leave.

A single decision tree is easy to explain, but it can be unstable or
overfit the training data. An ensemble combines multiple models to
improve predictive performance.

## 1.3 What is an ensemble?

An **ensemble** combines predictions from multiple models.

A useful analogy is asking several people to estimate the price of the
same house. Combining their estimates may produce a more reliable answer
than relying on just one person's estimate.

Two important ensemble approaches are:

  -----------------------------------------------------------------------
  Approach                How models are trained  Main intuition
  ----------------------- ----------------------- -----------------------
  Bagging                 Models are trained      Combine independent
                          independently, often on opinions to reduce
                          different samples       variance

  Boosting                Models are trained      Each new model improves
                          sequentially            the current ensemble
  -----------------------------------------------------------------------

### Bagging intuition

Imagine asking 100 students to independently estimate a house price.
Each student sees a slightly different sample of houses. You average
their predictions.

Individual estimates may be noisy, but averaging can make the final
estimate more stable.

**Random Forest** is a well-known bagging-based tree ensemble.

### Boosting intuition

Now imagine a teacher asks one student to estimate house prices. The
student makes mistakes. The teacher examines those mistakes and asks
another student to focus on improving the existing answer.

The next student does not start from scratch. The student contributes a
correction to the answer already produced.

This process continues, with each new learner improving the combined
model.

**AdaBoost, Gradient Boosting, and XGBoost** are examples of boosting
methods.

> \[!important\] The central difference Random Forest builds many trees
> independently and combines their predictions. Gradient Boosting builds
> trees sequentially, with each new tree trying to improve the
> predictions made by the existing ensemble.

### A simple comparison

``` mermaid
flowchart TB
    subgraph Bagging["Bagging: independent learners"]
      D1[Training sample] --> T1[Tree 1]
      D2[Training sample] --> T2[Tree 2]
      D3[Training sample] --> T3[Tree 3]
      T1 --> A[Average / combine]
      T2 --> A
      T3 --> A
      A --> P1[Final prediction]
    end
    subgraph Boosting["Boosting: sequential correction"]
      B0[Initial prediction] --> B1[Tree 1 learns corrections]
      B1 --> B2[Updated prediction]
      B2 --> B3[Tree 2 learns remaining corrections]
      B3 --> B4[Updated prediction]
      B4 --> B5[Tree 3 learns remaining corrections]
      B5 --> P2[Final prediction]
    end
```

**Ask students:** If the first model already makes reasonable
predictions, why might another model help?

Expected idea: The first model is not perfect. A second model can learn
patterns in the errors that remain.

------------------------------------------------------------------------

# 2. What is boosting?

**Boosting** is an ensemble approach that combines weak learners
sequentially to create a stronger model.

A **weak learner** is a simple model that performs better than a basic
baseline, but is not expected to solve the whole problem by itself. In
tree boosting, the weak learners are usually small decision trees.

A small tree might only make one or a few splits. It may be too simple
to model the full relationship between the features and target. However,
many small trees can work together.

## 2.1 A first intuition using residuals

Suppose we want to predict house prices. Our current model makes these
predictions:

  House     Actual price   Current prediction
  ------- -------------- --------------------
  A                  100                   80
  B                  200                  150
  C                  300                  250
  D                  400                  350

For now, treat the prices as abstract units.

A **residual** is the actual value minus the predicted value:

\[ r_i = y_i - `\hat{y}`{=tex}\_i \]

  House     Actual   Prediction   Residual
  ------- -------- ------------ ----------
  A            100           80        +20
  B            200          150        +50
  C            300          250        +50
  D            400          350        +50

Interpret the sign:

-   Positive residual: The model predicted too low.
-   Negative residual: The model predicted too high.
-   Zero residual: The prediction was exactly correct.

A second tree can be trained to predict these residuals. It is learning
how to correct the current model, rather than directly predicting the
original house price.

Suppose the second tree predicts the following corrections:

  House     Current prediction   Tree's correction
  ------- -------------------- -------------------
  A                         80                 +15
  B                        150                 +40
  C                        250                 +45
  D                        350                 +45

The updated prediction is:

\[ `\text{Updated prediction}`{=tex} =
`\text{Current prediction}`{=tex} + `\text{Correction}`{=tex} \]

The new predictions are 95, 190, 295, and 395. They are closer to the
actual values.

> \[!note\] Important qualification This residual explanation is the
> simplest way to introduce Gradient Boosting for squared-error
> regression. In the general algorithm, the next tree learns **negative
> gradients of a loss function**, called pseudo-residuals. Ordinary
> residuals are a special case.

## 2.2 The boosting cycle

``` mermaid
flowchart TD
    A[Start with an initial prediction] --> B[Measure how wrong the current ensemble is]
    B --> C[Calculate correction targets]
    C --> D[Train a small decision tree]
    D --> E[Add the tree's contribution]
    E --> F[Get updated predictions]
    F --> G{Should we continue?}
    G -- Yes --> B
    G -- No --> H[Final ensemble]
```

The key idea is **sequential improvement**:

1.  Make an initial prediction.
2.  Measure the errors made by the current model.
3.  Train a small tree to learn the corrections.
4.  Add the tree's contribution to the ensemble.
5.  Repeat.

------------------------------------------------------------------------

# 3. Gradient Boosting: why the word "gradient"?

The name has two parts:

-   **Boosting**: Sequentially combining weak learners.
-   **Gradient**: Using the gradient of a loss function to work out how
    predictions should change.

To understand this, first understand a loss function.

## 3.1 What is a loss function?

A loss function measures how wrong a model's predictions are.

For one regression observation, a common choice is squared error:

\[ L(y,`\hat{y}`{=tex}) = `\frac{1}{2}`{=tex}(y-`\hat{y}`{=tex})\^2 \]

The factor (1/2) is included because it makes differentiation simpler.

For (n) observations, the total loss can be written as:

\[ L =
`\sum`{=tex}\_{i=1}\^{n}`\frac{1}{2}`{=tex}(y_i-`\hat{y}`{=tex}\_i)\^2
\]

The goal is to find predictions that make this loss small.

Different tasks can use different loss functions:

  Task                        Example loss
  --------------------------- -------------------------------
  Regression                  Squared error, absolute error
  Binary classification       Log loss / logistic loss
  Multiclass classification   Multiclass log loss
  Ranking                     Ranking-specific loss

The choice of loss function affects what the algorithm tries to improve.

## 3.2 What is a gradient?

Imagine a ball on a hilly landscape. The ball is at a particular
location, and we want it to move downhill.

-   The height of the landscape represents loss.
-   The gradient tells us the direction of steepest increase.
-   The **negative gradient** points in the direction of steepest local
    decrease.

A simple picture:

``` text
             High loss
                /\
               /  \
              /    \
             /  o   \       o = current position
            /   ↓    \
           /    ↓     \
          /____________\
              Low loss

      Move in the negative-gradient direction
      to reduce the loss.
```

In ordinary gradient descent, we update a model parameter
(`\theta`{=tex}) using:

\[ `\theta`{=tex}*{`\text{new}`{=tex}} =
`\theta`{=tex}*{`\text{old}`{=tex}} -
`\eta`{=tex}`\frac{\partial L}{\partial\theta}`{=tex} \]

Where:

-   (`\theta`{=tex}): A model parameter.
-   (`\eta`{=tex}): Learning rate, which controls the step size.
-   (`\frac{\partial L}{\partial\theta}`{=tex}): Derivative of loss with
    respect to the parameter.

Gradient Boosting uses the same broad optimization idea, but its updates
are made by **adding a new function, usually a decision tree**, to the
ensemble.

## 3.3 The Gradient Boosting model

Let the ensemble's prediction function after (m) trees be (F_m(x)).

The update is:

\[ F_m(x)=F\_{m-1}(x)+`\eta `{=tex}h_m(x) \]

Where:

-   (F\_{m-1}(x)): Prediction from the ensemble built so far.
-   (h_m(x)): New tree added at iteration (m).
-   (`\eta`{=tex}): Learning rate.
-   (m): Current boosting iteration.

After (M) trees:

\[ F_M(x)=F_0(x)+`\eta`{=tex}`\sum`{=tex}\_{m=1}\^{M}h_m(x) \]

Here (F_0(x)) is the initial prediction.

The new tree is trained to approximate the negative gradient of the loss
with respect to the current predictions.

## 3.4 Pseudo-residuals: the connection between gradients and errors

For observation (i), the pseudo-residual at iteration (m) is:

\[ r\_{im} = - `\left[
\frac{\partial L(y_i,F(x_i))}
{\partial F(x_i)}
\right]`{=tex}*{F=F*{m-1}} \]

In words:

1.  Take the loss for an observation.
2.  Differentiate it with respect to the current prediction.
3.  Evaluate the derivative at the current ensemble prediction.
4.  Take the negative of that derivative.

The resulting value tells the next tree which direction to correct the
prediction.

### Why are residuals used for squared-error regression?

For squared-error loss:

\[ L(y,F(x))=`\frac{1}{2}`{=tex}(y-F(x))\^2 \]

Differentiate with respect to the prediction (F(x)):

\[ `\frac{\partial L}{\partial F(x)}`{=tex} = F(x)-y \]

Take the negative:

\[ -`\frac{\partial L}{\partial F(x)}`{=tex} = y-F(x) \]

Therefore:

\[ `\boxed{\text{Negative gradient}=\text{Residual}}`{=tex} \]

For squared-error regression, the pseudo-residual is exactly the
ordinary residual.

For other loss functions, the pseudo-residual is not necessarily the
ordinary difference between actual and predicted values.

> \[!important\] The central insight Gradient Boosting is not simply
> "fit a tree to residuals" in every possible task. It is "fit a tree to
> the negative gradient of the chosen loss function." Residual fitting
> is the squared-error regression case.

## 3.5 Gradient Boosting algorithm

**Step 1: Initialize the model**

Choose a constant prediction that minimizes the loss:

\[ F_0(x)=`\arg`{=tex}`\min`{=tex}*c`\sum`{=tex}*{i=1}\^{n}L(y_i,c) \]

For squared-error regression, this constant is the mean of the target
values.

**Step 2: Calculate pseudo-residuals**

At boosting iteration (m):

\[ r\_{im} = - `\left[
\frac{\partial L(y_i,F(x_i))}
{\partial F(x_i)}
\right]`{=tex}*{F=F*{m-1}} \]

**Step 3: Fit a tree**

Train a small regression tree (h_m(x)) to predict the pseudo-residuals.

**Step 4: Update the ensemble**

\[ F_m(x)=F\_{m-1}(x)+`\eta `{=tex}h_m(x) \]

**Step 5: Repeat**

Continue until the chosen number of trees is reached or a stopping rule,
such as early stopping, says to stop.

In some Gradient Boosting implementations, the values assigned to the
leaves are additionally optimized for the loss function. The simple
residual example below uses the average residual in each leaf.

------------------------------------------------------------------------

# 4. Worked example: Gradient Boosting by hand

This example is designed to be worked through with students.

Suppose we want to predict marks from study hours:

  Student     Study hours ((x))   Actual marks ((y))
  --------- ------------------- --------------------
  A                           1                   30
  B                           2                   40
  C                           3                   50
  D                           4                   60

We will use squared-error loss and a small regression tree.

## Step 1: Make an initial prediction

For squared-error regression, the best constant prediction is the mean:

\[ F_0(x)=`\frac{30+40+50+60}{4}`{=tex}=45 \]

Initially, every student receives a prediction of 45.

## Step 2: Calculate residuals

\[ r_i=y_i-F_0(x_i) \]

  Student     Actual   Initial prediction   Residual
  --------- -------- -------------------- ----------
  A               30                   45        -15
  B               40                   45         -5
  C               50                   45         +5
  D               60                   45        +15

Interpretation:

-   A and B were overpredicted.
-   C and D were underpredicted.

## Step 3: Train a small tree on the residuals

Suppose the tree makes this split:

-   Left leaf: Study hours (`\leq 2`{=tex})
-   Right leaf: Study hours (\>2)

The leaf prediction is the average residual in that leaf.

Left leaf:

\[ `\frac{-15+(-5)}{2}`{=tex}=-10 \]

Right leaf:

\[ `\frac{5+15}{2}`{=tex}=10 \]

The tree has learned two corrections: (-10) for the left group and (+10)
for the right group.

## Step 4: Apply the learning rate

Let the learning rate be:

\[ `\eta=0.5`{=tex} \]

The updated prediction is:

\[ F_1(x)=F_0(x)+0.5h_1(x) \]

  -----------------------------------------------------------------------
  Student            Initial    Tree output         Scaled        Updated
                  prediction                    correction     prediction
  ----------- -------------- -------------- -------------- --------------
  A                       45            -10             -5             40

  B                       45            -10             -5             40

  C                       45            +10             +5             50

  D                       45            +10             +5             50
  -----------------------------------------------------------------------

## Step 5: Calculate the new residuals

  Student     Actual   Updated prediction   New residual
  --------- -------- -------------------- --------------
  A               30                   40            -10
  B               40                   40              0
  C               50                   50              0
  D               60                   50            +10

The model has improved, but it is not perfect. Another tree can learn
from these remaining errors.

> \[!question\] Ask the class Why did we multiply the tree's correction
> by 0.5 instead of adding the full correction?
>
> **Expected answer:** The learning rate controls how much each tree
> contributes. Smaller steps can make learning more gradual and help
> reduce overfitting, although they often require more trees.

## What should students take away?

-   The first prediction was simple.
-   The first tree learned corrections.
-   The learning rate controlled the size of the correction.
-   The updated ensemble made smaller errors.
-   The next tree would work on the remaining errors.

A collection of small corrections can build a powerful model.

------------------------------------------------------------------------

# 5. Important Gradient Boosting hyperparameters

Hyperparameters are settings chosen before or during model training.
They control how the ensemble is built.

  -----------------------------------------------------------------------
  Hyperparameter          Meaning                 What can happen if
                                                  increased?
  ----------------------- ----------------------- -----------------------
  `n_estimators`          Number of boosting      More learning
                          trees / iterations      opportunities;
                                                  overfitting risk may
                                                  increase

  `learning_rate`         Contribution of each    Larger updates; may
                          tree                    learn faster but less
                                                  gradually

  `max_depth`             Maximum depth of each   More complex trees;
                          tree                    overfitting risk may
                                                  increase

  `min_samples_split`     Minimum samples         Larger values make
                          required to split a     splitting more
                          node                    conservative

  `min_samples_leaf`      Minimum samples allowed Larger values create
                          in a leaf               broader, less specific
                                                  leaves

  `subsample`             Fraction of training    A larger fraction means
                          rows used for each tree less row-sampling
                          in implementations that randomness
                          support it              
  -----------------------------------------------------------------------

## 5.1 Learning rate and number of trees

Compare:

-   Model A: learning rate = 0.1, 100 trees.
-   Model B: learning rate = 0.01, 1,000 trees.

Model B makes smaller updates, but uses more iterations.

A common relationship is:

\[ `\text{Smaller learning rate}`{=tex} `\Rightarrow`{=tex}
`\text{More trees may be needed}`{=tex} \]

This is a trade-off, not a guarantee that one combination will be
better. Use validation performance to choose.

## 5.2 Tree depth

A shallow tree makes relatively simple corrections. A deeper tree can
capture more complex patterns and interactions.

However, a deep tree may also learn noise in the training data.

A useful beginner-friendly summary:

-   Shallow trees: simpler corrections, often a good starting point.
-   Deep trees: more expressive corrections, but potentially greater
    overfitting risk.

## 5.3 Early stopping

Instead of choosing the number of trees only in advance, monitor
performance on validation data.

If validation performance stops improving, training can stop.

Why?

Training loss may keep decreasing while validation loss begins to
increase. This suggests the model is learning details specific to the
training data rather than patterns that generalize.

``` text
Loss
 ^
 |\
 | \                 Validation loss
 |  \               /\
 |   \             /  \
 |    \___________/    \
 |     Training loss
 +----------------------------> Number of trees
                 ^
           Possible stopping point
```

> \[!tip\] Practical rule Use a validation set for model selection and
> early stopping. Keep a separate test set untouched until the final
> evaluation.

------------------------------------------------------------------------

# 6. Advantages and disadvantages of Gradient Boosting

## Advantages

1.  **Strong predictive performance:** Combining many trees can model
    complex relationships.
2.  **Nonlinear patterns:** It can learn relationships that are not
    straight lines.
3.  **Feature interactions:** It can learn that the effect of one
    feature may depend on another feature.
4.  **Flexible objectives:** Different loss functions support
    regression, classification, and other tasks.
5.  **Feature importance tools:** Tree-based importance measures can
    help identify features used by the model.

## Disadvantages

1.  **Sequential training:** Each boosting round depends on the current
    ensemble, so boosting rounds cannot simply be trained independently.
2.  **Hyperparameter sensitivity:** Learning rate, tree depth, number of
    trees, and other settings matter.
3.  **Overfitting risk:** Too many or too-complex trees can fit noise.
4.  **Training cost:** Building many trees sequentially can be
    computationally expensive.
5.  **Interpretability:** The full ensemble is harder to explain than
    one small decision tree.
6.  **Data preparation still matters:** Categorical variables,
    missingness, leakage, and unusual data distributions need attention.

------------------------------------------------------------------------

# 7. What is XGBoost?

**XGBoost** stands for **Extreme Gradient Boosting**.

It is an optimized and regularized implementation of gradient-boosted
decision trees.

It is not a completely unrelated algorithm. It builds on the Gradient
Boosting idea of adding trees sequentially to improve the current
ensemble.

XGBoost became popular because it combines:

-   Gradient-boosted trees.
-   Explicit regularization in its objective.
-   First- and second-order derivative information.
-   Efficient tree-building methods.
-   Learned default directions for missing values.
-   Parallel computation within parts of tree construction.

## 7.1 Why was XGBoost developed?

Gradient Boosting is powerful, but practical challenges remain:

-   A model can overfit.
-   Training many trees can be expensive.
-   Tree construction can be computationally demanding.
-   Missing values need a sensible strategy.
-   Large datasets require efficient memory and computation.

XGBoost addresses many of these challenges through its mathematical
objective and implementation design.

> \[!important\] Main distinction Gradient Boosting describes the
> learning approach. XGBoost is a particular, highly optimized
> implementation of gradient-boosted decision trees with additional
> regularization and engineering improvements.

## 7.2 Traditional Gradient Boosting versus XGBoost

  -----------------------------------------------------------------------
  Feature                 Traditional Gradient    XGBoost
                          Boosting                
  ----------------------- ----------------------- -----------------------
  Learning strategy       Sequential boosting     Sequential boosting

  Base learners           Usually decision trees  Decision trees

  Uses gradient           Yes                     Yes
  information                                     

  Uses second-order       Depends on              Yes, in its standard
  information             implementation          tree-boosting objective

  Regularization          Depends on              Explicit
                          implementation          tree-complexity
                                                  regularization

  Missing-value handling  Depends on              Learns default split
                          implementation          directions

  Tree construction       Depends on              Optimized algorithms
                          implementation          

  Parallelism             Limited across boosting Parallelizes work
                          rounds                  within tree
                                                  construction
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 8. XGBoost mathematics, explained step by step

This section introduces the important equations. The aim is to
understand what each part means, not to memorize every symbol.

## 8.1 The main idea: minimize error and complexity

A model should make accurate predictions, but it should not become
unnecessarily complicated.

XGBoost expresses this as:

\[
`\boxed{\text{Objective}=\text{Prediction loss}+\text{Regularization}}`{=tex}
\]

The objective function is:

\[ Obj(`\theta`{=tex})=
`\sum`{=tex}\_{i=1}^{n}l(y_i,`\hat{y}`{=tex}*i)\ +\ `\sum`{=tex}*{k=1}^{K}`\Omega`{=tex}(f_k)
\]

Where:

-   (l): Loss function measuring prediction error.
-   (y_i): Actual target.
-   (`\hat{y}`{=tex}\_i): Predicted target.
-   (K): Number of trees.
-   (f_k): The (k)-th tree.
-   (`\Omega`{=tex}(f_k)): Complexity penalty for that tree.

The first term rewards accurate predictions. The second discourages
unnecessarily complex trees.

## 8.2 Tree regularization

A commonly used tree-complexity penalty is:

\[ `\boxed{
\Omega(f)=\gamma T+
\frac{1}{2}\lambda\sum_{j=1}^{T}w_j^2
}`{=tex} \]

Where:

-   (T): Number of leaves in the tree.
-   (w_j): Prediction score assigned to leaf (j).
-   (`\gamma`{=tex}): Penalty associated with adding leaves.
-   (`\lambda`{=tex}): L2 regularization strength on leaf scores.

Think of regularization as a preference for a simpler model unless extra
complexity gives enough improvement.

### Gamma ((`\gamma`{=tex}))

Gamma controls how much improvement is required to justify an additional
split.

-   Higher gamma: More conservative splitting.
-   Lower gamma: Splits can be accepted more easily.

### Lambda ((`\lambda`{=tex}))

Lambda penalizes large leaf scores.

-   Higher lambda: Leaf scores are shrunk more strongly.
-   Lower lambda: Less L2 penalty on leaf scores.

**Analogy:** Imagine designing a building. Adding more rooms increases
complexity. Making each room's design unusually large or elaborate also
increases cost. Regularization encourages the design to be as simple as
possible while still doing the job well.

## 8.3 First derivative and second derivative

This is one of the important mathematical ideas in XGBoost.

For each observation, XGBoost uses:

-   The **first derivative**, called the gradient.
-   The **second derivative**, called the Hessian.

For a loss function:

\[ g_i= `\frac{\partial l(y_i,\hat{y}_i)}`{=tex}
{`\partial `{=tex}`\hat{y}`{=tex}\_i} \]

\[ h_i= `\frac{\partial^2 l(y_i,\hat{y}_i)}`{=tex}
{`\partial `{=tex}`\hat{y}`{=tex}\_i\^2} \]

Beginner intuition:

-   **Gradient:** Which direction should the prediction move to reduce
    loss?
-   **Hessian:** How does the gradient change as the prediction moves?
    It provides curvature information.

A road analogy:

-   The gradient tells you which direction is downhill.
-   The curvature tells you how the slope changes along the road.

The Hessian helps the algorithm make a more informed estimate of the
size of a correction.

## 8.4 Why does XGBoost use a Taylor expansion?

At boosting iteration (t), suppose the current prediction for
observation (i) is (`\hat{y}`{=tex}\_i\^{(t-1)}). A new tree contributes
(f_t(x_i)).

The new prediction is:

\[ `\hat{y}`{=tex}\_i\^{(t)} = `\hat{y}`{=tex}\_i\^{(t-1)}+f_t(x_i) \]

XGBoost approximates the change in loss using a second-order Taylor
expansion:

\[
```{=tex}
\begin{aligned}
Obj^{(t)}\approx
\sum_{i=1}^{n}\bigg[
&l(y_i,\hat{y}_i^{(t-1)})\\
&+g_i f_t(x_i)\\
&+\frac{1}{2}h_i f_t^2(x_i)
\bigg]
+\Omega(f_t)
\end{aligned}
```
\]

The first term is constant with respect to the new tree. It does not
affect which new tree is best, so it can be ignored during this
optimization.

The simplified objective is:

\[ `\boxed{
Obj^{(t)}
=
\sum_{i=1}^{n}
\left[
g_i f_t(x_i)
+
\frac{1}{2}h_i f_t^2(x_i)
\right]
+\Omega(f_t)
}`{=tex} \]

Interpretation:

-   (g_i): Directional information from the gradient.
-   (h_i): Curvature information from the Hessian.
-   (`\Omega`{=tex}(f_t)): Penalty for complexity of the new tree.

> \[!note\] How much mathematics is essential? For a beginner session,
> focus on the meaning of the gradient, Hessian, and regularization.
> Students do not need to reproduce the full Taylor derivation from
> memory.

## 8.5 How does XGBoost calculate a leaf value?

A decision tree groups observations into leaves. All observations in one
leaf receive the same leaf score from that tree.

For leaf (j), define:

\[ G_j=`\sum`{=tex}\_{i`\in `{=tex}I_j}g_i \]

\[ H_j=`\sum`{=tex}\_{i`\in `{=tex}I_j}h_i \]

Where (I_j) is the set of observations that fall into leaf (j).

-   (G_j): Sum of gradients in the leaf.
-   (H_j): Sum of Hessians in the leaf.

The optimal leaf score under the standard regularized second-order
objective is:

\[ `\boxed{
w_j^*=-\frac{G_j}{H_j+\lambda}
}`{=tex} \]

This equation is worth understanding.

It says that the leaf's correction depends on:

-   The combined gradient information.
-   The combined curvature information.
-   The regularization strength.

### Numerical example

Suppose one leaf has:

\[ G_j=-12,`\quad `{=tex}H_j=8,`\quad `{=tex}`\lambda=2`{=tex} \]

Then:

\[ w_j\^\*=-`\frac{-12}{8+2}`{=tex} \]

\[ `\boxed{w_j^*=1.2}`{=tex} \]

The leaf's score is positive, so it contributes a positive correction
before any learning-rate scaling.

Now increase lambda to 10:

\[ w_j\^\*=-`\frac{-12}{8+10}`{=tex} \]

\[ w_j\^\*`\approx0.667`{=tex} \]

The correction is smaller because stronger regularization discourages
large leaf scores.

> \[!question\] Ask students What does increasing lambda do to the leaf
> score in this example?
>
> **Expected answer:** It makes the leaf score smaller in magnitude,
> applying stronger L2 regularization.

## 8.6 How does XGBoost decide whether to split a node?

Suppose a tree currently has one leaf. The algorithm considers splitting
it into two children.

Should every possible split be accepted? No.

A split should improve the objective enough to justify the extra
complexity.

The split-gain formula is:

\[ `\boxed{
Gain=
\frac{1}{2}
\left[
\frac{G_L^2}{H_L+\lambda}
+
\frac{G_R^2}{H_R+\lambda}
-
\frac{(G_L+G_R)^2}{H_L+H_R+\lambda}
\right]-\gamma
}`{=tex} \]

Where:

-   (G_L,H_L): Gradient and Hessian sums in the left child.
-   (G_R,H_R): Gradient and Hessian sums in the right child.
-   (`\lambda`{=tex}): L2 regularization.
-   (`\gamma`{=tex}): Penalty for creating an additional split.

The algorithm evaluates candidate splits and prefers those with greater
gain.

Intuition:

Imagine a node containing 100 observations. A candidate split creates:

-   Left child: 60 observations.
-   Right child: 40 observations.

Does treating these as two groups allow the model to make better
predictions than treating them as one group?

If the improvement is sufficiently large, the split may be worthwhile.
If the improvement is too small, the complexity penalty discourages it.

> \[!warning\] Be precise about gamma Gamma is a threshold/penalty
> associated with the gain from an additional split. It is not simply a
> penalty on the number of trees.

## 8.7 How does XGBoost handle missing values?

Consider this small dataset:

  House      Area   Bedrooms   Price
  ------- ------- ---------- -------
  A         1,000          2      40
  B         1,500          3      60
  C         2,000    Missing      80
  D         2,500          4     100

A common approach to missing values is imputation, such as replacing a
missing number with a median.

XGBoost can also learn a **default direction** for missing values at a
split.

For a particular split, it can learn whether missing observations should
go to the left or right child, based on which direction gives a better
objective.

This does not mean every missing-data problem is automatically solved.
Missingness can be informative, and data quality and preprocessing still
matter.

## 8.8 Other XGBoost hyperparameters

  -----------------------------------------------------------------------
  Parameter               Meaning                 Effect of increasing
  ----------------------- ----------------------- -----------------------
  `n_estimators`          Number of boosting      More trees; possible
                          rounds                  overfitting

  `learning_rate` / `eta` Contribution of each    Larger updates
                          tree                    

  `max_depth`             Maximum tree depth      More complex trees

  `min_child_weight`      Minimum sum of Hessians More conservative
                          in a child              splits

  `gamma`                 Minimum loss reduction  Fewer splits
                          required for a split    

  `lambda`                L2 regularization       Smaller leaf scores

  `alpha`                 L1 regularization       Encourages sparse leaf
                                                  scores

  `subsample`             Fraction of training    Lower values add more
                          rows sampled per tree   row-sampling randomness

  `colsample_bytree`      Fraction of features    Lower values add more
                          sampled per tree        feature-sampling
                                                  randomness
  -----------------------------------------------------------------------

### Two parameters that beginners often misunderstand

**`min_child_weight`**

It is not simply the minimum number of rows in a leaf. It is the minimum
sum of Hessians required in a child node.

For some objectives, it can behave somewhat like a minimum sample
requirement, but the two are not identical.

**`subsample` and `colsample_bytree`**

-   `subsample` samples rows.
-   `colsample_bytree` samples features.

Sampling can introduce useful randomness and may help reduce
overfitting.

------------------------------------------------------------------------

# 9. Random Forest vs Gradient Boosting vs XGBoost

  -----------------------------------------------------------------------
  Property          Random Forest     Gradient Boosting XGBoost
  ----------------- ----------------- ----------------- -----------------
  Main approach     Bagging           Boosting          Boosting

  Tree training     Independent       Sequential        Sequential

  Main idea         Combine           Correct the       Correct the
                    independent       current ensemble  current ensemble
                    predictions                         with additional
                                                        optimization and
                                                        regularization

  Base learner      Decision trees    Usually small     Decision trees
                                      decision trees    

  Sequential error  No                Yes               Yes
  correction                                            

  Regularization    Tree constraints  Depends on        Explicit
                    and averaging     implementation    objective
                                      and               regularization
                                      hyperparameters   

  Parallelism       Trees can be      Limited across    Parallel work
                    trained           boosting rounds   within tree
                    independently                       construction

  Can overfit?      Yes               Yes               Yes
  -----------------------------------------------------------------------

### Analogy to remember

-   **Random Forest:** Ask many independent experts and average their
    opinions.
-   **Gradient Boosting:** Ask one expert, identify mistakes, then ask
    another expert to improve the answer.
-   **XGBoost:** Use the same sequential improvement idea, but with a
    more sophisticated optimization objective, regularization, and
    efficient implementation.

## 9.1 Is XGBoost always better than Random Forest?

No.

XGBoost often performs very well on structured/tabular data, but it is
not universally better.

Random Forest may be a useful choice when:

-   A straightforward baseline is desired.
-   You want less hyperparameter tuning.
-   Independent trees are convenient to train in parallel.
-   A boosting model appears to be overfitting noisy data.

XGBoost may be a useful choice when:

-   You want strong performance on tabular data.
-   You can tune hyperparameters.
-   Nonlinear relationships and feature interactions matter.
-   Its regularization and optimization options are useful.

The best choice depends on the dataset, objective, validation strategy,
and available computing resources.

------------------------------------------------------------------------

# 10. Assumptions and practical considerations

Tree-based boosting does not have the same assumptions as ordinary
linear regression.

It does **not** require:

-   A linear relationship between every feature and the target.
-   Normally distributed input features.
-   Normally distributed residuals.
-   Constant residual variance (homoscedasticity).
-   Features to be independent in the way that some classical
    statistical methods assume.

However, there are still important practical conditions.

## 10.1 What should we be careful about?

### 1. Training and test data should represent the same problem

If the test data comes from a very different population or time period,
performance may deteriorate. This is called distribution shift.

### 2. Features need useful information

A model cannot reliably learn a predictive relationship that is not
present in the features.

### 3. Data splitting must respect the problem

A random train-test split can be suitable for independent observations.
For time-series data, use a time-aware split. For repeated observations
from the same person or group, consider group-aware splitting to avoid
leakage.

### 4. Choose a loss function that matches the task

Examples:

-   Regression: Squared error or absolute error.
-   Binary classification: Logistic loss.
-   Multiclass classification: Multiclass log loss.
-   Ranking: Ranking-specific objectives.

### 5. Enough data is needed to generalize

A complex model can fit a small training dataset very closely without
learning patterns that generalize.

## 10.2 Other limitations to remember

-   Boosted trees can be sensitive to noisy observations and outliers,
    depending on the loss function.
-   Tree models generally do not extrapolate smoothly beyond the range
    of training examples.
-   High-cardinality categorical variables require careful handling.
-   Distribution shifts can reduce model performance.
-   Feature importance does not prove causation.
-   Large ensembles can be difficult to interpret.

## 10.3 Does XGBoost require feature scaling?

Usually, no.

Tree algorithms split features using thresholds. For example:

\[ `\text{Area}`{=tex}\<1500 \]

If area is multiplied by 1,000, the equivalent threshold also changes by
a factor of 1,000. The ordering of the observations stays the same.

Therefore, standardization and normalization are generally unnecessary
for ordinary tree-based XGBoost models.

This differs from algorithms such as KNN, SVM, and many
gradient-descent-based linear models, where feature scaling can be
important.

------------------------------------------------------------------------

# 11. Practical methodology: building an XGBoost model

Training a model is more than calling `.fit()`. A good workflow includes
understanding the task, preparing data, establishing a baseline,
evaluating, and testing.

``` mermaid
flowchart TD
    A[Understand the problem] --> B[Explore the dataset]
    B --> C[Prepare features and target]
    C --> D[Split data appropriately]
    D --> E[Build a baseline model]
    E --> F[Train XGBoost]
    F --> G[Evaluate on validation data]
    G --> H{Can performance improve?}
    H -- Yes --> I[Tune hyperparameters]
    I --> F
    H -- No --> J[Evaluate once on untouched test data]
    J --> K[Finalize model]
```

## 11.1 Step-by-step workflow

1.  **Understand the problem:** Is it regression, binary classification,
    multiclass classification, or ranking?
2.  **Explore the data:** Inspect distributions, missing values,
    outliers, target imbalance, and feature relationships.
3.  **Prepare the data:** Handle categorical variables, missingness, and
    possible data leakage.
4.  **Split the data:** Create training, validation, and test data in a
    way that respects the problem.
5.  **Create a baseline:** Compare against a simple model or a naive
    prediction.
6.  **Train XGBoost:** Choose the appropriate model class and objective.
7.  **Evaluate:** Use metrics appropriate to the task.
8.  **Tune:** Adjust learning rate, tree complexity, regularization, and
    sampling.
9.  **Finalize:** Use the untouched test set for final evaluation.

## 11.2 Evaluation metrics

### Regression

  -----------------------------------------------------------------------
  Metric                              Meaning
  ----------------------------------- -----------------------------------
  MAE                                 Average absolute difference between
                                      actual and predicted values

  MSE                                 Average squared difference;
                                      penalizes large errors more
                                      strongly

  RMSE                                Square root of MSE; expressed in
                                      the target's units

  (R\^2)                              Measures improvement over
                                      predicting the target mean,
                                      relative to target variation
  -----------------------------------------------------------------------

### Binary classification

  -----------------------------------------------------------------------
  Metric                              Meaning
  ----------------------------------- -----------------------------------
  Accuracy                            Fraction of predictions that are
                                      correct

  Precision                           Of the predicted positives, how
                                      many were actually positive?

  Recall                              Of the actual positives, how many
                                      did we identify?

  F1-score                            Harmonic mean of precision and
                                      recall

  ROC-AUC                             Measures ranking ability across
                                      classification thresholds

  PR-AUC                              Summarizes the precision-recall
                                      trade-off; often useful for
                                      imbalanced data
  -----------------------------------------------------------------------

> \[!warning\] Accuracy can be misleading Suppose 99% of customers do
> not churn and 1% do. A model that always predicts "no churn" gets 99%
> accuracy, but it detects no customers who churn. For imbalanced
> classification, examine precision, recall, F1, and precision-recall
> curves as appropriate.

## 11.3 Python: XGBoost regression

Install the required libraries:

``` bash
pip install xgboost scikit-learn pandas numpy
```

The following example assumes `X` contains appropriately prepared
features and `y` contains a continuous target.

``` python
import numpy as np

from xgboost import XGBRegressor
from sklearn.model_selection import train_test_split
from sklearn.metrics import mean_squared_error

# X = input features
# y = continuous target

X_train, X_test, y_train, y_test = train_test_split(
    X,
    y,
    test_size=0.2,
    random_state=42
)

model = XGBRegressor(
    n_estimators=100,
    learning_rate=0.05,
    max_depth=3,
    subsample=0.8,
    colsample_bytree=0.8,
    objective="reg:squarederror",
    random_state=42
)

model.fit(X_train, y_train)

predictions = model.predict(X_test)

rmse = np.sqrt(
    mean_squared_error(y_test, predictions)
)

print("RMSE:", rmse)
```

## 11.4 Python: XGBoost binary classification

This example assumes `y` contains binary labels, usually encoded as 0
and 1.

``` python
from xgboost import XGBClassifier
from sklearn.metrics import classification_report

model = XGBClassifier(
    n_estimators=100,
    learning_rate=0.05,
    max_depth=3,
    subsample=0.8,
    colsample_bytree=0.8,
    eval_metric="logloss",
    random_state=42
)

model.fit(X_train, y_train)

predictions = model.predict(X_test)

print(classification_report(y_test, predictions))
```

These are introductory examples, not complete production pipelines. They
assume features have been prepared appropriately. Categorical-feature
support depends on the XGBoost version and configuration; arbitrary
string columns should not be assumed to work automatically.

## 11.5 A simple experiment: compare model complexity

Train three models and compare their training and validation
performance.

  Model     Learning rate   Maximum depth   Number of trees
  ------- --------------- --------------- -----------------
  A                   0.1               2               100
  B                   0.1               8               100
  C                  0.01               3             1,000

Ask:

-   Which model can learn more complex patterns?
-   Which model may be more likely to overfit?
-   Why might Model C need more trees?
-   Does lower training error always mean better test performance?

The point is not to guess the winner. The point is to learn how learning
rate, tree depth, and number of trees interact.

------------------------------------------------------------------------

# 12. Common misconceptions

  -----------------------------------------------------------------------
  Misconception                       Correct understanding
  ----------------------------------- -----------------------------------
  Boosting means averaging many trees Boosting adds trees sequentially

  Every tree predicts the original    Each tree contributes to the
  target                              current ensemble; in the simple
                                      regression explanation, it learns a
                                      correction

  Residuals and gradients are always  They are identical for
  identical                           squared-error regression under the
                                      usual convention

  XGBoost is a completely different   XGBoost is an optimized
  family from Gradient Boosting       implementation of gradient-boosted
                                      trees

  More trees always improve           More trees can overfit
  performance                         

  Deeper trees are always better      Deeper trees can learn noise

  XGBoost requires feature scaling    Usually not for ordinary tree-based
                                      models

  XGBoost automatically solves all    It learns default split directions,
  missing-data problems               but data-quality issues still
                                      matter

  XGBoost is always better than       Performance depends on the data and
  Random Forest                       experimental setup

  High feature importance means a     Feature importance describes model
  feature causes the target           usage, not causation
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 13. Questions and classroom exercises

Use these questions to check understanding. Ask students to explain
their reasoning before revealing the answers.

## Exercise 1: Conceptual understanding

A decision tree produces predictions with large errors. What does
Gradient Boosting do next?

A. Deletes the first tree.\
B. Trains another tree to correct the current ensemble's errors.\
C. Trains 100 independent trees and averages them.\
D. Randomly changes the target values.

**Answer: B.** The next tree is trained to improve the predictions made
by the existing ensemble.

## Exercise 2: Calculate residuals

Suppose:

    Actual   Predicted
  -------- -----------
       100          80
       200         220
       300         250

Calculate:

\[ r_i=y_i-`\hat{y}`{=tex}\_i \]

**Answers:**

-   First observation: (100-80=+20)
-   Second observation: (200-220=-20)
-   Third observation: (300-250=+50)

**Follow-up:** Which observation is underpredicted the most?

Answer: The third observation.

## Exercise 3: Learning rate

A tree predicts a correction of 20. The existing ensemble prediction is
100.

What is the updated prediction if:

\[ `\eta=0.1`{=tex} \]

**Answer:**

\[ 100+(0.1`\times20`{=tex})=102 \]

**Follow-up:** What if the learning rate is 1?

Answer: The updated prediction is 120.

## Exercise 4: Regularization

Two XGBoost models have similar training performance:

-   Model A: `lambda = 1`
-   Model B: `lambda = 100`

Which model uses stronger L2 regularization?

**Answer:** Model B.

**Follow-up:** Does stronger regularization guarantee better test
performance?

Answer: No. Too much regularization can cause underfitting.

## Exercise 5: Algorithm selection

You have a tabular dataset with 50,000 rows and 30 features. You want to
predict customer churn.

Which models might you try?

-   Logistic Regression
-   Random Forest
-   Gradient Boosting
-   XGBoost

**Discussion:** Start with a simple baseline such as Logistic
Regression. Then compare tree-based ensembles. XGBoost is a strong
candidate, but select the model based on validation results rather than
assuming it will win.

## Exercise 6: Critical thinking

Why might a Gradient Boosting model perform worse on test data even
though its training error is extremely low?

**Expected answer:** It may have overfit the training data by learning
noise and overly specific patterns that do not generalize.

## Exercise 7: Explain the Hessian

What does the Hessian add beyond the gradient?

**Expected answer:** The gradient provides directional information. The
Hessian provides information about curvature, or how the gradient
changes as predictions move.

## Exercise 8: Compare bagging and boosting

Why can Random Forest trees be trained independently, while Gradient
Boosting trees are usually trained sequentially?

**Expected answer:** Each Random Forest tree can be built independently
from its sample. In boosting, the next tree depends on the predictions
and errors of the current ensemble.

------------------------------------------------------------------------

# 14. The whole topic in one mental model

``` mermaid
flowchart TD
    A["Ensemble learning<br/>Combine multiple models"] --> B["Bagging"]
    A --> C["Boosting"]
    B --> D["Independent trees<br/>Example: Random Forest"]
    C --> E["Sequential learners<br/>Each improves the ensemble"]
    E --> F["Gradient Boosting<br/>Use negative gradients to guide corrections"]
    F --> G["XGBoost<br/>Second-order information + regularization + engineering optimizations"]
```

## Equations worth remembering

  ----------------------------------------------------------------------------------------------------------------------------------
  Concept                             Equation
  ----------------------------------- ----------------------------------------------------------------------------------------------
  Residual                            (r_i=y_i-`\hat{y}`{=tex}\_i)

  Gradient Boosting update            (F_m(x)=F\_{m-1}(x)+`\eta `{=tex}h_m(x))

  Pseudo-residual                     (r\_{im}=-`\frac{\partial L}{\partial F(x_i)}`{=tex})

  XGBoost objective                   (`\text{Objective}`{=tex}=`\text{Loss}`{=tex}+`\text{Regularization}`{=tex})

  Tree regularization                 (`\Omega`{=tex}(f)=`\gamma `{=tex}T+`\frac{1}{2}`{=tex}`\lambda`{=tex}`\sum`{=tex}\_jw_j\^2)

  Optimal leaf score                  (w_j\^\*=-`\frac{G_j}{H_j+\lambda}`{=tex})

  Split gain                          Improvement from splitting, minus the complexity penalty
  ----------------------------------------------------------------------------------------------------------------------------------

------------------------------------------------------------------------

# 15. Suggested flow for an 80-minute mentoring session

This is a sequence of topics, not a minute-by-minute schedule.

  -----------------------------------------------------------------------
  Section                             Teaching focus
  ----------------------------------- -----------------------------------
  Prerequisites and ensembles         Decision trees, bagging, boosting

  Boosting intuition                  Sequential error correction

  Gradient Boosting                   Loss, gradients, pseudo-residuals,
                                      ensemble update

  Worked example                      Calculate residuals and update
                                      predictions together

  Hyperparameters                     Learning rate, tree depth, number
                                      of trees

  XGBoost introduction                Why it was developed and what it
                                      adds

  XGBoost mathematics                 Objective, regularization,
                                      gradient, Hessian, leaf score,
                                      split gain

  Practical implementation            Train and evaluate a basic model

  Review                              Misconceptions and questions
  -----------------------------------------------------------------------

## Teaching priorities for beginners

If students are new to the topic, prioritize these ideas:

1.  Why is another tree needed?
2.  What does it mean to correct an existing prediction?
3.  How do we calculate a residual?
4.  Why is the negative gradient a generalization of the residual?
5.  What does the learning rate control?
6.  Why does XGBoost penalize complexity?
7.  What do the gradient and Hessian tell us?
8.  How does XGBoost decide whether a split is useful?

Do not spend too much time asking beginners to memorize the full
split-gain derivation. It is more valuable for them to understand that
XGBoost evaluates whether a split improves the objective enough to
justify the added complexity.

------------------------------------------------------------------------

# 16. Further reading

These resources are useful for going deeper after the session.

1.  **Original XGBoost paper:** Chen and Guestrin, *XGBoost: A Scalable
    Tree Boosting System* (2016). [Read the
    paper](https://arxiv.org/abs/1603.02754).
2.  **Official XGBoost documentation:** [XGBoost
    documentation](https://xgboost.readthedocs.io/en/stable/).
3.  **Scikit-learn ensemble documentation:** [Gradient Boosting and
    ensemble
    methods](https://scikit-learn.org/stable/modules/ensemble.html#gradient-boosting).
4.  **StatQuest:** [StatQuest YouTube
    channel](https://www.youtube.com/@statquest) --- useful visual
    explanations of Gradient Boosting and XGBoost.

------------------------------------------------------------------------

# 17. Final takeaway

> \[!success\] If students remember only one thing **Gradient Boosting
> builds a model step by step. Each new tree learns how to improve the
> predictions made by the ensemble so far. XGBoost follows this same
> idea, while adding a regularized objective, second-order optimization
> information, and efficient implementation techniques.**

The most important conceptual chain is:

**Ensemble learning → Boosting → Loss function → Negative gradient → New
tree → Updated prediction → Repeat → XGBoost enhancements.**
