In this ICP we have 3 use cases that are 

## Scoop
In this in-class programming Sqoop is used for transferring the tables from relational MySQL to Hadoop and Hive. Also we consider a dataset  and queries for wordcount, identifying patterns using regular expressions and finding out the statistics of that data. 

## Implementation using 
MYSQL,Sqoop,Hive

## 1) Use Sqoop to import and export mySQL Tables to Hadoop

### 1-1) 1.Use Sqoop to import mySQL Tables to HDFS.

1. First we created a table in My SQL
![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/ICP%205/Documentation/Q1%20-1.Table%20Creation.PNG)

2. Importing Table using Sqoop
![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/ICP%205/Documentation/Q1%20-1-2.Table%20Creation.PNG)

3. Retrieving the table in hadoop
![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/ICP%205/Documentation/Q1%20-1-3.Table%20Creation.PNG)

### 1-2) Use Sqoop to import and export mySQL Tables to Hadoop

1. Creating Table
![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/ICP%205/Documentation/Q1%20-2-1.Table%20Creation.PNG)

2. Exporting table
![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/ICP%205/Documentation/Q1%20-2-2.Sqoop.PNG)

3. Displaying the table
![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/ICP%205/Documentation/Q1%20-2-3.print.PNG)


## 2-1) Create Hive Tables through HQL Script , Use Sqoop to import and export tables to Relational Databases

### 2-2) Use Sqoop to Import from hive to SQL
1. Creating table in hive
![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/ICP%205/Documentation/Q2%20-1-1.Table%20Creation.PNG)

2. Using scoop to transfer the table from hive to SQL
![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/ICP%205/Documentation/Q2%20-1-2.ScoopHive%20toSQL.PNG)

### 2-2) Use Sqoop to import and export SQL to Hive
![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/ICP%205/Documentation/Q2%20-2-1.SQL%20TO%20HIVE.PNG)

## 3) Perform three queries from databases
1. Creating and importing stocks table
![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/ICP%205/Documentation/Q3-1.Stocks%20Creation.PNG)

2. Word Count on shakespeare
![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/ICP%205/Documentation/stocks%20wordcount.jpg)

3. Computer Statistics
![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/ICP%206/Documentation/Stocks%20Statistics.jpg)

4. Pattern Matching
![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/ICP%205/Documentation/Pattern_matching.jpg)

## Configurations used for SQL:

* Launch mysql service using command : sudo service mysqld start.

* Enter the Mysql shell using command : mysql -u root -pcloudera.

## Limitations

* Implementation Of complex data types in hive
