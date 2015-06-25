##Lahman Baseball Dataset

Available here: [Lahman Baseball Dataset](http://seanlahman.com/files/database/lahman-csv_2014-02-14.zip)

##W3 School

We'll be playing with the live database available here:

http://www.w3schools.com/sql/trysql.asp?filename=trysql_select_all

##Questions

Let's walk through a few examples:

1) Retrieve all Customers from Madrid

```sql
SELECT * FROM Customers WHERE City='Madrid'
```

2) What is the most common city for customers?

```sql
SELECT City, COUNT(*) FROM Customers GROUP BY City
```

3) What category has the most products?

```sql
SELECT CategoryName, COUNT(*) FROM Categories INNER JOIN Products on (Categories.CategoryID = Products.CategoryID) GROUP BY CategoryName
```

##On your own:

1. What customers are from the UK
2. What is the name of the customer who has the most orders?
3. What supplier has the highest average product price?
4. What category has the most orders?

* 5. What employee made the most sales (by number of sales)?

** 6. What employee made the most sales (by value of sales)?

** 7. What Employees have BS degrees? (Hint: Look at LIKE operator)

** 8. What supplier has the highest average product price *assuming they have at least 2 products* (Hint: Look at the HAVING operator)

##Bonus:

Download and set up MySQL server Open-source SQL DB:

[MySQL Download](http://dev.mysql.com/downloads/mysql/)

[MySQL Installation](http://dev.mysql.com/doc/refman/5.6/en/installing.html)

Download and set up MySQL Workbench: 

[MySQL Workbench Download](http://dev.mysql.com/downloads/workbench/)

Use [this script](https://github.com/ga-students/DS_BOS_04/blob/master/Lesson02/BDB-sql-2009-11-25.sql.zip) in the manner described [here](http://sabernerd.blogspot.com/2010/10/setting-up-database.html) to load all of the [Lahman Baseball Dataset](http://seanlahman.com/files/database/lahman-csv_2014-02-14.zip) into a MySQL DB.


Use the appropriate SQL query to find all of the Triple Crown (Award) winners ever in Major League Baseball.  Return this list ordered in descending order first by batting average, then by RBIs, then by home runs.