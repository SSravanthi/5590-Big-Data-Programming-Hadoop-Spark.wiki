**Module 2: Spark ICP6**

**Overview:**

•Graphframes
•Algorithms
•Implementations
•References

**Dataset:**

https://umkc.box.com/s/vaji06fsdw8bmajg3ndh62v2o1hqpqvvGraph Frames in Pyspark/ Scala

**Approach:**

**Problem Statement:**

Part –1:

1.Import the dataset as a csv file and create data frames directly on import than create graph out of the data frame created.

2.Triangle Count

3.Find Shortest Paths w.r.t. Landmarks

4.Apply Page Rank algorithm on the dataset.

5.Save graphs generated to a file.

Bonus:

1.Apply Label Propagation Algorithm

2.Apply BFS algorithm

**Features:**

* Install Intellij

* Install Spark

* Install GraphFrames packages

**Code and Snippets:**

_1.Import the dataset as a csv file and create data frames directly on import than create graph out of the data frame created._

_CODE:_

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP6/Documentation/Import%20CSV%20files_code.PNG)

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP6/Documentation/Distinct%20%26%20GraphFrames_Code.PNG)

_OUTPUT:_

Station Data and Trip data

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP6/Documentation/StationVertices_Output.PNG)

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP6/Documentation/TripEdges_Output.PNG)

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP6/Documentation/Distinct_Output.PNG)

_2.Triangle Count_

_CODE:_

This query displays the nodes included for a each vertex in a triangular node.

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP6/Documentation/Trainagle%20Count_Code.PNG)

_OUTPUT:_

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP6/Documentation/Traingle%20Count.PNG)

_3.Find Shortest Paths w.r.t. Landmarks_

_CODE:_

This query displays the shortest distance for the given vertices.

![]( https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP6/Documentation/ShortestPath_Code.PNG)

_OUTPUT:_

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP6/Documentation/ShortestPath_Output.PNG)

_4.Apply Page Rank algorithm on the dataset._

_CODE:_

Page Rank query displays the quality of the page/line/vertex among the network.

PageRank until convergence to tolerance "tol":

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP6/Documentation/PageRank%20Tolerance_code.PNG)


Run PageRank for a fixed number of iterations:

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP6/Documentation/PageRank%20for%20maxItr_code.PNG)


Run PageRank personalized for vertex "Davis at Jackson"

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP6/Documentation/PageRank%20on%20vertex_code.PNG)

_OUTPUT:_

PageRank until convergence to tolerance "tol":

Display for Vertices

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP6/Documentation/PageRank%20tolerance_Output.PNG)

Display for edges

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP6/Documentation/PageRank%20Tolerance_trip_Output.PNG)

Run PageRank for a fixed number of iterations:

Display for Vertices

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP6/Documentation/PageRank%20on%20maxItr_Vertices_Output.PNG)


Display for edges

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP6/Documentation/PageRank%20on%20maxItr_Edges_Output.PNG)

Run PageRank personalized for vertex "Davis at Jackson"

Display for Vertices


![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP6/Documentation/PageRank%20on%20Vertex_Vertices_Output.PNG)


Display for edges

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP6/Documentation/PageRank%20on%20Vertex_edges_Output.PNG)

_5.Save graphs generated to a file._

_CODE:_

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP6/Documentation/Save%20Data%20to%20file_Code.PNG)

_OUTPUT:_

![](  https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP6/Documentation/Save%20Data%20to%20file_Output.PNG)

![]( https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP6/Documentation/Save%20Data%20to%20file%20Vertices_Output.PNG)


**Bonus:**

_1.Apply Label Propagation Algorithm_

_CODE:_

This query displays the label for community/cluster of nodes in a network.

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP6/Documentation/Bonus_LPA_Code.PNG)


_OUTPUT:_

![]( https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP6/Documentation/Bonus%202%20LPA_Output.PNG)

_2.Apply BFS algorithm_

_CODE:_

This query displays the breadth first search from the source to destination

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP6/Documentation/Bonus_BFS_Code.PNG)

_OUTPUT:_

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP6/Documentation/Bonus%201%20BFS_Output.PNG)

_Schema:_

![](   https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP6/Documentation/Schema_Code.PNG)

_Output:_

![]( https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M2-ICP6/Documentation/Schema_Output.PNG)

**Limitations:**

Faced Errors while trying filters on triangle count

**References:**

•https://docs.databricks.com/spark/latest/graph-analysis/graphframes/user-guide-scala.html#label-propagation

•https://spark.apache.org/docs/latest/graphx-programming-guide.html

•http://www.sparktutorials.net/Analyzing+Flight+Data%3A+A+Gentle+Introduction+to+GraphX+in+Spark

http://www.sparktutorials.net/Analyzing+Flight+Data%3A+A+Gentle+Introduction+to+GraphX+in+Spark

•https://mapr.com/blog/how-get-started-using-apache-spark-graphx-scala/

•https://www.edureka.co/blog/spark-graphx/

•https://graphframes.github.io/user-guide.html

•https://databricks.com/blog/2016/03/03/introducing-graphframes.html