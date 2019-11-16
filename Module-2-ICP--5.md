# GraphX & Graph Frame

## GraphFrames Overview

GraphFrames is a package for Apache Spark which provides DataFrame-based Graphs. It provides high-level APIs in Scala, Java, and Python. It aims to provide both the functionality of GraphX and extended functionality taking advantage of Spark DataFrames. This extended functionality includes motif finding, DataFrame-based serialization, and highly expressive graph queries.


## What are GraphFrames?

GraphX is to RDDs as GraphFrames are to DataFrames.

GraphFrames represent graphs: vertices (e.g., users) and edges (e.g., relationships between users). If you are familiar with GraphX, then GraphFrames will be easy to learn. The key difference is that GraphFrames are based upon Spark DataFrames, rather than RDDs.

GraphFrames also provide powerful tools for running queries and standard graph algorithms. With GraphFrames, you can easily search for patterns within graphs, find important vertices, and more. Refer to the User Guide for a full list of queries and algorithms.

**Features:**

* Speed: GraphX competes on performance with the fastest graph systems while retaining Spark's flexibility, fault tolerance, and ease of use.

* Community: Graph X is developed as part of the Apache Spark project. It thus gets tested and updated with each Spark release.

* Algorithms

* Flexibility

## Use case - Source code

![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/Module%202%20ICP%205/Documentation/Source%20Code%201.PNG)

![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/Module%202%20ICP%205/Documentation/Source%20Code%202.PNG)

![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/Module%202%20ICP%205/Documentation/Source%20Code%203.PNG)

## Use Case - Output 

![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/Module%202%20ICP%205/Documentation/Output%202.PNG)

![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/Module%202%20ICP%205/Documentation/Output%203.PNG)

![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/Module%202%20ICP%205/Documentation/Output%204.PNG)

![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/Module%202%20ICP%205/Documentation/Output%205.PNG)

![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/Module%202%20ICP%205/Documentation/Output%206.PNG)

![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/Module%202%20ICP%205/Documentation/Output%207.PNG)

## Limitations

* Issues encountered with version of the Scala being that graph frame has got compatibility issues
* Graphframe requires resolver group to resolve the required dependency.