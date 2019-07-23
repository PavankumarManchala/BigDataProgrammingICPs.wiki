### **Submitted By:**
### **Pavankumar Manchala**
### **Class Id: 16**

**Part-1:**

Q1. Import the dataset as a csv file and create data frames directly on import than create graph out of the data frame created.
The dataset downloaded and imported and created data frame. Then graph created with that data frames.

![](https://github.com/PavankumarManchala/BigDataProgrammingICPs/blob/master/Spark/ICP_5/Documentation/a.PNG)

Q2. Concatenate chunks into list & convert to DataFrame.
The chunks are created and then concatenate.
![](https://github.com/PavankumarManchala/BigDataProgrammingICPs/blob/master/Spark/ICP_5/Documentation/a.PNG)

Output:
![](https://github.com/PavankumarManchala/BigDataProgrammingICPs/blob/master/Spark/ICP_5/Documentation/1.PNG?raw=true)

Q3. Remove duplicates.
We removed the duplicates by using distinct.
![](https://github.com/PavankumarManchala/BigDataProgrammingICPs/blob/master/Spark/ICP_5/Documentation/3.PNG?raw=true)

Q4. Name Columns.
Used the .withcolumnrenamed for renaming the specified columns.
![](https://github.com/PavankumarManchala/BigDataProgrammingICPs/blob/master/Spark/ICP_5/Documentation/a.PNG?raw=true)

Output: 
![](https://github.com/PavankumarManchala/BigDataProgrammingICPs/blob/master/Spark/ICP_5/Documentation/4.PNG?raw=true)

Q6,Q7,Q8. Create vertices and Show some vertices, edges
Created vertices and edges during import and then displayed those.
![](https://github.com/PavankumarManchala/BigDataProgrammingICPs/blob/master/Spark/ICP_5/Documentation/c.PNG?raw=true)

Output:
![](https://github.com/PavankumarManchala/BigDataProgrammingICPs/blob/master/Spark/ICP_5/Documentation/5.PNG?raw=true)

Q9. Vertex in-Degree: The indegree is the number of incoming edges at particular vertex
Q10. Vertex out-Degree: The outdegree is the number of outgoing edges at particular vertex
![](https://github.com/PavankumarManchala/BigDataProgrammingICPs/blob/master/Spark/ICP_5/Documentation/b.PNG?raw=true)

Output:
![](https://github.com/PavankumarManchala/BigDataProgrammingICPs/blob/master/Spark/ICP_5/Documentation/6.PNG?raw=true)

Q11. Apply the motif findings.
Finding the edge from source to destination and then different edge from destination to source.
![](https://github.com/PavankumarManchala/BigDataProgrammingICPs/blob/master/Spark/ICP_5/Documentation/b.PNG?raw=true)

Output:
![](https://github.com/PavankumarManchala/BigDataProgrammingICPs/blob/master/Spark/ICP_5/Documentation/7.PNG?raw=true)

**Bonus:**

Q1. Vertex degree
The number of incoming and outgoing edges at each vertex.
![](https://github.com/PavankumarManchala/BigDataProgrammingICPs/blob/master/Spark/ICP_5/Documentation/8.PNG?raw=true)

Q2. what are the most common destinations in the dataset from location to location.
The most common destinations is found.
Output:
![](https://github.com/PavankumarManchala/BigDataProgrammingICPs/blob/master/Spark/ICP_5/Documentation/8.PNG?raw=true)

Q3. what is the station with the highest ratio of in degrees but fewest out degrees. As in, what station acts as almost a pure trip sink. A station where trips end at but rarely start from.
![](https://github.com/PavankumarManchala/BigDataProgrammingICPs/blob/master/Spark/ICP_5/Documentation/b.PNG?raw=true)

Output:
![](https://github.com/PavankumarManchala/BigDataProgrammingICPs/blob/master/Spark/ICP_5/Documentation/8.PNG?raw=true)

Q4. Save graphs generated to a file.
![](https://github.com/PavankumarManchala/BigDataProgrammingICPs/blob/master/Spark/ICP_5/Documentation/b.PNG?raw=true)

Output:

![](https://github.com/PavankumarManchala/BigDataProgrammingICPs/blob/master/Spark/ICP_5/Documentation/9.PNG?raw=true)