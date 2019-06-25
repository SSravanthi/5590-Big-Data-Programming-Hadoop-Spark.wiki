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

## **1. Hadoop Map Reduce Algorithm - Finding Mutual friends of an user.**

**Approach:**

Implement MapReduce algorithmforfindingFacebook common friendsproblem and run the MapReduce job on Apache Hadoop. Show your implementation through map-reduce diagram as shown in Lesson Plan 2: https://umkc.box.com/s/jhpgd8yeerlkurqwjtgp5ej5izpt47lk
Write a report including your algorithm and result screenshots.

Finding  Facebook  common  friends: Facebook  has  a  list  of  friends  (note  that  friends  are  a  bi-directional thing on Facebook. If I'm your friend, you're mine). They also have lots of disk space and  they  serve  hundreds  of  millions  of  requests every  day.  They've  decided  to  pre-compute calculations  when  they  can  to  reduce  the  processing  time  of  requests.  One  common  processing request  is  the  "You  and  Joe  have  230  friends  in  common"  feature.  When  you  visit  someone's profile, you see a list of friends that you have in common. We're going to use MapReduce so that we can calculate everyone's common friends once a day and store those results. Later on it's just a quick lookup. We've got lots of disk, it's cheap.Example (What is the Key/Value Pair?)
 
Assume the friends are stored as Person -> [List of Friends], our friends list is then: A -> B C D B -> A C D E C -> A B D E D -> A B C E E -> B C D

The result after reduction is: (A B) -> (C D) (A C) -> (B D) (A D) -> (B C) (B C) -> (A D E) (B D) -> (A C E) (B E) -> (C D) (C D) -> (A B E) (C E) -> (B D) (D E) -> (B C)

When D visits B's profile, we can quickly look up (B D) and see that they have three friends in common, (A C E).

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

2. Counting and Summing of different documents.

**Approach:**

There are a number of documents where each document is a set of terms. It is required to calculate a total number of occurrences of each term in all documents. Alternatively, it can be an arbitrary function of the terms. For instance, there is a log file where each record contains a response time and it is required to calculate an average response time.

For reference, use the image above and show your implementation through map-reduce diagram as shown in Lesson Plan 2: https://umkc.box.com/s/jhpgd8yeerlkurqwjtgp5ej5izpt47lk

**Input:**

Here we are giving two documents as input which has few lines of text in the document. 
input file -> doc1 & doc2

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB1/Documentation/CountSumming/input-doc1.PNG)

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB1/Documentation/CountSumming/input-doc2.PNG)

**Workflow:**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB1/Documentation/CountSumming/Logic.PNG)

**Code Snippets and Explaination:**

**Map Function:** Since Map function works (key,values), we are passing user as key and it's friends as values.

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB1/Documentation/CountSumming/Count%20Sum%20-%20Map%20class.PNG)

**Reduce Function:** In Reduce functions we are passing the Map results, then reducer is displaying the list of friends when a user is visited.

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB1/Documentation/CountSumming/Count%20Sum%20Reducer%20class.PNG)

**Main Function:** In main function, we are running the jobs for map and reduce.

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB1/Documentation/CountSumming/Count%20Sum%20Main%20class.PNG)

**Output:**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB1/Documentation/CountSumming/Counting%20and%20Summing.PNG)


3. Consider one of the following use cases.
* A.Zomato Restaurants Dataset - [https://www.kaggle.com/shrutimehta/zomato-restaurants-data](https://www.kaggle.com/shrutimehta/zomato-restaurants-data)

* B.Super Heros Dataset - [https://www.kaggle.com/claudiodavi/superhero-set/data](https://www.kaggle.com/claudiodavi/superhero-set/data)

* C.Google Job Skills Dataset - [https://www.kaggle.com/niyamatalmass/google-job-skills/data](https://www.kaggle.com/niyamatalmass/google-job-skills/data)

* D.Seinfeld Chronicles Dataset - [https://www.kaggle.com/thec03u5/seinfeld-chronicles/data](https://www.kaggle.com/thec03u5/seinfeld-chronicles/data)

**HIVE USECASE**

* a.Create a Hive Table including Complex Data Types

* b.Use built-in functions in your queries

* c.Perform   10   intuitive   questions   in   Dataset   (e.g.:   pattern   recognition,   topic discussion, most important terms, etc.).

**SOLR USECASE**

* a.Create a Solr Collection including our own Field Types

* b.Perform   10   intuitive   questions   in   Dataset   (e.g.:   pattern   recognition,   topic discussion, most important terms, etc.). Implement atleast 5 nested queries among the 10. 

* c.Record the time execution for the queries.Write a report including your algorithm and result screenshots.

**Input:**

Here we are taking the data set of superheroes and superpowers for performing the below queries.

**Workflow:**

**Queries using HIVE:**

Loading of the datasets of superpowers.csv & superheroes.csv:

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB1/Documentation/Hive/loadibg%20into%20s-powers.png)

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB1/Documentation/Hive/loading%20into%20s-heros.png)

Hive Table creation for the above datasets.

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB1/Documentation/Hive/s-power%20table%20creation.png)

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB1/Documentation/Hive/sheros%20table%20creation.png)

Set of 10 queries performed:

1. Query1: Displays the name and eye color of the supplerheroes whose weight is greater than 50 and female.

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB1/Documentation/Hive/T1-Q1.png)

2. Query2: Displays the Race and average height of superheroes whose skin color is green and grouped on the bases of race and name.

 ![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB1/Documentation/Hive/T1-Q2.png)

3. Query3: Displays the name, height and weight of superheroes, sorted by height and limited to 10

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB1/Documentation/Hive/T1-Q3.png)

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB1/Documentation/Hive/T1-Q3-OP.png)

4. Query4: Displays the name, hair color of superheroes who are bad and female and grouped on the bases of name and hair 
   color.

 ![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB1/Documentation/Hive/T1_Q4.png)

5. Query5: Displays hero names from superpowers and gender, race from superheroes table by joining them on names column who has agility superpower who belongs to human race and female

 ![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB1/Documentation/Hive/T1-Q5.png)

 ![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB1/Documentation/Hive/T1-Q5-OP.png)

6. Query6: Displays hero names from superpowers and gender, height and hair color from superheroes table by joining them 
   on names column who are omniscient and sorted on bases of height and limited 10

 ![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB1/Documentation/Hive/T1-Q6.png)

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB1/Documentation/Hive/T1-Q6-OP.png)

7. Query7: Displays everything belongs to superhero named Amazo from two tables 


 ![]( https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB1/Documentation/Hive/T1-Q7.png)

8. Query8: Displays distinct eye color from superheroes

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB1/Documentation/Hive/T1-Q8.png)

9. Query9: Displays the name of superheroes which has duplicate values

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB1/Documentation/Hive/T1-Q9.png)

10. Query10:Displays the name, gender, publisher, alignment of superheroes who are bad and male and published by either Marvel Comics or DC Comics.

 ![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB1/Documentation/Hive/T1-Q10.png)

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB1/Documentation/Hive/T1-Q10-OP.png)

**Queries using Solr:**

For the superheroes dataset solr queries are performed. Schema is updated.

**INPUT:** Below are commands used for solr

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB1/Documentation/Solr/terminal%20commands.png)

**Load of data:**

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB1/Documentation/Solr/loaded%20data.png)

set of 10 queries performed:

1. Female, bad superheroes

 ![]( https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB1/Documentation/Solr/Q1.png)

2. Display the fields name, alignment, height, weight whose name matches with man using a regular expression

 ![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB1/Documentation/Solr/Q2.png)

3. Range query on height 

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB1/Documentation/Solr/Q3.png)

4. Query 

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB1/Documentation/Solr/Q4.png)

5 Query

 ![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB1/Documentation/Solr/Q5.png)

6 Query

 ![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB1/Documentation/Solr/Q6.png)

7 Query

 ![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB1/Documentation/Solr/Q7.png)

8 Query

 ![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB1/Documentation/Solr/Q8.png)

9 Query

 ![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB1/Documentation/Solr/Q9.png)

10 Query

 ![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/LAB1/Documentation/Solr/Q10.png)


**Conclusion:**

MapReduce Algorithms are used to perform the counting and summing, finding common friends. Using Hive and solr we performed queries on datasets.

**Team Contribution:**

* Task 1 done by Sravanthi Somalaraju (29) ( program and implementation)-100%

* Task 2 done by Anusha Mupalla (19) ( program and implementation)-100%

* Task 3 done by Anusha Konakalla (11) ( Queries for hive, solr and implementation)-100%

* Github Wiki done by Anusha mupalla(19)-100%

* Video is done by Sravanthi Somalaraju (29)-100%

* Diagram done by Anusha Konakalla (11)-100%

* Report done by Anusha konakalla(11)-50% and Sravanthi somalaraju(29)-50%


**References:**

[https://highlyscalable.wordpress.com/2012/02/01/mapreduce-patterns/](https://highlyscalable.wordpress.com/2012/02/01/mapreduce-patterns/)

[http://www.slideshare.net/zshao/hive-data-warehousing-analytics-on-hadoop-presentation](http://www.slideshare.net/zshao/hive-data-warehousing-analytics-on-hadoop-presentation)

Visit the video :  [https://youtu.be/IxcgdgMW3-8](https://youtu.be/IxcgdgMW3-8)

Visit the [Source code](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/tree/master/LAB1)