# **Module-1: ICP6**

## **Objective:**

The main goal is to perform queries on given datasets using apache solr.

## **Problem Statement:**

1. Film Dataset: 

https://github.com/apache/lucene-solr/blob/master/solr/example/films/films.csv

ICP question: Execute any 5 queries on the given dataset 

2.Books Dataset: 

https://github.com/apache/lucene-solr/blob/master/solr/example/exampledocs/books.csv

ICP question: Execute any 5 queries on the given dataset 

Bonus
https://lucene.apache.org/solr/guide/6_6/the-standard-query-parser.html

1.Use a new dataset or existing dataset

2.Perform partial match, fuzzy search and proximity search


## Features:

1. Install virtual box

2. Install cloudera

3. Open terminal and run solr controls.

4. Open solr in browser to perform queries.

## **Procedure to Perform Tasks:**

**Task 1:**

For Films dataset, perform the below set of solr commands, and update the schema.xml file. Then perform the below queries on the dataset.

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP6/Documentation/Films/solr%20commands.PNG)

### a. Query to fetch the data based on the given datafield " directed_by:Zack Synder"

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP6/Documentation/Films/directed_by.PNG)

### b. Query to fetch the data based on the given field "name:100 Girls"

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP6/Documentation/Films/name.PNG)

### c. Query to fetch the data based on the given both fields by operational function (OR) - " directed_by:Bob Kelly OR name:100 Girls"

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP6/Documentation/Films/OR.PNG)

**Bonus:**

### d. Query to fetch the proximity search - displays the word within the given range of search

![]( https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP6/Documentation/Films/proximity%20bonus.PNG)

### e. Query to fetch the fuzzy search - displays the results similar to the given word

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP6/Documentation/Films/fuzzy%20bonus.PNG)

**Task 2:**

For books dataset as above perform the below set of solr commands and perform the queries.

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP6/Documentation/Books/Solr%20commands.PNG)


### a. Query to display all the lists of elements in the dataset 

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP6/Documentation/Books/display.PNG)

### b. Query to fetch the results for the faceting search - "facet.query:genre_s"

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP6/Documentation/Books/facet%20genre.PNG)

### c. Query to fetch the results for the AND operation with price and author -" price:[4.99 TO 7.99] AND author: Llyod Alexander"

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP6/Documentation/Books/Price%20and%20Author.PNG)

### d. Query to fetch the results of price sorted with desc order

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP6/Documentation/Books/price%20desc.PNG)

### e. Query to display the range of price - "price:[4.99 TO 7.99]"

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP6/Documentation/Books/Price%20Range.PNG)

### f. Query to display the author name

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP6/Documentation/Books/Select%20query.PNG)

### g. Query to display the retrieval of data from the particular row.

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP6/Documentation/Books/retrive%20of%20data.PNG)


**Bonus:**

### h. Query to fetch the proximity search - displays the word within the given range of search

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP6/Documentation/Books/proximity.PNG)

### i. Query to fetch the fuzzy search - displays the results similar to the given word

![]( https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP6/Documentation/Books/fuzzy%20_bonus.PNG)

### j. Query to fetch the partial search.

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP6/Documentation/Books/regex.PNG)


## **Limitations:**

* Faced problem films dataset schema but resolved after updating the dynamic field. 

* After update the schema rerun the solr commands.

## **References:**

[https://github.com/apache/lucene-solr/tree/master/solr/example](https://github.com/apache/lucene-solr/tree/master/solr/example)

[https://lucene.apache.org/solr/guide/6_6/the-standard-query-parser.html](https://lucene.apache.org/solr/guide/6_6/the-standard-query-parser.html)

[http://www.solrtutorial.com/schema-xml.html](http://www.solrtutorial.com/schema-xml.html)

[https://www.tutorialspoint.com/apache_solr/apache_solr_faceting.htm](https://www.tutorialspoint.com/apache_solr/apache_solr_faceting.htm)

