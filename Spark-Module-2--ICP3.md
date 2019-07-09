**Module 2 : ICP 3**

Dataset: https://umkc.box.com/s/xaaz45tnk2k1j51gnm2f7zt9vin9v12b

DataFrames & SQL in Scala/Pyspark : Consider the dataset attached above

**Problem Statement:**

Part –1:

1.Import the dataset and create data framesdirectly on import.

2.Save data to file.

3.Check for Duplicate records in the dataset.

4.Apply Union operation on the dataset and order the output by CountryName alphabetically. 

5.Use Groupby Query based ontreatment.

Part –2:

1.Apply the basic queries related to Joins and aggregate functions (at least 2)

2.Write a query to fetch 13th Row in the dataset. 

Part –3: (bonus)

1.Write aparseLinemethod to split the comma-delimited row and create a Data frame

2.Show difference between SQLcontext and HiveContext using data frames.Create hive table import the dataset to hive table and import the data as data frames

**Features:**

Install Intellij with scala, spark plugins

Code and Output:

## Task 1:

**1.Import the dataset and create data frames directly on import.**

**Code:**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M3-ICP3/Documentation/Import%20dataset.PNG)

**2.Query for "Save data to file."**

**Code: **saved the Union dataframes to a temp.paraquet

 ![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M3-ICP3/Documentation/Save%20data%20to%20file.PNG)

**Output:**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M3-ICP3/Documentation/saved%20uniondf%20to%20temp%20file.PNG)

3.Check for Duplicate records in the dataset.




**4.Apply Union operation on the dataset and order the output by CountryName alphabetically. **

**Union Operation: **Created two dataframes and performed union operation using those both dataframes.

**a. Creating Dataframes**

**Code:**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M3-ICP3/Documentation/Create%20Dataframes.PNG)

**Output of df1 and df2:**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M3-ICP3/Documentation/df1.PNG)

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M3-ICP3/Documentation/df2.PNG)

**b. Union Operation:**

**Code:**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M3-ICP3/Documentation/Perform%20Union%20on%20two%20dataframes.PNG)

**Output:**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M3-ICP3/Documentation/Unionof%20df1%20and%20df2.PNG)

**c. Query for "OrderBy" Country Name**

**Code:**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M3-ICP3/Documentation/Order%20By%20country%20for%20union.PNG)

**Output:**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M3-ICP3/Documentation/OrderBy%20Country%20on%20Uniondf.PNG)


**5.Use Groupby Query based ontreatment.**

**Code:**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M3-ICP3/Documentation/GroupBy%20query%20for%20treatment%20column.PNG)


**Output:**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M3-ICP3/Documentation/GroupByTreatment.PNG)

## Task 2:

1.Apply the basic queries related to Joins and aggregate functions (at least 2)

Code : Join Query

For two dataframes , join query is peformed.

Here survey1 is a dataframe which has "timestamp,age,gender...etc", and survey2 is another dataframe which has "timestamp,leave,coworkers etc...". 

Create or replace the dataframe

perform join operation on both replaced dataframes : data and info

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M3-ICP3/Documentation/Join%20query.PNG)

**Output:**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M3-ICP3/Documentation/Join.PNG)

**Query for INNER JOIN:**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M3-ICP3/Documentation/InnerJoin%20Query.PNG)

**Output:**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M3-ICP3/Documentation/InnerJoin.PNG)

**Aggregate functions: Max and Avg of age column**

**Code:**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M3-ICP3/Documentation/Aggregate%20functions%20MAX%20AVG.PNG)

**Output : Max of age**

![]( https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M3-ICP3/Documentation/Max%20age.PNG)

**Output : Avg of age**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M3-ICP3/Documentation/Average.PNG)


## 2.Query to fetch 13th Row in the dataset. 

**Code:**

I have used take(13).last to display the row from my dataset.

".last" will consider to display the last row of the first 13 records in the dataset.

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M3-ICP3/Documentation/display%2013th%20row%20in%20dataset.PNG)

**Output:**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M3-ICP3/Documentation/13throw.PNG)


## Task –3: (bonus)

A parseLine method is used to split the comma-delimited row and create a Data frame

**Code:**

In parseLine method i have taken three columns of my dataset and passing them as comma-delimited.

Then by using map transformation and parsing to "toDF" to display as dataframe

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M3-ICP3/Documentation/Bonus-Parseline.PNG)

**Output:**

Displaying the columns " AGE, GENDER, COUNTRY "

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M3-ICP3/Documentation/Bonus.PNG)


**Query to Print Schema:**

**Code:**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M3-ICP3/Documentation/print%20schema.PNG)

**Output:**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/M3-ICP3/Documentation/Schema.PNG)


**References:**

https://spark.apache.org/docs/latest/sql-programming-guide.html

•https://spark.apache.org/docs/2.2.0/sql-programming-guide.html

•https://www.tutorialspoint.com/spark_sql/spark_sql_dataframes.htm

•https://spark.apache.org/docs/1.6.3/api/java/org/apache/spark/sql/DataFrame.html