# **Module-1: LAB2**

**Team Members**

* Anusha Konakalla - 11

* Anusha Muppala - 19

* Sravanthi Somalaraju - 29

# **Introduction**

This report is about the Apache Spark using Scala as a programming language to perform tasks and queries by parsing data into spark context.

# **Objective:**

The main goal of this lab work is to create exposure on the Spark inbuilt libraries like SparkSession, Dataframe, Sparkstreaming and Graphframe on different data sets using scala and performing queries.

By using the above concepts, below are the tasks performed.

•To perform Implement MapReduce algorithm for finding Facebook common friends problem and run the MapReduce job on Apache Spark.

•To perform the queries on datasets by creating Spark Dataframe.

•To perform Word-Count on Twitter Streaming Data using Spark.

•To perform Page Rank on the given dataset by using Spark Graphx.


# **Problem Statement:**

## **1. Hadoop MapReduce Algorithm**

Implement MapReduce algorithm for finding Facebook common friends problem and run the MapReduce job on Apache Spark. 

b)Use the following dataset to run your program:https://umkc.box.com/s/w3kjvikyxm7nerkp75sdnqfvnj7rhs50

c)Write a report including your algorithm and result screenshots.

**Approach:**

Finding  Facebook  common  friends: Facebook  has  a  list  of  friends  (note  that  friends  are  a  bi-directional thing on Facebook. If I'm your friend, you're mine). They also have lots of disk space and  they  serve  hundreds  of  millions  of  requests every  day.  Theyhavedecided  to  pre-compute calculations  when  they  can  to  reduce  the  processing  time  of  requests.  One  common  processing request  is  the  "You  and  Joe  have  230  friends  in  common"  feature.  When  you  visit  someone's profile, you see a list of friends that you have in common. We're going to use MapReduce so that we can calculate everyone's common friends once a day and store those results. Later on,it's just a quick lookup. We've got lots of disk, it's cheap.Example (What is the Key/Value Pair?)

Assume  the  friends  are  stored  as  Person -> [List of Friends], our friends list is then:A -> B C DB -> A C D EC -> A B D ED -> A B C EE -> B C D

The result after reduction is:(A B) -> (C D)(A C) -> (B D)(A D) -> (B C)(B C) -> (A D E)(B D) -> (A C E)(B E) -> (C D)(C D) -> (A B E)(C E) -> (B D)(D E) -> (B C)

When D visits B's profile, we can quickly look up (B D) and see that they have three friends in common, (A C E).

Ref: https://snap.stanford.edu/data/egonets-Facebook.html

**Input:**

For this task, we have taken the input to find the mutual friends of 5 users (A, B, C, D, E)

![]( https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB2/Documentation/FB_FriendFinder/Input%201.PNG)

**Workflow:**

**Code Snippets and Explaination:**

1.importing modules from spark
                                                     
![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB2/Documentation/FB_FriendFinder/Import%20libraries.PNG)

2.Creating spark context and adding logger to remove error information from console

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB2/Documentation/FB_FriendFinder/spark_conf%20and%20set%20app%20name.PNG)

3.Loading file path into sparkContext

![]( https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB2/Documentation/FB_FriendFinder/Read%20input%20file.PNG)

4.Mapper function in which text is splitter into lines and assigning to key value pairs using map transformation in spark.

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB2/Documentation/FB_FriendFinder/mapperfunction.PNG)

5.Reducer function in which accumulator to hold the common pairs using intersect action in spark.

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB2/Documentation/FB_FriendFinder/reducerfunction.PNG)

6.Using flatmap transformation in which to map 0 or more than one output values to assign for keys ,reducebykey as a spark action and store the textfile using for loop

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB2/Documentation/FB_FriendFinder/flatmap%20and%20save%20data%20to%20file.PNG)

**Output:**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB2/Documentation/FB_FriendFinder/Output%201.PNG)

# **2. Create  a  Spark  DataFrame  using   datasets and perform queries**

**Approach:**

**Workflow:**
**Code and Output snippets:**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB2/Documentation/Task2/q.png)

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB2/Documentation/Task2/q1.png)

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB2/Documentation/Task2/q2.png)

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB2/Documentation/Task2/q3.png)

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB2/Documentation/Task2/Q4.png)

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB2/Documentation/Task2/q5.png)

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB2/Documentation/Task2/Q6.png)

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB2/Documentation/Task2/Q7.png)

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB2/Documentation/Task2/Q8.png)

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB2/Documentation/Task2/Q9.png)

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB2/Documentation/Task2/Q10.png)

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB2/Documentation/Task2/Q11.png)

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB2/Documentation/Task2/Q12.png)

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB2/Documentation/Task2/rdd1%2Cdf1.png)

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB2/Documentation/Task2/rdd2%2Cdf2.png)

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB2/Documentation/Task2/rdd3%2Cdf3.png)

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB2/Documentation/Task2/rdd4%2Cdf4.png)

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB2/Documentation/Task2/rdd5%2Cdf5.png)

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB2/Documentation/Task2/schemas.png)
 
# **3. Twitter Streaming using spark**

**Workflow:**
**Code and Output snippets:**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB2/Documentation/Task%203/task3-streaming%20data.png)
 
![]( https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB2/Documentation/Task%203/task3.png)


# **4. PangRank**
 
**Workflow:**
**Code snippets and explanation:**

_Import Packages and spark libraries_

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB2/Documentation/PageRank/import%20packages.PNG)

_Set spark context_

![]( https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB2/Documentation/PageRank/set%20appname%20and%20spark%20context.PNG)

_Set Logger level_

![]( https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB2/Documentation/PageRank/Loglevel.PNG)

_Import the dataset (Nashville meetup)_

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB2/Documentation/PageRank/ImportDaataset.PNG)

_Print Schema_

![]( https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB2/Documentation/PageRank/Schema_code.PNG)

_Output for schema_

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB2/Documentation/PageRank/Schema_output.PNG)

_Create or Replace temp view _

![](  https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB2/Documentation/PageRank/createorreplacetempview.PNG)

_Output Graph dataframe_

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB2/Documentation/PageRank/outputgraphdataframe.PNG)

_Ouput for Vertices and edges that cached in graph_

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB2/Documentation/PageRank/Vertices%20show_output.PNG)

![]( https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB2/Documentation/PageRank/Edges%20show_output.PNG)

_Distinct count of vertices and edges Output:_

![]( https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB2/Documentation/PageRank/distinct_output.PNG)

_PageRank using tolerance:_

![]( https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB2/Documentation/PageRank/PageRank%20with%20tolerance%20_code.PNG)

_Output for pagerank using tolerance vertices , edges_

![]( https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB2/Documentation/PageRank/Pagerank%20with%20tolerance_vertices.PNG)

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB2/Documentation/PageRank/PageRank%20with%20tolerance_edges_output.PNG)

_PageRank using max iterations_

![]( https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB2/Documentation/PageRank/PageRank%20with%20maxIterations_code.PNG)

_Output:_

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB2/Documentation/PageRank/PageRank%20with%20maxIterations_vertices_output.PNG)

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB2/Documentation/PageRank/PageRank%20with%20maxIterations_edges_output.PNG)

_PageRank on personalized _

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB2/Documentation/PageRank/pagerank%20for%20specific%20groupid.PNG)

_Save data to file_

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB2/Documentation/PageRank/Save%20data%20to%20file-code.PNG)

_Output:_

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB2/Documentation/PageRank/Saved%20Files_output.PNG)

### **2.Advantages of using graphx instead of RddS**
**Speed:**

GraphX competes on performance with the fastest graph systems while retaining Spark's flexibility, fault tolerance, and ease of use.

**Flexibility:**

GraphX unifies ETL, exploratory analysis, and iterative graph computation within a single system. You can use the same data as both graphs and collections,transform and join. graphs with RDDs efficiently, and write custom iterative graph algorithms using the pregel API.


# **Conclusion:**

Spark inbuilt libraries and their functionality helps us to enhance our coding skills mainly in dataframe,graphframe and streaming contexts.

# **Team Contribution:**

**Task 1** done by Sravanthi Somalaraju (29) ( program and implementation)-100%

**Task 2** done by Anusha Konakalla(11) ( Queries and implementation)-100%

**Task 3** done by Anusha Konakalla (11) ( Twitter Streaming using spark)-100%

**Task 4** done by Sravanthi Somalaraju (29) ( program and implementation)-100%

**Github Wiki** done by Anusha mupalla(19)-100%

**Video **is done by Sravanthi Somalaraju (29)-50% and Anusha Konakalla (11) -50%

**Report** done by Anusha mupalla(19)-100% 

**Video Link: **

# **References:**

https://spark.apache.org/graphx/

https://docs.databricks.com/spark/latest/graph-analysis/graphframes/graph-analysis-tutorial.html






