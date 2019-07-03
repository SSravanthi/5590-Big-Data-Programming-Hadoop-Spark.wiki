# Module 2: ICP1

**Objective:**

To perform Spark RDD's transformations and actions using the mapreduce algorithms in Intellij.

**Overview:**
Apache Spark is a unified analytics engine for big data processing, with built-in modules for streaming, SQL, machine learning and graph processing.

**Problem Statement:**

1. Write a spark program with an interesting use case using text data as the input and program should have at least Two Spark Transformations and Two Spark Actions. 

2. Perform Secondary Sorting

3. Perform Character Count

**Features:**

* Install spark

* Install Intellij and its plugins Scala

* sbt built

### Task 1:

* In spark RDD operations, we have two things -Transformations and Actions.

* For the given task we have to perform any two tranformations and any two actions.

* In the wordcount source code, already few transformations (map,flatmap,reducebykey) are used. 

* Actions like (savetotextfile,count) are used.

**WordCount Code:**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2%20-ICP1/Documentation/WordCountCode.PNG)

**_Now i have performed the below operations for the given task:_**
Performed the below Transformations - Filter, SortByKey, Distinct
Performed the below RDD Actions - Count, take

_**1. Filter Transformation:** It is similar by sql statement like a where clause._

**Code:**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2%20-ICP1/Documentation/FilterTransformation-code.PNG)

**Output:**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2%20-ICP1/Documentation/Task1%20-Filter%20Transformation.PNG)

_**2. SortBykey Transformation :** This will display all the odd,even output in one file.(partitions in one file)_

**Code:**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2%20-ICP1/Documentation/SortByKey%20Transformationcode.PNG)

**Output:**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2%20-ICP1/Documentation/Task1%20-SortByKey%20Transformation.PNG)

_**3.Distint Transformation:** This will display the distinct words in the input text_

**Code:**

![]( https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2%20-ICP1/Documentation/DistinctTransformationcode.PNG)

**Output:**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2%20-ICP1/Documentation/Task1%20-DistinctTransformation.PNG)

_**4. Count Action:** This action will give the count of words in the txt file._

**Code:**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2%20-ICP1/Documentation/CountActtioncode.PNG)

**Output:**

![]( https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2%20-ICP1/Documentation/Task%201%20-%20Count%20Action.PNG)


_**5. Take Action: **This action will display the output in the given number of rows._

**Code:**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2%20-ICP1/Documentation/Takeactioncode.PNG)

**Output:**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2%20-ICP1/Documentation/Task1-Take%20action.PNG)

**Task 2: Secondary Sorting**
We are performing the partitioning of the map values which will do group by with comparing the common values as  a KEY and the tuple values will be taken as VAlUES .

**Input:**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2%20-ICP1/Documentation/Input1.PNG)

**Code:**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2%20-ICP1/Documentation/secondarysortingcode.PNG)

**Output:**


![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2%20-ICP1/Documentation/Task2-SecondarySorting.PNG)

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2%20-ICP1/Documentation/secondarysort.PNG)

**Bonus : Character Count**

**Code:**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2%20-ICP1/Documentation/CharCountCode.PNG)

**Output:**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2%20-ICP1/Documentation/Bonus-CharcterCount.PNG)

**Video Link:** https://youtu.be/a_g-HvM6MGI

**Reference Links:**

https://stdatalabs.com/2017/02/mapreduce-vs-spark-secondary-sor/

https://www.quora.com/What-is-secondary-sort-in-Hadoop-and-how-does-it-work

https://www.oreilly.com/library/view/data-algorithms/9781491906170/ch01.html