# **Module-1: LAB1**

**Team Members**

* Anusha Konakalla - 11

* Anusha Muppala - 19

* Sravanthi Somalaraju - 29

# **Introduction**

This report is about the Aapche Hadoop MapReduce functionalties on different applications and performing queries on a dataset using hive & solr.

# **Objective:**

The main goal of this lab work is to create exposure on the hadoop concepts like mapreduce,word count, different queries execution on different data sets using hive and solr. 

By using the above concepts, below are the tasks performed.

* To perform MapReduce Algorithm on Facebook and find the mutual friends of friends to an user

* To perform the word counting from multiple documents and do summing of the words of different documents.

* To perform 10 queries on the given datasets by using hive and Solr.

Problem Statement:

## **1. Hadoop MapReduce Algorithm**

Implement MapReduce algorithm for finding Facebook common friends problem and run the MapReduce job on Apache Spark. 

b)Use the following dataset to run your program:https://umkc.box.com/s/w3kjvikyxm7nerkp75sdnqfvnj7rhs50

c)Write a report including your algorithm and result screenshots.

Finding  Facebook  common  friends: Facebook  has  a  list  of  friends  (note  that  friends  are  a  bi-directional thing on Facebook. If I'm your friend, you're mine). They also have lots of disk space and  they  serve  hundreds  of  millions  of  requests every  day.  Theyhavedecided  to  pre-compute calculations  when  they  can  to  reduce  the  processing  time  of  requests.  One  common  processing request  is  the  "You  and  Joe  have  230  friends  in  common"  feature.  When  you  visit  someone's profile, you see a list of friends that you have in common. We're going to use MapReduce so that we can calculate everyone's common friends once a day and store those results. Later on,it's just a quick lookup. We've got lots of disk, it's cheap.Example (What is the Key/Value Pair?)

Assume  the  friends  are  stored  as  Person -> [List of Friends], our friends list is then:A -> B C DB -> A C D EC -> A B D ED -> A B C EE -> B C D

The result after reduction is:(A B) -> (C D)(A C) -> (B D)(A D) -> (B C)(B C) -> (A D E)(B D) -> (A C E)(B E) -> (C D)(C D) -> (A B E)(C E) -> (B D)(D E) -> (B C)

When D visits B's profile, we can quickly look up (B D) and see that they have three friends in common, (A C E).

Ref: https://snap.stanford.edu/data/egonets-Facebook.html

**Input:**

For this task, we have taken the input to find the mutual friends of 5 users (A, B, C, D, E)

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB1/Documentation/Facebook/FBInput.PNG)

**Workflow:**

**Code Snippets and Explaination:**

**Map Function:** Since Map function works (key,values), we are passing user as key and it's friends as values.

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB1/Documentation/Facebook/FBFriendMapperclass.PNG)

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB1/Documentation/Facebook/FBFriendMapperclass1.PNG)

**Reduce Function:** In Reduce functions we are passing the Map results, then reducer is displaying the list of friends when a user is visited.

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB1/Documentation/Facebook/FBFriendReducerclass.PNG)

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB1/Documentation/Facebook/FBFriendReducerclass1.PNG)

**Main Function**: In main function, we are running the jobs for map and reduce.

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB1/Documentation/Facebook/FBMainfunction.PNG)


**Output:**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB1/Documentation/Facebook/FBoutput.PNG)
