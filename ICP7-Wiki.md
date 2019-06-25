**Module-1: ICP7**

**Problem Statement:**

Cassandra(CQL Command Line)
Write a document and include your CQL screen shots for the commands below. Use the datasets provided to you in class and create a KEYSPACE with the name “test” or use appropriate KEYSPACE according to your choice. You have the flexibility to change data according to your requirements. 

1.List the empno,ename,jobtitle,and hiredate of employee from the employee table.

2.List the name,salary of the employees who are clerks.

3.List the name,job,salary of every employee joined on ‘december 17,1980’,

4.List name and annual salary of all the employees.

5.List the department name & deptno for departments having deptno.>=20

6.Display employees’ names, salary and manager values of those employees whose salary is 500 from EMP table using SELECT statement.

**Bonus:**

1.Write a query that displays enames with first letter capitalized and all other letters in lowercase and length of enames whose enames start with J, A or N.

2.Import any data from the given data set and apply the commands given.

**Features:**

* Install Python 2.7

* Install jdk 

* Install Cassandra

* Open the cqshl and run the cql commands

Task 1:

## **Create Keyspace: **
create keyspace bigdata  with replication={'class':'SimpleStrategy', 'replication_factor':1};

## **Create table:** 
cqlsh:bigdata> CREATE TABLE bigdata.emp1 (employee_id int PRIMARY KEY, department text, firstname text, lastname text, years_with_company int, departmentno int, jobtitle text, hiredate text, salary int);

## **Insert data:**
cqlsh:bigdata> INSERT INTO emp1 (employee_id, department, firstname, lastname, years_with_company, departmentno, jobtitle, hiredate, salary) VALUES(1,'Engineering', 'Vijay', 'Ramachandra', 15, 100, 'Manager', 'January 10 2002', 50000);

cqlsh:bigdata> INSERT INTO emp1 (employee_id, department, firstname, lastname, years_with_company, departmentno, jobtitle, hiredate, salary) VALUES(2,'Engineering', 'Ram', 'shankar', 5, 101, 'Clerk', 'February 10 2002', 6000);

cqlsh:bigdata> INSERT INTO emp1 (employee_id, department, firstname, lastname, years_with_company, departmentno, jobtitle, hiredate, salary) VALUES(3,'Sales', 'Ramya', 'shekar', 7, 102, 'Clerk', 'February 10 2012', 16000);

cqlsh:bigdata> INSERT INTO emp1 (employee_id, department, firstname, lastname, years_with_company, departmentno, jobtitle, hiredate, salary) VALUES(4,'Marketing', 'Raman', 'rao', 2, 103, 'Manager', 'February 10 2017', 70000);

cqlsh:bigdata> INSERT INTO emp1 (employee_id, department, firstname, lastname, years_with_company, departmentno, jobtitle, hiredate, salary) VALUES(5,'HR', 'Vivek', 'oberai', 12, 104, 'Accountant', 'March 10 2007', 90000);

cqlsh:bigdata> INSERT INTO emp1 (employee_id, department, firstname, lastname, years_with_company, departmentno, jobtitle, hiredate, salary) VALUES(6,'HR', 'Vinay', 'ibrahim', 4, 104, 'Assistant HR', 'March 10 2015', 80000);

cqlsh:bigdata> INSERT INTO emp1 (employee_id, department, firstname, lastname, years_with_company, departmentno, jobtitle, hiredate, salary) VALUES(7,'Engineering', 'Shyam', 'Kumar', 4, 100, 'Assistant Manager', 'March 10 2015',40000);

### Display the table:

cqlsh:bigdata> select * from emp1;

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP7/Documention/dataload.PNG)

### Query 1:
This query fetches the employee id's, firstname,jobtitle, hiredate.

`select employee_id, firstname, jobtitle, hiredate from emp1;`

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP7/Documention/Q1.PNG)

### Query 2:

This query displays the firstname, lastname, salary of employees who are clerk

`select firstname, lastname, salary from emp1 where jobtitle ='Clerk' ALLOW FILTERING;`

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP7/Documention/Q2.PNG)

### Query 3:

This query displays firstname,lastname, jobtitle, salary of employees who joined on marh 10,2015

`select  firstname, lastname, jobtitle, salary from emp1 where hiredate='March 10 2015' ALLOW FILTERING;`

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP7/Documention/Q3.PNG)

### Query 4:

This query displays the firstname, lastname and annual salary of employees.

`select firstname, lastname, salary*12 from emp1;`

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP7/Documention/Q4.PNG)

### Query 5:

This query displays the department name,department number for the department number greater than or equal to 100

`select department, departmentno from emp1 where departmentno>=100 ALLOW FILTERING;`

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP7/Documention/Q5.PNG)

This query displays the department name,department number for the department number greater than 100

`select department, departmentno from emp1 where departmentno>100 ALLOW FILTERING;`

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP7/Documention/Q5-1.PNG)

### Query 6:

This query displays the firstname, lastname, salary, jobtitle of an employee who is manager and his salary is 50000.

`select  firstname, lastname, salary, jobtitle from emp1 where jobtitle='Manager' AND salary=50000 ALLOW FILTERING;`

 ![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP7/Documention/Q6.PNG)


**Bonus:**

### Query 2:

Import the dataset and performing the above commands

cqlsh> copy bigdata.employee (employee_id, department, lastname, years_with_company) from 'C:\Users\Sravanthi Somalaraju\Documents\Bigdata ICPs\ICP7\Data\employee\employee_entries.csv' WITH DELIMITER='|' AND Header = TRUE;

cqlsh:bigdata> select * from employee;

 employee_id | department  | lastname | years_with_company
-------------+-------------+----------+--------------------
           5 | Engineering | Gonzales |                  2
           1 | Engineering |  Stevens |                  1
           2 | Engineering |    Jones |                  2
           4 |       Sales |   Howard |                  1
           3 |   Marketing |    Smith |                  3

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP7/Documention/B2.PNG)


**Limitations:**

ALLOW FILTERING: When we enter a query with where clause or any operation we have to give allow filtering, otherwise it will through the performance error.

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP7/Documention/Allowfitering.PNG) 


**References:**

[https://downloads.datastax.com/#ddac](https://downloads.datastax.com/#ddac)

[http://cassandra.apache.org/download/](http://cassandra.apache.org/download/)

[https://www.youtube.com/watch?v=Mn1xOHAH_dc](https://www.youtube.com/watch?v=Mn1xOHAH_dc)