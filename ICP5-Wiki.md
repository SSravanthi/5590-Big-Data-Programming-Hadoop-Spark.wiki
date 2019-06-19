# **Module-1: ICP5**

## **Objective:**

Sqoop is a transfer tool between Hadoop and SQL or Relational Databases. Using Sqoop we perform below tasks.

## **Problem Statement:**

1. Use Sqoop to import and export mySQL Tables to HDFS.

2. Create Hive Tables through HQL Script , Use Sqoop to import and export tables to Relational Databases

3. Perform three queries from databases.

## Features:

1. Install virtual box

2. Install cloudera

3. Install Java

4. Install Sqoop

5. Install Mysql

6. Open the terminal and run the queries in terminal to import/export from sqoop to hadoop or viceversa

## **Procedure to Perform Tasks:**


**Queries for each part**

**Task 1: **

_part 1_

### **a. sqoop import from mysql to hadoop**

`sudo service mysqld start`

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/Documentation/Task1/1.%20start%20mysql.PNG)

`mysql -u root -pcloudera`

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/Documentation/Task1/2.PNG)

`show databases;`

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/Documentation/Task1/3.%20see%20databases%20in%20mysql.PNG)

`create database db1;`

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/Documentation/Task1/4.%20creating%20a%20db%20in%20mysql.PNG)

`use db1;`

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/Documentation/Task1/5.%20use%20the%20db%20in%20sql.PNG)

`create table employee(emp_id INT NOT NULL AUTO_INCREMENT, emp_name VARCHAR(100), emp_salary INT, PRIMARY KEY(emp_id));`

![](  https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/Documentation/Task1/6.%20create%20table%20in%20mysql.PNG)

`insert into employee values(1,"Sravanthi",500000),('2,"Sudha",7000000),(3,"Sharath",9000000);`

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/Documentation/Task1/7.%20insert%20values%20to%20table%20in%20mysql.PNG)

`select * from employee;`

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/Documentation/Task1/8.%20display%20all%20values%20in%20table.PNG)

`sqoop import --connect jdbc:mysql://localhost/db1 --username root --password cloudera --table employee --m 1`

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/Documentation/Task1/9.%20sqoop%20import%20from%20mysql%20to%20hadoop.PNG)

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/Documentation/Task1/10.%20success%20import.PNG)


### **b. sqoop export from hadoop to mysql**

`hadoop fs -ls`

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/Documentation/Task1/11.%20display%20list%20of%20files%20to%20check%20the%20new%20imported%20file%20in%20hadoop.PNG)

`hadoop fs -ls employee/`

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/Documentation/Task1/12.%20display%20of%20particular%20moved%20file.PNG)

`hadoop fs -cat employee/*`

![]( https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/Documentation/Task1/13.%20display%20the%20values%20of%20file%20in%20hadoop.PNG)

`mysql> create table student(emp_id INT NOT NULL AUTO_INCREMENT, emp_name VARCHAR(100), emp_salary INT, PRIMARY KEY(emp_id));`

`sqoop export --connect jdbc:mysql://localhost/db1 --username root --password cloudera --table student --export-dir employee/part-m 0000;`

![]( https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/Documentation/Task1/14.%20sqoop%20export%20from%20hadoop%20to%20mysql.PNG)

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/Documentation/Task1/15.%20success%20export.PNG)

`mysql>select * from student`

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/Documentation/Task1/16.%20display%20of%20exported%20table%20from%20hadoop%20to%20mysql.PNG)


**Task 2: **

* Perform sqoop export of a table from hive to mysql.

* perform sqoop import from mysql to hive.


### a. sqoop export from hive to sql

`hive>show tables;`

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/Documentation/Task%202/1.%20hive%20tables.PNG)

`hive>describe petrol,`

`mysql>create petrolNew(distributer_id VARCHAR(100), distributer_name VARCHAR(100), amt_in VARCHAR(100), amt_out VARCHAR(100), vol_in INT, vol_out INT, year INT);`

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/Documentation/Task%202/3.%20create%20new%20table%20in%20mysql%20to%20get%20file%20from%20hive.PNG)

`sqoop export --connect jdbc:mysql://localhost/db1 --username root --password cloudera --table petrolNew --export-dir /user/hive/warehouse/petrol -m 1`

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/Documentation/Task%202/2.%20export%20hive%20to%20sql.PNG)

`mysql>select * from petrolnew`

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/Documentation/Task%202/4.%20output%20for%20export%20hive%20to%20sql.PNG)

### b. sqoop import from sql to hive

`mysql> create table emp_New(id INT NOT NULL AUTO_INCREMENT, name VARCHAR(100), fees INT, PRIMARY KEY(id));`

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/Documentation/Task%202/5.%20cretae%20a%20new%20table%20in%20mysql.PNG)

`mysql> insert into emp_New values(1, "vidhya", 50000),(2,"priya",600000);`

![](   https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/Documentation/Task%202/6.%20load%20data%20to%20new%20table%20in%20msql.PNG)

`mysql> select * from emp_New;`

`sqoop import --connect jdbc:mysql://localhost/db1 --username root --password cloudera --table emp_New --m 1 --hive-import --create-hive-table --hive-table student_new`

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/Documentation/Task%202/7.%20sql%20import%20to%20hive.PNG)

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/Documentation/Task%202/8.%20success%20output%20for%20import%20from%20sql%20to%20hive.PNG)

`hive> show tables;`

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/Documentation/Task%202/9.%20display%20of%20imported%20table%20in%20hive.PNG)

`hive> describe student_new;`

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/Documentation/Task%202/10.%20displaying%20attributes%20of%20imported%20table.PNG)

`hive> select * from student_new;`

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/Documentation/Task%202/11.%20values%20in%20imported%20table%20from%20sql%20to%20hive.PNG)

**Task 3: **

* Create a table in mysql and load the data by using queries as shown below.

* perform sqoop  import query from sql to hive.

* Perform 3 queries for wordcount, statistics and identifying pattern. 


### **sqoop import from sql to hive - shakespear dataset**

`mysql> create table new_txt1(text VARCHAR(1000000));`

`mysql> load data local infile '/home/cloudera/Downloads/shakespeare.txt' into table new_txt1;`

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/Documentation/Task3/1.%20mysql%20create%20table%20and%20load%20dataset.PNG)


`mysql> select * from new_txt1;`

![]( https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/Documentation/Task3/2.%20loaded%20txt%20in%20sqltable.PNG)

`sqoop import --connect jdbc:mysql://localhost/db1 --username root --password cloudera --table New_txt1 --m 1 --hive-import --create-hive-table --hive-table NEW_1`

![]( https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/Documentation/Task3/3.%20sql%20import%20to%20hive.PNG)

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/Documentation/Task3/4.%20success%20import.PNG)

`hive> show tables;`

`hive> describe new_1;`

`hive> select * from new_1`

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/Documentation/Task3/5.%20imported%20hive%20file.PNG)

**queries for wordcount **
`hive>SELECT word, count(1) AS count FROM (SELECT explode(split(text, '\\s')) AS word FROM NEW_1) w GROUP BY word ORDER BY word;`

![]( https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/Documentation/Task3/Query%20for%20word%20count%20in%20hive.PNG)

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/Documentation/Task3/wordcount%20output.PNG)

**query for statistics**
`hive> analyze table New_1 compute statistics;`

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/Documentation/Task3/Query%20for%20statistics%20using%20hive.PNG)

**query for pattern**
`hive> select regexp_replace('KING', '1.*\\.(Farewell)$', '');`

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP5/Documentation/Task3/query%20for%20pattern.PNG)


**Bonus Question:**




## **References:**

[http://sqoop.apache.org/](http://sqoop.apache.org/)

[https://www.tutorialspoint.com/sqoop/sqoop_installation.htm](https://www.tutorialspoint.com/sqoop/sqoop_installation.htm)

[https://www.tutorialspoint.com/sqoop/index.htm](https://www.tutorialspoint.com/sqoop/index.htm)

[https://hortonworks.com/apache/sqoop/#section_1](https://hortonworks.com/apache/sqoop/#section_1)




