 # **Module-1 : ICP3**

# **Problem Statement:**

Create a Map-Reduce algorithm that performs a Matrix Multiplication.

# **Features:**

**code:**

In MatrixMultiply.main(), given input elements array is not greater than or equal to 2 it will show an error.

By creating the configuration object to set dimensions for m,n,p

Creating a java object as job to hold inputformat , outputformat, mapper class , reducer class.

In Map.java file, n if condition 2 tuples.1 had created by passing i and k i,e is using dimensions of m,p of values in it and 2 tuple had. 

created by parsing name of matrices,j and values.

In else statement,tuple had created by parsing name of another matrix,j,k,values in it.

In Reducer java file, By using hashmap creating two matrices as A and B as shuffle phase and adding the sum of products that were taken as input from map phase.

# **Configurations:**

* Install Virtual Box

* Install Cloudera and open in vm

* Install Intelij in cloudera and run by the command.

# **Programming elements:**

* Hadoop MapReduce

* HDFS

* Maven project - Intelij IDE

# **Problem Explaination and Solution:**

A matrix multiply is performing the multiplication of elements by rows and columns, then summation of whole element of array. Suppose we have a axb matrix M, whose element in row i and column j will be denoted m_{ij} and a bxc matrix N whose element in row j and column k is donated by n_{jk} then the product P = MN will be axc matrix P whose element in row i and column k will be donated by P_{ik}, where P(i,k) = m_{ij} * n_{jk}. The value in row i and column k of product matrix P will be:P_{(i,k)} = summation of {m_{ij} * n_{jk}}.

Here, We represent matrix M as a relation M(I,J,V), with tuples (i,j,m_{ij}), and matrix N as a relation N(J,K,W), with tuples (j,k,n_{jk}). Most matrices are sparse so large amount of cells have value zero. When we represent matrices in this form, we do not need to keep entries for the cells that have values of zero to save large amount of disk space. As input data files, we store matrix M and N on HDFS in following format:

Input Files:
M
N

### **Procedure:**

MapReduce

* We will write Map and Reduce functions to process input files. 

* Map function will produce key,value pairs from the input data.

* Reduce function uses the output of the Map function and performs the calculations and produces key,value pairs.

* All outputs are written to HDFS.


Output:


# **Limitations:**

Faced errors while running the source code and in pom.xml file, updated the changes in pom.xml file

By removing split method regex (',') ,it displays an error. and writes the input in comma format.

# **References:**

[http://hadoop.apache.org/docs/current/hadoop-project-dist/hadoop-common/CommandsManual.html](http://hadoop.apache.org/docs/current/hadoop-project-dist/hadoop-common/CommandsManual.html)

[https://hadoopi.wordpress.com/2013/05/25/setup-maven-project-for-hadoop-in-5mn/](https://hadoopi.wordpress.com/2013/05/25/setup-maven-project-for-hadoop-in-5mn/)

[http://www.mathcs.emory.edu/~cheung/Courses/554/Syllabus/9-parallel/matrix-mult.html](http://www.mathcs.emory.edu/~cheung/Courses/554/Syllabus/9-parallel/matrix-mult.html)

[https://lendap.wordpress.com/2015/02/16/matrix-multiplication-with-mapreduce/](https://lendap.wordpress.com/2015/02/16/matrix-multiplication-with-mapreduce/)

