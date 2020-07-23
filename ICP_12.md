## INTRODUCTION: To perform an analysis on Distributed Collection of Data.

## IMPLEMENTATION: 
* Manage the dependencies initially in build.sbt.

### QUESTION 1
### 1. Import the dataset as a csv file and create data frames directly on import then create graph out of the data frame created.
* Here we are importing the two datasets stations.csv and trips.csv and we are also creating dataframes directly.


![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_12/Documentation/1.PNG)

* The stations.csv and trips.csv files are imported and dataframes are created.
* Schema will be printed.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_12/Documentation/2.PNG)

### 2. Concatenate chunks into list & convert to DataFrame.
* In this code we are concatinating two columns longitude and latitude of the station dataset.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_12/Documentation/3.PNG)

### 3. Will be eliminating duplicate columns.
### 4. Renaming the columns.
* We will be renaming the columns in both the datasets.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_12/Documentation/4.PNG)

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_12/Documentation/5.PNG)

### 5. OUTPUT DATA FRAME
* The dataframes of stations and trips are displayed below.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_12/Documentation/6.PNG)

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_12/Documentation/7.PNG)

### 6. Create vertices.
### 7. Show some vertices.
### 8. Show some edges.
* We will be creating vertices to the station dataset and edges to the trips dataset.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_12/Documentation/8.PNG)

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_12/Documentation/9.PNG)

### 9. Vertex in-Degree.
### 10. Vertex out-Degree.
* Will display the in-degree and out-degree in descending order with a limit 5.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_12/Documentation/10.PNG)

### 11. Apply the motif findings.
* In this code we are finding the motif as we are writing the pattern for the subgraph we haven taken as the product of a goes to product and vice versa. * We are displaying the possibilities here.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_12/Documentation/11.PNG)

### 12. Apply Stateful Queries.
* This code is to find the motif by carrying state along the path.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_12/Documentation/15.PNG)

### 13. Subgraphs with a condition.
* This is the code to retrieve all the data which has trip duration greater than 600.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_12/Documentation/16.PNG)

### BONUS QUESTION: 
### 1. Vertex degree.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_12/Documentation/12.PNG)

### 2. What are the most common destinations in the dataset from location to location.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_12/Documentation/13.PNG)

### 3. What is the station with the highest ratio of in degrees but fewest out degrees. As in, what station acts as almost a pure trip sink. A station where trips end at but rarely start from.
* In this code we are creating the in and out degree views and selecting the indegree, outdegree and id and joining them with inclusion of ids. 
* Then creating the view and selecting the id from the view as ordering indegree as ascending and outdegree as descending and displaying them.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_12/Documentation/14.PNG)

### 4. Save graphs generated to a file.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_12/Documentation/17.png)




