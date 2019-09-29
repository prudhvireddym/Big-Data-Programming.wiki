## Problem Statements:

# ICP1 question: Execute any 5 queries on the given film dataset

# ICP2 question: Execute any 5 queries on the given books dataset.

## Solr
Solr is used for full-text search and real-time indexing. Cores and collections are created, followed by running queries on the given datasets. These datasets are in CSV format and are loaded into Solr by performing modifications to schema.xml file.

## Configuration
The column names for the mo9vies have been modified as below to make it compatible with the schema.xml file
![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/ICP%206/Documentation/Filims%20headings.PNG)

## Queries - Books
1. Scifi Books
 ![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/ICP%206/Documentation/books-scifi.PNG)

2. Price is between 6 to 8 and author is issac
![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/ICP%206/Documentation/books2-%20Price%206%20to%208%20and%20author%20issac.PNG)

3. Whose author is george
![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/ICP%206/Documentation/books3-author%20george.PNG)

4. Proximity Search
![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/ICP%206/Documentation/books4-Proximity.PNG)

5. Books which are not in stock
![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/ICP%206/Documentation/books5-In%20Stock%20false.PNG)

## Queries - Filims

1. All Thriller movies
![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/ICP%206/Documentation/filims1-Thriller.PNG)

2. Movies whose name has iron in it
![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/ICP%206/Documentation/filims2-Name%20Iron.PNG)

3. Which are released between 2003 and 2005
![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/ICP%206/Documentation/filims3-Release%20between%202003%20%26%202005.PNG)

4. Author name is Davis
![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/ICP%206/Documentation/filims4-Davis.PNG)

5. Released on a given day
![](https://github.com/prudhvireddym/Big-Data-Programming/blob/master/ICPs/ICP%206/Documentation/filims5-%20Released%20on%20day.PNG)