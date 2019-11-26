## GraphFrames Overview
GraphFrames is a package for Apache Spark which provides DataFrame-based Graphs. It provides high-level APIs in Scala, Java, and Python. It aims to provide both the functionality of GraphX and extended functionality taking advantage of Spark DataFrames. This extended functionality includes motif finding, DataFrame-based serialization, and highly expressive graph queries.

## What are GraphFrames?

GraphX is to RDDs as GraphFrames are to DataFrames.

GraphFrames represent graphs: vertices (e.g., users) and edges (e.g., relationships between users). If you are familiar with GraphX, then GraphFrames will be easy to learn. The key difference is that GraphFrames are based upon Spark DataFrames, rather than RDDs.

GraphFrames also provide powerful tools for running queries and standard graph algorithms. With GraphFrames, you can easily search for patterns within graphs, find important vertices, and more. Refer to the User Guide for a full list of queries and algorithms.

## Use Case 1

![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/Module%202%20ICP%206/Images/Program%201.PNG)

![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/Module%202%20ICP%206/Images/Program%202.PNG)

![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/Module%202%20ICP%206/Images/Program%203.PNG)

1.  Import the dataset as a csv file and create data frames directly on import than create graph out of the data frame created.

2. Triangle Count

* every vertices would be listed for neighbor vertices based on connected edges.
* loop through each of the neighbor vertices and find its neighbor vertex.
* find the intersection between vertex from step1 and vertex from step2, that should give connected triangles. outputs


3. Find Shortest Paths w.r.t. Landmarks

* shortest path algoritms are usually greedy in nature. at the first step calculate the distance between current node to next node.
* move the pointer with weight added to all neighbor nodes. keep doing the same until the result node is arrived.
* having sum of values between all nodes, we should be able to find out shortest of all paths until the last node is met.

4. Apply Page Rank algorithm on the dataset.
Algorithm:
* Initialize each page’s rank to 1.0.
* On each iteration, have page p send a contribution of rank(p)/numNeighbors(p) to its neighbors (the pages it has links to).
* Set each page’s rank to 0.15 + 0.85 * contributions Received. *The last two steps repeat for several iterations, during * which the algorithm will con‐ verge to the correct PageRank value for each page. In practice, it’s typical to run about 10 iterations.

![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/Module%202%20ICP%206/Images/Output%200.PNG)

![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/Module%202%20ICP%206/Images/Program%203.PNG)

## Limitations

* Issues encountered with version of the Scala being that graph frame has got compatibility issues
* Graphframe requires resolver group to resolve the required dependency.