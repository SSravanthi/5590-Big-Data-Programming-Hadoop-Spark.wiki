Welcome to the 5590-Big-Data-Programming-Hadoop-Spark wiki!

# ICP1

# Task:
Given two datasets needs to be appended and to visualize in HUE - hadoop user experience in cloudera

The two data sets are : word_list.txt and shakespear.txt.

# Procedure:
 i followed the below commands in terminal

-> hadoop fs - copyFromLocal (address of file1) - copies the local file to hadoop

-> hadoop fs - ls ( to view the copied file)

-> hadoop fs - appendToFile  (address of file2 ) name of file1 - appends the file2 to my file1

-> hadoop fs -cat file1 - Displays the file which has been appended.


![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP1/Documentation/Terminal.PNG)

Now open the hue in cloudera browser then open the files location to view the appended file.

[Appended File](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP1/Documentation/word_list.txt)



# **Output Screenshot: Visualization in HUE**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP1/Documentation/Hue%20view%20file.PNG)

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP1/Documentation/Hue%20Visualization.PNG)

