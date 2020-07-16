## INTRODUCTION: Working on Data frame and SQL in Spark.

## IMPLEMENTATION:

### Question 1: 
**1) Import the dataset and create data frames directly on import.**
* Import the dataset given and read the content in the file.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_10/Documentation/1%201_1.PNG)

**2) Save the data to a file.**
* Have to read the content in the file and store it in another file.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_10/Documentation/2%201_2.PNG)

* File will be created in the folder.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_10/Documentation/2%20output.PNG)

**3) Check for Duplicate records in the dataset.**
* Check for the duplicate files and drop if any followed by its verification.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_10/Documentation/3%20nulls.PNG)

* Count the output after dropping nulls will be as follows.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_10/Documentation/3%20output.PNG)

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_10/Documentation/3%20nulls%20output.PNG)

**4) Apply Union operation on the dataset and order the output by CountryName alphabetically.**
* Create two tables for male and female based on header gender and later merge them using union operation.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_10/Documentation/4%20code.PNG)

* Output:

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_10/Documentation/4%20output.PNG)

**5) Use Groupby Query based on treatment.**

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_10/Documentation/5%20code.PNG)

* Output obtained will be as follows:

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_10/Documentation/5%20output.PNG)

### Question 2:
**1)Apply the basic queries related to Joins and aggregate functions (at least 2)**
**JOIN QUERY:**
* Select content from both male and female tables joined by country.

"select m.age,m.Country,m.Gender, m.treatment,f.Gender,f.treatment from Table_Male m join Table_Female f on m.Country = f.Country"

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_10/Documentation/6%20code.PNG)

Output:

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_10/Documentation/6%20output.PNG)

**Aggregate Function:**

Calculate sum of ages of all the people in the dataframe.

"select sum(Age),count(Gender) from Survey"

* Output:

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_10/Documentation/7%20output1_.PNG)

**Join query:**

"select m.age,m.Country,m.Gender, m.treatment,f.Gender,f.treatment from Table_Male m left join Table_Female f on m.State = f.State"

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_10/Documentation/7%20output2_.PNG)

**2) Write a query to fetch 13th Row in the dataset.**
* Identifies 13th row content and displays it.
![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_10/Documentation/7%20code.PNG)

* Output:
![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_10/Documentation/7%20output2.PNG)
