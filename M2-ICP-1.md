### **Prerequisites:**
1. Intellij Idea 2019.1.1

2. Install scala tools while installing Intellij Idea 2019.1

a) Create a project in scala and select SBT after that run a sample program

b) Set the hadoop home directory to (Drive_Letter)://winutils in the program

### **ICP Description and screenshots:**
Q1. Spark program on word count with two transformations and two actions.

----> Program: 
code
![](https://github.com/PavankumarManchala/BigDataProgrammingICPs/blob/master/Spark/ICP_1/Documentation/1/code_ta.PNG?raw=true)
Here we used transformations parallelize, map, filter, flatmap and in actions we used count, reduce, collect.

Used transformations and actions to write code for word count.
Transformations used flatmap, map, sortby and actions used foreach, take.
![](https://github.com/PavankumarManchala/BigDataProgrammingICPs/blob/master/Spark/ICP_1/Documentation/1/code_wc.PNG?raw=true)

-----> Input File:

![](https://github.com/PavankumarManchala/BigDataProgrammingICPs/blob/master/Spark/ICP_1/Documentation/1/input_words_wc.PNG?raw=true)

-----> exit code 0 output:
![](https://github.com/PavankumarManchala/BigDataProgrammingICPs/blob/master/Spark/ICP_1/Documentation/1/output_wc.PNG?raw=true)

Q2. Secondary Sorting:

-----> Code:
![](https://github.com/PavankumarManchala/BigDataProgrammingICPs/blob/master/Spark/ICP_1/Documentation/2/sortingcode.PNG?raw=true)

Here we split the input by "," and used the map, after then we used groupbykey, mapvalues in the reducer phase.

----> Input file:

![](https://github.com/PavankumarManchala/BigDataProgrammingICPs/blob/master/Spark/ICP_1/Documentation/2/sortinginput.PNG?raw=true)

-----> pairs RDD output:
![](https://github.com/PavankumarManchala/BigDataProgrammingICPs/blob/master/Spark/ICP_1/Documentation/2/pairsRDD.PNG?raw=true)

-----> List RDD output:
![](https://github.com/PavankumarManchala/BigDataProgrammingICPs/blob/master/Spark/ICP_1/Documentation/2/listRDD.PNG?raw=true)

-----> Output files:
![](https://github.com/PavankumarManchala/BigDataProgrammingICPs/blob/master/Spark/ICP_1/Documentation/2/val_x_output.PNG?raw=true)

![](https://github.com/PavankumarManchala/BigDataProgrammingICPs/blob/master/Spark/ICP_1/Documentation/2/val_y_output.PNG?raw=true)

Bonus:

----> Code and Output:
![](https://github.com/PavankumarManchala/BigDataProgrammingICPs/blob/master/Spark/ICP_1/Documentation/Bonus/charcount.PNG?raw=true)

Here we used collection and hash maps for the frequency count of characters.

**M2 ICP1 video explanation:** https://drive.google.com/open?id=1Q25KaGNybpWHiICeoOAeNKgk9iE-AqXF


         or

https://github.com/PavankumarManchala/BigDataProgrammingICPs/blob/master/Spark/ICP_1/ICP1.mp4



**All ICPs videos link:** https://drive.google.com/open?id=1racqWkfI10T-CpLYEDYCvJRSRhhLGsWL

