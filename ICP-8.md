## APACHE SPARK
Apache Spark is an open-source distributed general-purpose cluster-computing framework. Spark provides an interface for programming entire clusters with implicit data parallelism and fault tolerance. Originally developed at the University of California, Berkeley's AMPLab, the Spark codebase was later donated to the Apache Software Foundation, which has maintained it since.

## ICP Problems
### Use Case 1:
Write a spark program with an interesting use case using text data as the input and program should have at least Two Spark Transformations and Two Spark Actions. 

**Algorithm:** 
 The algorithm applies transformations like flatmap and map to do the mapper part adding 1 against all the words, which then uses transformation as reduceByKey to further reduce and do the count. Actions would be it saves files as text.

**Input:**

![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/ICP%208/Documentation/Wordcount%20input.PNG)

**Output:**

![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/ICP%208/Documentation/Worcount%20Output.png)

## Inverted Index
Inverted Index problem is about mapping the words that are not in stopwords repetetion in each documents and the name of the document they are repeated in.
Algorithm:
algorithm reads the stop words and then applies filter to not count these stop words and then read the whole pages of the files and then map one against other to get the final word repetitions level in each file and then finally maps the word, repetitions and file name.

**Input:**

![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/ICP%208/Documentation/Inverted%20Index.png)

**Code:**

![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/ICP%208/Documentation/InvertedIndex.PNG)

**Output:**

![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/ICP%208/Documentation/Inverted%20Index%20Output.png)


## Grouping With managers
Every manager would have reporting employees who would be grouped as with managers and then printed into output directory.
Algorithm:
algorithm applies map to split out each key and value from the input read text file and then applies groupByKey to map the reporting employees to the managers.

**Inputs:**

![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/ICP%208/Documentation/Grouping%20With%20Manager.png)

**Output:**

![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/ICP%208/Documentation/Grouping%20With%20Manager%20-%20Output.png)


## Secondary Sorting
Here the algorithm reads the key values based values and then maps to the RDD using trasnformation logic map and then followed by the usage of the list to club the values with same key and then sort them out before writing to the final output.

**Inputs:**

![](https://raw.githubusercontent.com/charantej224/icp8_bigdata_hadoop_spark/master/images/in_secondary_Screenshot%20from%202019-10-15%2018-09-04.png)

**Code:**

![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/ICP%208/Documentation/Secondory%20Sorting.PNG)

**Output:**

![](https://raw.githubusercontent.com/charantej224/icp8_bigdata_hadoop_spark/master/images/out_secondary_Screenshot%20from%202019-10-15%2018-09-45.png)