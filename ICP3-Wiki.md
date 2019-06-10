 # **Module-1 : ICP3**

# **Problem Statement:**

Create a Map-Reduce algorithm that performs a Matrix Multiplication.

# **Features:**

# **Configurations:**

* Install Virtual Box

* Install Cloudera and open in vm

* Install Intelij in cloudera and run by the command.

# **Programming elements:**

* Hadoop MapReduce

* HDFS

* Maven project - Intelij IDE

# **Problem Explaination and Solution:**

A matrix multiply is performing the multiplication of elements by rows and columns, then summation of whole element of array. Suppose we have a pxq matrix M, whose element in row i and column j will be denoted m_{ij} and a qxr matrix N whose element in row j and column k is donated by n_{jk} then the product P = MN will be pxr matrix P whose element in row i and column k will be donated by p_{ik}, where P(i,k) = m_{ij} * n_{jk}.

Matrix Data Model for MapReduce

Here, We represent matrix M as a relation M(I,J,V), with tuples (i,j,m_{ij}), and matrix N as a relation N(J,K,W), with tuples (j,k,n_{jk}). Most matrices are sparse so large amount of cells have value zero. When we represent matrices in this form, we do not need to keep entries for the cells that have values of zero to save large amount of disk space. As input data files, we store matrix M and N on HDFS in following format:

Input Files:


The value in row i and column k of product matrix P will be:

P_{(i,k)} = \sum\limits_{j=1} {m_{ij} * n_{jk}}.



Output:


# **Limitations:**

Faced errors while running the source code and in pom.xml file, updated the changes in pom.xml file

# **References:**

[http://hadoop.apache.org/docs/current/hadoop-project-dist/hadoop-common/CommandsManual.html](http://hadoop.apache.org/docs/current/hadoop-project-dist/hadoop-common/CommandsManual.html)

[https://hadoopi.wordpress.com/2013/05/25/setup-maven-project-for-hadoop-in-5mn/](https://hadoopi.wordpress.com/2013/05/25/setup-maven-project-for-hadoop-in-5mn/)

[http://www.mathcs.emory.edu/~cheung/Courses/554/Syllabus/9-parallel/matrix-mult.html](http://www.mathcs.emory.edu/~cheung/Courses/554/Syllabus/9-parallel/matrix-mult.html)

[https://lendap.wordpress.com/2015/02/16/matrix-multiplication-with-mapreduce/](https://lendap.wordpress.com/2015/02/16/matrix-multiplication-with-mapreduce/)

