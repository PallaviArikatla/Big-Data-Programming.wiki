## OBJECTIVE: 
Perform Word-Count on Twitter Streaming Data.

***

## INTRODUCTION:
* Spark streaming helps to access and process Real-time data with the help of different algorithms like map, Reduce, join etc.
* In this project we use mapReduce algorithm to perform word count on streamed data.

***

## IDEA OF THE PROJECT:
Idea of the project is to apply different concepts learnt in Big-Data-Programming so far. Here we use MapReduce method to calculate word frequency.

***

## USAGE OF PROJECT IN REAL-TIME:
Spark Streaming Context is used for processing the real-time data streams. In real-time, this idea of streaming helps in prediction, analyzing and data processing workloads etc.

***

## IMPLEMENTATION:
* Initiate a socket object with local machine's IP address and a service specific port number.
* Bind the host and port.
* Make client connection.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/project_based_exam-2/Documentation/5%20code1%20socket.PNG)

* Create a twitter developer account to get access.
* Get authorization and collect tweets under desired topic.
* Here I have extracted tweets under topic football.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/project_based_exam-2/Documentation/7%20code3%20topic.PNG)

* Create a class and a model where it extracts only text content from the entire data collected.
* Collect the data and read it to self.
* Run the program and the status gets displayed.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/project_based_exam-2/Documentation/6%20code2%20class.PNG)

**OUTPUT**

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/project_based_exam-2/Documentation/1%20streamdata%20output.PNG)

* Later initialize the streaming part.
* Give the same port number as given earlier with which client receives the data from server.
* Use flatMap, where it helps in splitting up a string or a sentence Separated and terminated by a delimiter space as shown in the code below.
* Using Map and reduce methods, split up the words and count their repetition.
* Store the resultant word frequency and print them. Thus output is obtained.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/project_based_exam-2/Documentation/8%20code1%20streaming.PNG)

**OUTPUT:**

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/project_based_exam-2/Documentation/2%20steamoutput1.PNG)

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/project_based_exam-2/Documentation/3%20streamoutput2.PNG)

***

## CHALLENGES FACED:
Had minor issues while writing tweets into socket as it consumes little more time comparatively. And also getting access from twitter also takes time. Irrespective of these two, entire execution procedure went very effectively without any obstacles.

***

## MILESTONES AND INTEGRATION OF THE PROJECT:
Work went very effective and smooth without any obstacles. Team split-up made it easy to perform tasks. As there is no dependency for one task to other, individuals performed one task each and accomplished the tasks given.