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

**Workflow:**

**Code Snippets and Explaination:**

**Map Function:** Since Map function works (key,values), we are passing user as key and it's friends as values.


**Reduce Function:** In Reduce functions we are passing the Map results, then reducer is displaying the list of friends when a user is visited.


**Main Function**: In main function, we are running the jobs for map and reduce.


**Output:**



2. Counting and Summing of different documents.

**Approach:**

There are a number of documents where each document is a set of terms. It is required to calculate a total number of occurrences of each term in all documents. Alternatively, it can be an arbitrary function of the terms. For instance, there is a log file where each record contains a response time and it is required to calculate an average response time.

For reference, use the image above and show your implementation through map-reduce diagram as shown in Lesson Plan 2: https://umkc.box.com/s/jhpgd8yeerlkurqwjtgp5ej5izpt47lk

**Input:**

Here we are giving two documents as input which has few lines of text in the document. 

**Workflow:**


**Code Snippets and Explaination:**


**Map Function:** Since Map function works (key,values), we are passing user as key and it's friends as values.


**Reduce Function:** In Reduce functions we are passing the Map results, then reducer is displaying the list of friends when a user is visited.


**Main Function:** In main function, we are running the jobs for map and reduce.


**Output:**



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

Here we are taking the data set of superheroes and performing the below queries.

**Workflow:**

**Queries using HIVE:**

1. 

2.

3.

4.

5.

6.

7.

8.

9.

10.

**Queries using Solr:**

1. 

2.

3.

4.

5.

6.

7.

8.

9.

10.


**Conclusion:**


**References:**
