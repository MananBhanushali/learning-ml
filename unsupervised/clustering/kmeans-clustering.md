# K-Means Clustering

![K-means Clustering](../../images/k-means-clustering.png)

**In this case, we have 30 training examples (m=30), two features x1 and x2 (n=2), and we divide the data into 2 clusters (k=2)**

​The first step is to ​randomly initialize K cluster centroids, ​Mu 1, Mu 2, ​through Mu k.

**Mu 1 and Mu 2 ​are vectors which have ​the same dimension as our training examples, ​X(1) through say X(30).** ​All of these are lists of two numbers or they're ​two-dimensional vectors or whatever ​dimension the training data had. 

​Having randomly initialized the K cluster centroids, ​K-means will then repeatedly carry ​out the two steps, i.e. assign points to cluster ​centroids, and recalculating the cluster centroids.  

For I equals 1 to m for all m training examples, ​we're going to set c^i to be equal to the index, ​which can be anything from 1 to K of ​the cluster centroid closest to the training example x^i. 

​Mathematically we can write this out ​as computing the distance ​between x^i and Mu k. ​What we want to find is the value of ​k that minimizes this, ​because that corresponds to the cluster centroid Mu k ​that is closest to the training example x^i. ​Then the value of k that minimizes this ​is what gets set to c^i. 

​When you implement this algorithm, ​you find that it's actually a little ​bit more convenient to minimize ​the squared distance because the cluster centroid with ​the smallest square distance should be the ​same as the cluster centroid with the smallest distance.

​The second step is to move the cluster centroids. ​What that means is for k=1 to K (​the number of clusters), ​We're going to set ​the cluster centroid location to be updated to ​be the average or the mean of the points ​assigned to that cluster k. 

**​Now, there is one corner case of this algorithm, ​which is what happens if ​a cluster has zero training examples assigned to it. ​In that case, the second step, Mu k, ​would be trying to compute the average of zero points. ​That's not well-defined. ​If that ever happens, ​the most common thing to do is to ​just eliminate that cluster. We end up with K minus 1 clusters.** 

​Or if you really, really need ​K clusters an alternative would be to just ​randomly reinitialize that cluster centroid ​and hope that it gets assigned at ​least some points next time round. ​But it's actually more ​common when running K-means to just ​eliminate a cluster if no points are assigned to it. 

## Optimization Objective

![K-means Cost Function](../../images/kmeans-cost-function.png)

**The K-means Cost Function (called the Distortion Function) is the average squared distance between every training example x(i) ​and the location of the cluster centroid to which the training example x(i) has ​been assigned.**   

**The K means algorithm is trying to find locations of ​cluster centroids that minimizes this squared distance.**  

![K-means Cost Function 2](../../images/kmeans-cost-function-2.png)

**The first part of K-means algorithm (where we assign points to cluster centroids) updates c1 to cM to try to minimise the cost function, while keeping mu1 to muK fixed.**

**In the second part, we update mu1 to muK (to be the mean of the location of points in that cluster), while leaving c1 to cM fixed.**

So the fact that the K-means algorithm is optimizing a cost function J ​means that it is guaranteed to converge. That is **on every single iteration, the distortion cost function should go down or stay the same**. 
 
When the cost function stays the same or is decreasing very slowly after each iteration, we can say that it has converged and stop.

## Initiliazing K-means

For the iniitialization step (assigning initial random cluster centroids), we **first choose a value of K<m**, where k is the number of clusters and m is the number of training examples (so that each cluster has atleast one training example). Then, we **randomly pick k training examples and assign them to mu1, mu2, ... muK.**

Depending on how we choose the random initial centroids, K-means may end up with different final results.

![K-means Initializing](../../images/k-means-initializing.png)

To have a better chance at finding a good clustering like the one at the top here, what we can do is run k-means multiple times and calculate the cost function for all of the solutions, and pick the solution with the lowest cost function.

## Choosing the number of clusters

One of the methods of deciding the number of clusters is the elbow method, where we plot the graph of No.of clusters vs Cost Function J, and select the value of K after which the cost function does not decrease sharply.

![Choosing the value of k](../../images/choosing-the-value-of-k.png)

But this method is not that effective, since the right value of k is often ambiguous.

>[!NOTE]
Don't choose the value of k that minimises cost, since that will always choose the maximum value of k, which might not be optimal.

![Choosing the value of k 2](../../images/choosing-the-value-of-k-2.png)

