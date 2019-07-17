## Module 2: ICP5

**Overview:**
GraphX and Graph Frames for distribution of data

**Approach:**

By using graphframes we are performing queries  to find motifs(inner pattern of graph), indegree, outdegree, vertice degree etc.,

**Given Problem Statement:**

**Part –1:**

1.Import the dataset as a csv file and create data framesdirectly on importthan create graph out of the data frame created.

2.Concatenate chunks into list & convert to DataFrame

3.Remove duplicates

4.Name Columns

5.Output DataFrame

6.Create vertices

7.Show some vertices

8.Show some edges

9.Vertex in-Degree

10.Vertex out-Degree

11.Apply the motif findings.

**Bonus**

1.Vertex degree

2. what are the most common destinations in the dataset from location to location.

3. what is the station with the highest ratio of in degrees but fewest out degrees. As in, what station acts as almost a pure trip sink. A station where trips end at but rarely start from.

4.Save graphs generated to a file.

**Dataset:**

https://umkc.box.com/s/1drojp9ndqhlpee0gdvuvwuygk8phdyb

**Features:**

* Install Intellij

* Install Spark

* Install GraphFrames jar packages

**Code and Output Snippets:**

**Task 1:**

**Query and Output:**

**1.Import the dataset as a csv file and create data framesdirectly on importthan create graph out of the data frame created.**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP5/Documentation/Import%20Dataset_code.PNG)

Schema:

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP5/Documentation/Schema_code.PNG)

**Output:**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP5/Documentation/Schema%20Output.PNG)

**2.Concatenate chunks into list & convert to DataFrame**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP5/Documentation/concat_code.PNG)

**3.Remove duplicates**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP5/Documentation/Remove%20duplicates_code.PNG)

**Output:**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP5/Documentation/Distinct%20Output.PNG)

**4.Name Columns**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP5/Documentation/Name%20columns%20_code.PNG)

**5.Output DataFrame**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP5/Documentation/Output%20Dataframes_code.PNG)


**6.Create vertices**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP5/Documentation/TempDF_code.PNG)

**7.Show some vertices**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP5/Documentation/Vertces%20show_code.PNG)

**Output:**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP5/Documentation/Station%20Vertices%20Output.PNG)

**8.Show some edges**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP5/Documentation/edges%20show_code.PNG)

**Output:**

![]( https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP5/Documentation/Edges%20Trip%20Output.PNG)

**9.Vertex in-Degree**

![]( https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP5/Documentation/InDegree_code.PNG)

**output:**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP5/Documentation/Indegree%20Output.PNG)

**10.Vertex out-Degree**

![]( https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP5/Documentation/OutDegree_code.PNG)

**Output:**

![]( https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP5/Documentation/OutDegree%20Output.PNG)

**11.Apply the motif findings.**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP5/Documentation/Motifs_code.PNG)

**Output:**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP5/Documentation/Motifs%20Output.PNG)

**Bonus:**

**1.Vertex degree**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP5/Documentation/Bonus%201-Vertex%20degree_code.PNG)

**Output:**

![]( https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP5/Documentation/Bonus%201%20Output.PNG)

**2. what are the most common destinations in the dataset from location to location.**

![]( https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP5/Documentation/Bonus%202-Most%20visited_code.PNG)

**Output:**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP5/Documentation/Bonus%202%20Output.PNG)

**3. what is the station with the highest ratio of in degrees but fewest out degrees. As in, what station acts as almost a pure trip sink. A station where trips end at but rarely start from.**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP5/Documentation/Bonus%203-DegreeRatio_code.PNG)

**Output:**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP5/Documentation/Bonus%203%20Output.PNG)

**4.Save graphs generated to a file.**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP5/Documentation/Bonus%204%20Save%20data%20to%20file_code.PNG)

**Output:**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP5/Documentation/Vertices%20Output.PNG)

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP5/Documentation/Edges%20Output.PNG)



**Limitations:**

graphframe jars version updated in build sbt

**References:**

https://docs.azuredatabricks.net/spark/latest/graph-analysis/graphframes/graph-analysis-tutorial.html

https://docs.databricks.com/spark/latest/graph-analysis/graph-analysis-graphx-tutorial.html

https://spark.apache.org/docs/latest/graphx-programming-guide.html

http://www.sparktutorials.net/Analyzing+Flight+Data%3A+A+Gentle+Introduction+to+GraphX+in+Spark

http://www.sparktutorials.net/Analyzing+Flight+Data%3A+A+Gentle+Introduction+to+GraphX+in+Spark

https://mapr.com/blog/how-get-started-using-apache-spark-graphx-scala/

https://www.edureka.co/blog/spark-graphx/

https://graphframes.github.io/user-guide.html

https://databricks.com/blog/2016/03/03/introducing-graphframes.html
