### **Submitted by:**
Pavankumar Manchala

## **Apache Lucene:**
* Fast, high performance, scalable search/IR library
* Open source
* Initially developed by Doug Cutting (Also author of Hadoop)
* Indexing and Searching
* Inverted Index of documents
* Provides advanced Search options like synonyms,stop words, based on similarity, proximity

### **Lucene Architecture:**
![](https://camo.githubusercontent.com/0610ddf4b8ca9d8344b6677a50618b4446e87308/68747470733a2f2f647a6f6e652e636f6d2f73746f726167652f74656d702f313739353637392d6c7563656e652d3030322e706e67)

## **Apache Solr:**
* Created by Yonik Seeley for CNET
* Enterprise Search platform for Apache Lucene
* Open source
* Highly reliable, scalable, fault tolerant
* Support distributed Indexing (SolrCloud), Replication, and load balanced querying

### **Solr Architecture:**
![](https://camo.githubusercontent.com/1c687bbaffe6fb45f06d9bce81af85a2ece3a12d/68747470733a2f2f696d6167652e736c696465736861726563646e2e636f6d2f6c7563656e65666f72736f6c72646576656c6f7065727375626572636f6e6631312d3131303731343139333432322d70687061707030312f39352f6c7563656e652d666f722d736f6c722d646576656c6f706572732d332d3732382e6a70673f63623d31333130363732313836)

### In Class Tasks:
### Datasets:
1. Film Dataset:
Dataset: https://github.com/apache/lucene-solr/blob/master/solr/example/films/films.csvICP

2. Books Dataset
Dataset: https://github.com/apache/lucene/Solr/blob/master/solr/example/exampledocs/books.csvICP

Execute any queries on the given dataset.

Queries performed on Books dataset:
1. Query to get specific price
![](https://github.com/PavankumarManchala/BigDataProgrammingICPs/blob/master/Hadoop/ICP6/1.PNG?raw=true) 

2. Query to get Ice in series_t label
![](https://github.com/PavankumarManchala/BigDataProgrammingICPs/blob/master/Hadoop/ICP6/2.PNG?raw=true)

3. Query to get Scifi genre
![](https://github.com/PavankumarManchala/BigDataProgrammingICPs/blob/master/Hadoop/ICP6/3.PNG?raw=true)

4. Query to get inStock with false and display ascending order of price and display series_t, author_s, inStock fields
![](https://github.com/PavankumarManchala/BigDataProgrammingICPs/blob/master/Hadoop/ICP6/4.PNG?raw=true)

5. Query to get the name which contains of
![](https://github.com/PavankumarManchala/BigDataProgrammingICPs/blob/master/Hadoop/ICP6/5.PNG?raw=true)

Queries performed on Films dataset:
Copying the Films dataset:
![](https://github.com/PavankumarManchala/BigDataProgrammingICPs/blob/master/Hadoop/ICP6/6.PNG?raw=true)

Displaying the Films dataset:
![](https://github.com/PavankumarManchala/BigDataProgrammingICPs/blob/master/Hadoop/ICP6/7.PNG?raw=true)

1. Query to display the genre which contains Black
![](https://github.com/PavankumarManchala/BigDataProgrammingICPs/blob/master/Hadoop/ICP6/8.PNG?raw=true)

2. Query to display the specific initial release date
![](https://github.com/PavankumarManchala/BigDataProgrammingICPs/blob/master/Hadoop/ICP6/9.PNG?raw=true)

3. Query to display the Gary in directed by
![](https://github.com/PavankumarManchala/BigDataProgrammingICPs/blob/master/Hadoop/ICP6/10.PNG?raw=true)

Bonus: Query to display the comedy in all fields
![](https://github.com/PavankumarManchala/BigDataProgrammingICPs/blob/master/Hadoop/ICP6/11.PNG?raw=true)

Bonus: Query to display the comedy with limit no of words
![](https://github.com/PavankumarManchala/BigDataProgrammingICPs/blob/master/Hadoop/ICP6/12.PNG?raw=true)

Bonus: Query to display the specific range of versions
![](https://github.com/PavankumarManchala/BigDataProgrammingICPs/blob/master/Hadoop/ICP6/13.PNG?raw=true)