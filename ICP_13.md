## INTRODUCTION: analysis on Graph Frames and GraphXAlgorithms in Spark.

## IMPLEMENTATION: 

### Question 1: 
**Import the dataset as a csv file and create data frames directly on import than create graph out of the data frame created.**
* Make initial setup.
* Install all the necessary libraries.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_13/Documentation/1.png)

* Import CSV files.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_13/Documentation/2.png)

* Stations data frame created.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_13/Documentation/3.png)

* Then create vertices and edges from the imported data frames to create the graph.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_13/Documentation/4.png)

* Create edges from Trips data frame.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_13/Documentation/5.png)

* Create graph frame using vertices and edges created.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_13/Documentation/6.png)

### Question 2: Triangle Count.
* Triangle count on the created graph.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_13/Documentation/7.png)

### Question 3: 
**Find Shortest Paths w.r.t. Landmarks.**
* Shortest path will be calculated and gets created on the graph.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_13/Documentation/8.png)

### Question 4: Apply Page Rank algorithm on the dataset.
* Apply Page rank algorithm, it identifies important vertices on the graph based on connections.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_13/Documentation/9.png)

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_13/Documentation/10.png)

### Question 5: Save graphs to a file.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_13/Documentation/11.png)

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_13/Documentation/13.png)

### Bonus Question:
**Question 1: Apply Label Propagation Algorithm.**

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_13/Documentation/14.png)

**Question 2: BFS Algorithm.**

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_13/Documentation/15.png)