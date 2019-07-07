**Module 2: ICP2**

**Problem Statement:**

1. Merge Sort Algorithm : Merge Sort is a Divide and Conquer algorithm. It divides input array in two halves, calls itself for the two halves and then merges the two sorted halves. The merge () function is used for merging two halves. The merge (arr, l, m, r) is key process that assumes that arr[l..m] and arr[m+1..r] are sorted and merges the two sorted sub-arrays into one.
Create a Map-Reduce Program to perform Merge-Sort Algorithm in Spark.

2. Breadth First SearchImplement Breadth First Search in Graph in Apache Spark

3. Bonus Point : Implement depth first search in graph in Apache Spark.

**Features:**

* Install Intellij 

* Install spark plugin and scala in intellij

**Code and Ouput Snippets**

### Task 1:

Merge sorting: This is one of the sorting technique of the data structures. In a given array it will divide all the elements to half and consider as right array, left array. Then it will sort the right array elements and left array elements in the list. afterwards it will merge the sorted left and right array elements.

Here i have performed merge sort using spark RDD Transformation just by sortBYKey 

### CODE:

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2%20-%20ICP2/Documentation/MSORT%20code%20with%20sortbykey.PNG)

### INPUT:
The given input array is : []
 And sorted the each element by ascending using sortByKey

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2%20-%20ICP2/Documentation/MSORT%20input.PNG)

### OUTPUT:

![]( https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2%20-%20ICP2/Documentation/MergeSort%20with%20sortbykey.PNG)

Here i have performed merge sort algorithm using spark context

### CODE:

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2%20-%20ICP2/Documentation/MergeSort.PNG)

Sorting function

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2%20-%20ICP2/Documentation/sortingarray.PNG)

Merge Function

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2%20-%20ICP2/Documentation/Merge.PNG)

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2%20-%20ICP2/Documentation/Merge%20continuation.PNG)

### INPUT:
The given input array is : [ ]
![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2%20-%20ICP2/Documentation/MergeSort%20input%20code.PNG)

### OUTPUT:

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2%20-%20ICP2/Documentation/MergeSorting.PNG)

### Task 2:

Breadth First Search: we are using queue to implement BFS with FIFO method (first in first out). It is a traversing using graph nodes which is close to root and visiting level by level. In this first we visit root node(source or starting vertex) and we add that node to our queue and also we will add adjacent nodes to the vertex in the queue. We compare the vertex node with the destination node if it is not matched then we perform dequeue.
By using FIFO we dequeue the first element in queue and mark it as visited in the list.  Similarly it will continue by each level and finally when we reach to the destination node, we will mark all the visited nodes in the list.

### CODE SNIPPET:

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2%20-%20ICP2/Documentation/BFS%20code.PNG)

### INPUT:

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2%20-%20ICP2/Documentation/BFS%20input.PNG)

### OUTPUT:

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2%20-%20ICP2/Documentation/BFS%20output.PNG)


I have attached the link of the video for ICP2 Module 2 here. Link is: 



**References:**

* https://spark.apache.org/docs/latest/rdd-programming-guide.html

* https://www.tutorialspoint.com/apache_spark/advanced_spark_programming.htm

* https://www.datacamp.com/community/tutorials/apache-spark-pytho

* https://data-flair.training/blogs/spark-rdd-operations-transformations-actions/

* Breadth  First Search:  http://www.theanalyticsuniverse.com/breadth-first-search-algorithm-bfs-in-apace-spark

* Merge Sort:  https://www.geeksforgeeks.org/merge-sort/

