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

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP4/Documentation/task1%20file%20code.PNG)

LogFilesStreaming.scala:

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP4/Documentation/task1%20stream%20code.PNG)

**Input:**
" Lorem.txt.txt"

**OUTPUT:**

Log files are generated

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP4/Documentation/task%201%20op1.PNG)

streaming data, Word count is displayed 

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP4/Documentation/task%201%20op.PNG)



**Task 2:**

Generating the streaming data from the command prompt using TCP socket 

give command "nc " in prompt
Then give nc -l -p <port number>

enter the text in the cmd prompt

**CODE:**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP4/Documentation/Task2%20code.PNG)

**Input:**

" Input is given in the command prompt"

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP4/Documentation/task%202%20input.PNG)


**OUTPUT:**

spark streaming displayed the Word count for the input given in command prompt

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP4/Documentation/task%202%20op1.PNG)

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP4/Documentation/task%202%20op2.PNG)

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP4/Documentation/task%202%20op3.PNG)


**Video Link:** 

Here i am attaching the video link for this ICP.. [https://youtu.be/r_B5TZXyhoc](https://youtu.be/r_B5TZXyhoc)

**Limitations:**

Faced few System errors and after changing the loop in file.scala able to generate the log files and able to get the streaming data

**Reference:**

https://spark.apache.org/docs/2.2.0/streaming-programming-guide.html

https://www.edureka.co/blog/spark-streaming/