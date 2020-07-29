## OBJECTIVE: Working on Machine Learning algorithms using spark.

## IMPLEMENTATION: 

* Make initial setup.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_14/Documentation/1.PNG)

* Upload all the given datasets.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_14/Documentation/2.PNG)

## IMPLEMENTATION:

### Question 1:

* Read the dataset required to perform task and display the content.
* Create dataframe.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_14/Documentation/3.PNG)

* Convert the data in the dataset to integer type.
* Print the schema.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_14/Documentation/4.PNG)

* Consider a particular label and print the schema.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_14/Documentation/5.PNG)

**1) Naive Bayes.**
* Obtain accuracy using Naive Bayes algorithm.
* Calculate accuracy with smoothing 1.0.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_14/Documentation/6.PNG)

* Calculate accuracy with smoothing value as 10.0.
* Infer the difference.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_14/Documentation/7.PNG)

* There is no difference in the accuracy values obtained.

**2) Decision Tree.**
* Split the data.
* Apply Decision tree algorithm on the created train and test data from the input dataframe.
* Calculate and obtain accuracy.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_14/Documentation/8.PNG)

**3) Random Forest.**
* Apply Random Forest algorithm.
* Calculate accuracy with tree numbers as 10 initially.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_14/Documentation/9.PNG)

* Calculate accuracy with tree numbers as 100 initially.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_14/Documentation/10.PNG)

### Question 2: Clustering.
**Kmeans algorithm.**
* Create spark dataframe using the dataset diabetes.
* Apply Kmeans algorithm.
* Divide clusters and calculate cluster centers.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_14/Documentation/11.PNG)

### Question 3: Regression.
**Linear Regression.**
* Create dataframe using import-85 dataset.
* Apply Linear Regression algorithm.
* Calculate Root Means Square Error and R2square.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_14/Documentation/12.PNG)

**Logistic Regression.**
* Apply Logistic Regression algorithm.
* Initiate multinominal function.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_14/Documentation/13.PNG)


