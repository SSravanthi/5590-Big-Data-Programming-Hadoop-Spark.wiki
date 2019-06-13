# **Module-1: ICP4**

## **Problem Statement:**

1. Create table and load data to table (petrol dataset) - perform the given queries

2. Create table and load data to table (olympic dataset) - perform the given queries

3. Split the datasets petrol or olympic and perform join operation by using one where clause.

## Features:

1. Install virtual box

2. Install cloudera

3. Open the terminal and run the queries in terminal -hive

## **Procedure to Perform Tasks:**

**Queries for datasets:**

Task 1: Petrol.txt dataset

1. `create table petrol (distributer_id STRING,distributer_name STRING,amt_IN STRING,amy_OUT STRING,vol_IN INT,vol_OUT INT,year INT)  row  format delimited fields terminated by "," stored as textfile;`

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP4/Documentation/Create%20Table_petrol%20dataset.PNG)

2. `load data local inpath "/home/cloudera/Desktop/petrol.txt"  into table petrol;`

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP4/Documentation/Load%20data%20to%20table_petrol%20dataset.PNG)

3. `SELECT distributer_name, SUM(vol_OUT)  FROM  petrol GROUP  BY distributer_name;`

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP4/Documentation/Query%201_petrol%20dataset.PNG)

4. `SELECT distributer_id,vol_OUT FROM petrol order by vol_OUT desc limit 10;`

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP4/Documentation/Query%202_petrol%20dataset.PNG)

5. `SELECT distributer_id,vol_OUT FROM petrol order by vol_OUT limit 10;`

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP4/Documentation/Query%203_petrol%20dataset.PNG)

6. `SELECT year,distributer_name FROM petrol where (vol_IN-vol_OUT)>500 ORDER BY distributer_name;`

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP4/Documentation/Query%204_petrol%20dataset.PNG)

7. `SELECT year,distributer_name FROM petrol where (vol_IN-vol_OUT)<500 ORDER BY distributer_name;`

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP4/Documentation/Query%205_petrol%20dataset.PNG)

8. `describe petrol;`

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP4/Documentation/Query%206_petrol%20dataset.PNG)


**Task 2: Olympic.csv dataset**

1. `create table olympic(athelete STRING,age INT,country STRING,year STRING,closing STRING,sport STRING,gold INT,silver INT,bronze INT,total INT) row format delimited fields terminated by "\t" stored as textfile;`

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP4/Documentation/Create%20table.PNG)

2. `load data local inpath ‘/home/cloudera/Desktop/Dataset/olympic_data.csv’ into table olympic;`

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP4/Documentation/Load%20data%20to%20table.PNG)

3. `select country,SUM(total) from olympic where sport = 'Swimming' GROUP BY country;`

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP4/Documentation/Query%201_olympic%20dataset.PNG)

4. `select year,SUM(total) from olympic where country = 'India' GROUP BY year;`

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP4/Documentation/Query%202_olympic%20dataset.PNG)

5. ``select country,SUM(total) from olympic GROUP BY country;``

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP4/Documentation/Query%203_olympic%20dataset.PNG)

6. `select country,SUM(gold) from olympic GROUP BY country;`

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP4/Documentation/Query%204_olympic%20dataset.PNG)

7. `select country,year,'gold','bronze','silver' from olympic where sport = "Shooting" GROUP BY year,country;`

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP4/Documentation/Query%205_olympic%20dataset.PNG)

8. `describe olympic;`

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP4/Documentation/Query%206_olympic%20dataset.PNG)

**Bonus Question:**

1. `ALTER TABLE olympic REPLACE COLUMNS(athelete STRING, age INT, year STRING);`

2. `ALTER TABLE olympic RENAME TO new_olympic;`

3. `ALTER TABLE olympic REPLACE COLUMNS(country STRING, gold INT, year STRING, silver int);`

4. `SELECT n.athelete, n.age, n.year, o.country, o.gold, o.silver FROM new_olympic n JOIN olympic o ON (n.year = o.year);`

5. `SELECT n.athelete, n.age, n.year, o.country, o.gold, o.silver FROM new_olympic n JOIN olympic o ON (n.year = o.year) where country = "United States" GROUP BY n.athelete, n.age, n.year, o.country, o.gold, o.silver;`

![](https://github.com/SSravanthi/5590-Big-Data-Programming-Hadoop-Spark/blob/master/ICP4/Documentation/JOIN%20query%20to%20olympic%20dataset.PNG)


## **References:**

**A.Thusooet al. Hive:**  a warehousing solution over a map-reduce framework. Proceedings of VLDB09', 2009.

**Hadoop 2009:** [http://www.slideshare.net/cloudera/hw09-hadoop-development-at-facebook-hive-and-hdfs](http://www.slideshare.net/cloudera/hw09-hadoop-development-at-facebook-hive-and-hdfs)

**Facebook Data Team:** [http://www.slideshare.net/zshao/hive-data-warehousing-analytics-on-hadoop-presentation](http://www.slideshare.net/zshao/hive-data-warehousing-analytics-on-hadoop-presentation)

**Cloudera:** [http://www.cloudera.com/videos/introduction_to_hivehttps://acadgild.com/blog/hive-real-life-use-cases](http://www.cloudera.com/videos/introduction_to_hivehttps://acadgild.com/blog/hive-real-life-use-cases)


