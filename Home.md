# Spark data frame and SQL
In this ICP, we worked on reading data as Data frames in spark and executing various queries on data frames using SPARK SQL.
We have created a Spark Session by importing `the SparkSession library from pyspark and defined the App name, Configuration and created the Spark context.
## Task 1
by using the spark context,we read the  input data as data frame and have done different queries such as writing the data frame to a separate file.
![](https://github.com/anmisha25/bdpicp10/blob/master/ss1bdp10.PNG)
![](https://github.com/anmisha25/bdpicp10/blob/master/ss2bdp10.PNG)
![](https://github.com/anmisha25/bdpicp10/blob/master/ss3bdp10.PNG)
## Union of data frames:
we have divided the given dataset in to different data frames based on the gender and have created two temporary tables. 
![](https://github.com/anmisha25/bdpicp10/blob/master/ss4bdp10.PNG)
## Group by treatment
![](https://github.com/anmisha25/bdpicp10/blob/master/ss5bdp10.PNG)
# Task 2:
## Join query and aggregation
Here we have performed the join query on the created temporary tables based on the country value.
![](https://github.com/anmisha25/bdpicp10/blob/master/ss6bdp10.PNG)
![](https://github.com/anmisha25/bdpicp10/blob/master/ss7bdp10.PNG)
## Fetch 13 row in dataset
here first we created a temporary view for the top 13 rows and limited to 13 and then we have limited to 1 after arranging them in descending order.
 ![](https://github.com/anmisha25/bdpicp10/blob/master/ss8bdp10.PNG)



