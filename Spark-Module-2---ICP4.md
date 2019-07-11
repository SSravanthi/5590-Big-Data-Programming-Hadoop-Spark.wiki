**Module 2: ICP 4**

**Overview:** 

Spark Streaming is an extension of the core Spark API that enables scalable, high-throughput, fault-tolerant stream processing of live data streams. ... Spark Streaming provides a high-level abstraction called discretized stream or DStream, which represents a continuous stream of data.

**Problem Statement:**

1.Spark Streamingusing Log File Generator: 
Spark Streaming using log file generator. Use the instructions in the slides

2.Spark Streamingfor TCP Socket: 
Write a spark word count program of Spark Streaming received from a data server listening on a TCP socket.
Hint:For Netcat utility in Windows
https://github.com/rsanchez-wsu/jfiles/wiki/Windows-10-Telnet-&-NetCat

Features:
Install netcat and telnet
run in command prompt for streaming data

Task 1:

Generating the streaming data from log files

**CODE:**

**Input:**


**OUTPUT:**

**Task 2:**

Generating the streaming data from the command prompt using TCP socket 

**CODE:**

**Input:**


**OUTPUT:**


**Limitations:**

Faced few System errors and after changing the loop in file.scala able to generate the log files and able to get the streaming data

**Reference:**

https://spark.apache.org/docs/2.2.0/streaming-programming-guide.html

https://www.edureka.co/blog/spark-streaming/