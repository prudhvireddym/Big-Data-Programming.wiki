# Apachi Spark Streaming

Spark Streaming is an extension of the core Spark API that enables scalable, high-throughput, fault-tolerant stream processing of live data streams. Data can be ingested from many sources like Kafka, Flume, Kinesis, or TCP sockets, and can be processed using complex algorithms expressed with high-level functions like map, reduce, join and window. Finally, processed data can be pushed out to filesystems, databases, and live dashboards. In fact, you can apply Spark’s machine learning and graph processing algorithms on data streams.

## Features

*** Scaling**: Spark Streaming can easily scale to hundreds of nodes.

* **Speed**: It achieves low latency.

* **Fault Tolerance**: Spark has the ability to efficiently recover from failures.

* **Integration**: Spark integrates with batch and real-time processing.

* **Business Analysis**: Spark Streaming is used to track the behavior of customers which can be used in business analysis.


## Challenge 1:

Spark Streaming using log file generator.

**Procedure**

Use a Scala class to write the text files into log directory subsequently getting streamed by the other process. Its also observed that the process is not real time but its run the process in batch.

### Code for log file creation

![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/Module%202%20ICP%204/Documentation/Writing%20Log.PNG)

### Output : 

![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/Module%202%20ICP%204/Documentation/Writing%20Log%20Output.PNG)

### Code for streaming the log files

![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/Module%202%20ICP%204/Documentation/Log%20Streaming.PNG)

### Output : 

![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/Module%202%20ICP%204/Documentation/Log%20Streaming%20Output.PNG)

### TCP Streaming Code

![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/Module%202%20ICP%204/Documentation/TCP%20Streaming.PNG)

### Netstat Command

![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/Module%202%20ICP%204/Documentation/Netstat%20TCP.PNG)

### Output: 

![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/Module%202%20ICP%204/Documentation/TCP%20Streaming%20Output.PNG)

### Configuration : 

• Go https://joncraton.org/files/nc111nt.zip

• Unzip the files and use nc as password

• Go to environment variables

• Select Path and Add new path as you location to netcat folder.

• Open command line

• Type nc to check either netcat is working or not

### Limitations

• No Support for Real-time Processing

• Problem arises with Small Files

• Expensive

• Latency

• Manual Optimization

**References:**

[https://www.edureka.co/blog/spark-streaming/#What_Is_Streaming](https://www.edureka.co/blog/spark-streaming/#What_Is_Streaming)
[https://github.com/rsanchez-wsu/jfiles/wiki/Windows-10-Telnet-&-NetCat](https://github.com/rsanchez-wsu/jfiles/wiki/Windows-10-Telnet-&-NetCat)
[https://spark.apache.org/docs/2.2.0/streaming-programming-guide.html#overview](https://spark.apache.org/docs/2.2.0/streaming-programming-guide.html#overview)