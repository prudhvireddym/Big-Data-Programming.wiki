# Map Reduce Program For Matrix Multiplication

Here we give 2 input files consisting of 2 matrices for example the first matrix M Containing (IxJ) rows and columns the second matrix containing (jxK) rows and columns we will be performing matrix multiplication on both the matrices using Mapreduce and store the output in an output file. 

## INPUT M.txt
![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/ICP3/Documentation/Input/Input%20M.PNG)

## INPUT N.txt
![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/ICP3/Documentation/Input/Input%20N.PNG)

* First we create matrixmultiply folder in cloudera along with input and output folders.
* Next we send the M.txt and N.txt matrix input files to the input directory in cloudera.
![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/ICP3/Documentation/steps1.PNG)

* Next we create the jar file for our coude using the below command.
![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/ICP3/Documentation/steps2.PNG)

* The map function is used to produce key, value pairs for the input data. 
* Next the reduce function uses the output of map function to produce key value pairs and producing the required output to HDFS.

## Output
![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/ICP3/Documentation/Output/Output.PNG)


