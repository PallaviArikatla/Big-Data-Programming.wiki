## OBJECTIVE: TO PERFORM QUERIES USING APACHE SOLR

### QUESTION 1: 

For dataset Music

**Steps:**

* Create music1 schema configuration with the following command.

solrctl instancedir --generate /tmp/music1

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_6/Documentation/1.%20path%20create%20and%20schemaEdit.PNG)

* Go through the dataset we work on and change the indexes according to the ID's in the dataset.

Type the following command:

gedit /tmp/music1/conf/schema.xml

with which you'll enter into schema page and edit the page as follows according to the dataset:

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_6/Documentation/2.%20edited%20schema.PNG)

* Have to create instance directory followed by creating collection using following commands:

solrctl instancedir --create music1 /tmp/music1

solrctl collection --create music1

* The file will be created in the Solr terminal. Select the dataset and upload it in the interface.

* Now run the queries 

* _Keyword matching_: In this search it looks for that particular keyword alone.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_6/Documentation/5.%201%20keyword%20matching.PNG)

* _Wildcard matching_: In this search it looks for the entire string and displays it.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_6/Documentation/5.%202%20widlcard%20matching.PNG)

* _Range_: It displays data in the specified range.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_6/Documentation/5.%203%20range.PNG)

* _Boost_: It prioritizes the content as per the request considering boosting factor.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_6/Documentation/5.%204%20boost.PNG)


### QUESTION 2:

For the dataset Books.

* Follow the same procedure as above while creating second instance.

Use the following commands:

solrctl instancedir --generate /tmp/books

gedit /tmp/books/conf/schema.xml

solrctl instancedir --create books /tmp/books

solrctl collection --create books

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_6/Documentation/3.%20books.PNG)

* Edit the schema as per the dataset as follows:

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_6/Documentation/4.%20edited%20schema.PNG)

* Run the following queries in Solr.

* _Keyword matching:_ In this search it looks for that particular keyword alone.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_6/Documentation/6.%202%20key%20matching.PNG)

* _Proximity:_ It prints the data asked in the query collecting data from dataset within proximity factor provided.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_6/Documentation/6.%203%20proximity.PNG)

* _Sort_: Sorts data using search parameter we give in the query.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_6/Documentation/6.%204%20sort.PNG)

* _Fuzzy Logic_: Provides data based on approximation.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_6/Documentation/6.%205%20fuzzy%20logic.PNG)

* _AND logic_: Compares and provides two outputs at a time.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/ICP_6/Documentation/6.%206%20AND%20logic.PNG)


VIDEO LINK:
http://youtu.be/Ln1pxWMorLI?hd=1




