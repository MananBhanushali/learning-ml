# Clustering and K-means Clustering Introduction

​In supervised learning, the dataset included ​both the inputs x as well as the target outputs y. ​In contrast, in unsupervised learning, ​you are given a dataset with just x, ​but not the target labels y. 
We ask the algorithm to ​find something interesting about the data, ​that is to find some interesting ​structure about this data. 

​A clustering algorithm looks at ​a number of data points and ​automatically finds data points that are ​related or similar to each other. It looks at the dataset like this and tries to ​see if it can be grouped into clusters, ​meaning groups of points that are similar to each other. 

# K-means Clustering

**K-means clustering ​repeatedly does two different things. ​The first is assign points to cluster centroids and ​the second is move cluster centroids.**

![K-Means Clustering Step 1](../../images/kmeans-step1.png)

The very first step is it will randomly pick two points, ​which are shown here as a red cross and the blue cross, ​at where might be the centers of two different clusters. ​This is just a random initial guess and they're not particularly good guesses.

​After it's made an initial guess at where the cluster centroid is, ​it will go through all of the examples, and for each of them it will check if it is closer to the red cluster centroid or the blue cluster centroid. It will assign each of these points to whichever of the cluster ​centroids it is closer to.

![K-Means Clustering Step 2](../../images/kmeans-step2.png)

In the second step, ​it'll look at all of the red points and take an average of them, and it will move the red cross to whatever is the average ​location of the red dots. It will do the same for blue dots as well.

Now we keep repeating step 1 and step 2.

​If we keep on doing those two steps, we find that there are no more changes to ​the colors of the points or to the locations of the clusters centroids. ​And so this means that at this point the K-means clustering algorithm has ​converged, ​Because applying those two steps over and over, results in no further ​changes to either the assignment to point to the centroids or ​the location of the cluster centroids. 

