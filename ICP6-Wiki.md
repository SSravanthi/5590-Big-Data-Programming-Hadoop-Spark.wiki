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

Task 1:

For Films dataset, perform the below set of solr commands, and update the schema.xml file. Then perform the below queries on the dataset.


a. Query to fetch the data based on the given datafield " directed_by:Zack Synder"

b. Query to fetch the data based on the given field "name:100 Girls"

c. Query to fetch the data based on the given both fields by operational function (OR) - " directed_by:Bob Kelly OR name:100 Girls"

**Bonus:**

d. Query to fetch the proximity search - displays the word within the given range of search

e. Query to fetch the fuzzy search - displays the results similar to the given word

Task 2:

For books dataset as above perform the below set of solr commands and perform the queries.

a. Query to display all the lists of elements in the dataset 

b. Query to fetch the results for the faceting search - "facet.query:genre_s"

c. Query to fetch the results for the AND operation with price and author -" price:[4.99 TO 7.99] AND author: Llyod Alexander"

d. Query to fetch the results of price sorted with desc order

e. Query to display the range of price - "price:[4.99 TO 7.99]"

f. Query to display the author name

g. Query to display the retrieval of data from the particular row.


**Bonus:**

f. Query to fetch the proximity search - displays the word within the given range of search

g. Query to fetch the fuzzy search - displays the results similar to the given word

h. Query to fetch the partial search.


## **Limitations:**

* Faced problem films dataset schema but resolved after updating the dynamic field. 

* After update the schema rerun the solr commands.

## **References:**

[https://github.com/apache/lucene-solr/tree/master/solr/example](https://github.com/apache/lucene-solr/tree/master/solr/example)

[https://lucene.apache.org/solr/guide/6_6/the-standard-query-parser.html](https://lucene.apache.org/solr/guide/6_6/the-standard-query-parser.html)

[http://www.solrtutorial.com/schema-xml.html](http://www.solrtutorial.com/schema-xml.html)

[https://www.tutorialspoint.com/apache_solr/apache_solr_faceting.htm](https://www.tutorialspoint.com/apache_solr/apache_solr_faceting.htm)

