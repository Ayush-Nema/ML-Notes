## **1. Imagine a 2D space**
Suppose you have a dataset with two features:
- X-axis: Age
- Y-axis: Salary
    
You want to find the 5 nearest neighbors of a query point using KNN.

![K-Nearest Neighbors (KNN)](https://images.openai.com/static-rsc-4/-UxuLGqx3F4IE4CFtz2MBhNlq5tNtY98hggMQbLO19QRdY5RfG5ZJ55iRNjG9VPDm1L1vVsQ8h4BdbhUw0HJITBhjbjxl4KdrH_AzCLyTy_sVlbze_M1nYkPoaIiQwiIDfr7GZCjPPeST4Ubd1kgYHzfuWYp-unUPbJKlIq-WUQ?purpose=inline)

Finding nearby points is relatively straightforward because the data occupies a 2D space.

## **2. Now increase the dimensions**
Imagine adding more features:

| Dimensions | Features                           |
| ---------- | ---------------------------------- |
| 2D         | Age, Salary                        |
| 3D         | Age, Salary, Experience            |
| 4D         | Age, Salary, Experience, Education |
| 100D       | 100 different features             |

Something interesting happens as dimensions increase.
**The volume of the space grows exponentially, and your data becomes increasingly sparse.**

Let's understand this with an example.

## **3. The most important intuition: Sparsity**
Imagine you want to cover a space with data points.

In 1D, suppose you want 10 equally spaced points.
In 2D, to maintain similar coverage, you need 10 points along each dimension:
$$10 \times 10 = 100$$
In 3D:
$$10 \times 10 \times 10 = 1000$$
In 10D:
$$10^{10} = 10,000,000,000$$

| Number of points needed for comparable coverage |            |
| ----------------------------------------------- | ---------- |
| 1D                                              | 10         |
| 2D                                              | 100        |
| 3D                                              | 1,000      |
| 5D                                              | 100,000    |
| 10D                                             | 10 Billion |
Illustration assuming 10 divisions along every dimension.
This means that if you have a fixed amount of training data, adding more dimensions makes the data increasingly sparse.

## **4. Why is this a problem for KNN?**
Remember how KNN works:
1. Calculate distances from the query point to all data points.
2. Sort distances.
3. Pick the K nearest neighbors.
    
In high-dimensional space, something problematic happens:
**The nearest neighbors may not be meaningfully closer than the farthest neighbors.**

For example, imagine:

| Dimension | Nearest point | Farthest point |
| --------- | ------------- | -------------- |
| 2D        | 2             | 15             |
| 10D       | 12            | 20             |
| 100D      | 95            | 105            |
Illustrative distances, not actual experimental measurements.
Notice that the difference between nearest and farthest distances becomes relatively small.
As a result, identifying genuinely similar neighbors becomes difficult.
This is particularly problematic for KNN because its predictions depend heavily on meaningful distances.

## **5. So where does your understanding fit?**
You mentioned the Euclidean distance formula:
$$d(x,y)=\sqrt{\sum_{i=1}^{n}(x_i-y_i)^2}$$
You are right about the computational aspect:
- More dimensions mean more subtractions.
- More squaring operations.
- More additions.
- One square-root operation per distance calculation.

However, the square-root operation isn't the main problem.
There are actually two different challenges:

|Challenge|Meaning|
|---|---|
|Computational complexity|More dimensions mean more calculations.|
|Statistical/geometric problem|Data becomes sparse, and distances become less informative.|
The second one is the actual curse of dimensionality.

## **6. How do we deal with it?**
Some common techniques include:
- **Feature selection:** Remove irrelevant or redundant features.
- **PCA (Principal Component Analysis):** Reduce the number of dimensions while retaining as much variance as possible.
- **Dimensionality reduction:** Represent data using fewer meaningful features.

**The one thing I want you to remember:**
The curse of dimensionality means that as the number of features increases, the amount of data needed to maintain meaningful coverage of the feature space grows exponentially.
This is why KNN can perform well with 2–5 meaningful features but struggle with hundreds of features.
