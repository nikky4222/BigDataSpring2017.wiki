<p align="center"><b><u>Big Data Assignment 5</u></b></p><hr>
<b>Student id:</b>16231555<br>
<b>Class id:</b>18<br>
<b>Name:</b>Lakshmi Nikitha Kona<br><hr>
## <b><u>Task 1</u></b><br>
Create  your  own  dataset  for  Image  Classification  Problem.  Use  the  workflow  as  discussed  in  the Tutorial  4 Session  using  any  classification  algorithm  (e.g.,  Random  Forest,  Naïve  Bayes)  excluding Decision Tree. Report the accuracy and confusion matrix obtained.<br><hr>
## <b><u>Why Image Classification?</u></b><br>
The intent of the classification process is to categorize all pixels in a digital image into one of several land cover classes, or "themes". This categorized data may then be used to produce thematic maps of the land cover present in an image. Normally, multispectral data are used to perform the classification and, indeed, the spectral pattern present within the data for each pixel is used as the numerical basis for categorization (Lillesand and Kiefer, 1994). The objective of image classification is to identify and portray, as a unique gray level (or color), the features occurring in an image in terms of the object or type of land cover these features actually represent on the ground.<br>
## <b><u>Steps Followed</u></b><br>
First the data is divided to Training and Testing data.<br>
We have divided the training data to required number of classes.<bt>
Key Features are extracted using SIFT and Feature descriptor is constructed.<br>
Kmeans clustering is performed to group similar features.<br>
These centroids and cluster centers are passed to the bag of words to create histograms.<br>
The histograms are given to Random tree classifier for classification.<br>
Then the test data is used for accuracy.<br>
## <b><u>Training Data</u></b><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab5-Google%20Conversation%20API%20-%20Client%20Application/Documentation/train.PNG" width=650/><br>
## <b><u>Image Classes</u></b><br>
Four classes are taken as image categories.They are "dolphin","elephant","sun",flower".<br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab5-Google%20Conversation%20API%20-%20Client%20Application/Documentation/list.png" width=650/><br>
## <b><u>Models Generated</u></b><br>
After performing extraction,clustering,Histogram creation and classification the models are saved.<br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab5-Google%20Conversation%20API%20-%20Client%20Application/Documentation/model.PNG" width=650/><br>
## <b><u>Test Data</u></b><br>
Then the test data is passed to find the accuracy.<br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab5-Google%20Conversation%20API%20-%20Client%20Application/Documentation/test.PNG" width=650/><br>
## <b><u>Confusion Matrix</u></b><br>
Finally confusion matrix is created for evaluating the performance and if the classification was done correctly.<br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab5-Google%20Conversation%20API%20-%20Client%20Application/Documentation/confusion.PNG" width=650/><br>
## <b><u>Task 2</u></b><br>
Write a client application using the Spark API to connecting between Spark and your client. Your client can be either Web application or Android application. Refer to Tutorial 5 Spark API tutorial.<br><hr>
To establish a connection the server is executed first and it will wait for the client to get connected.<br>
After the client gets connected the data is fetched from the server and displayed on the HTML page.<br>
## <b><u>Server Program</u></b><br>
The below screenshots shows how the server is waiting for the client.<br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab5-Google%20Conversation%20API%20-%20Client%20Application/Documentation/serverprog.PNG" width=650/><br>
## <b><u>Connecting to the Server</u></b><br>
From the command prompt we are connecting to the server.<br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab5-Google%20Conversation%20API%20-%20Client%20Application/Documentation/servercmd.PNG" width=650/><br>
## <b><u>Waiting For Client</u></b><br>
After successful Connection the server will wait for the client.<br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab5-Google%20Conversation%20API%20-%20Client%20Application/Documentation/serverrunning.PNG" width=650/><br>
## <b><u>Client Application</u></b><br>
After the client has connected the application predicts the image and the proccessing is done in the server program and displayed in the html page.<br>
## <b><u>Image Classification</u></b><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab5-Google%20Conversation%20API%20-%20Client%20Application/Documentation/homesun.PNG" width=650/><br>
Lets predict the sunflower.After clicking the button processing takes place.<br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab5-Google%20Conversation%20API%20-%20Client%20Application/Documentation/suncatgif.PNG" width=650/><br>
## <b><u>Result</u></b><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab5-Google%20Conversation%20API%20-%20Client%20Application/Documentation/sunans.PNG" width=650/><br>
The predicted image sun is displayed in spark console which is fetched to the client.<br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab5-Google%20Conversation%20API%20-%20Client%20Application/Documentation/sunscalapredict.PNG" width=650/><br>
Similarly prediction is done for few other images.<br>
## <b><u>Image Classification For Dolphin & Elephant</u></b><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab5-Google%20Conversation%20API%20-%20Client%20Application/Documentation/dolphin.PNG" width=650/><br>
Similarly its done for another image also.<br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab5-Google%20Conversation%20API%20-%20Client%20Application/Documentation/elephant.PNG" width=650/>
## <b><u>Task3</u></b><br>
Build a simple application to have a conversion using Google Conversation Actions API about the summary you had generated about your video. Refer to Tutorial 5 Conversion Actions API tutorial. <hr>
## <b><u>Agent Creation</u></b><br>
To generate the summary first we need to create an agent in API.AI.This agent helps us to create entities and intents.<hr>
This helps us to have a conversion using Google Conversation Actions API.<br>
An agent name video has been created.Then entities and intents need to be created.<br>
## <b><u>Entity Creation</u></b><br>
Entities represent concepts and serve as a powerful tool for extracting parameter values from natural language inputs.<br>
The entities that are used in a particular agent will depend on the parameter values that are expected to be returned as a result of agent functioning. In other words, a developer need not create entities for every concept mentioned in the agent – only for those required for actionable data.<br>
We have created below entities about the video in lab4.<br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab5-Google%20Conversation%20API%20-%20Client%20Application/Documentation/entity.PNG" width=650/><br>
## <b><u>Intent Creation</u></b><br>
An intent represents a mapping between what a user says and what action should be taken by your software.<br>
Intent interfaces have the following sections:<br>
User says<br>
Action<br>
Response<br>
Contexts<br>
We have created intents as below.<br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab5-Google%20Conversation%20API%20-%20Client%20Application/Documentation/intent.PNG" width=650/><br>
Based on the questions asked they are tagged to the coressponding entities.<br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab5-Google%20Conversation%20API%20-%20Client%20Application/Documentation/intentcreation.PNG" width=650/><br>
## <b><u>Web Simulator</u></b><br>
To interact with the Google Conversation we need to integrate with the web simulator.It answers us based on the questions
asked,by checking with the corresponding entity and intents.<br>
## <b><u>Conversation</u></b><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab5-Google%20Conversation%20API%20-%20Client%20Application/Documentation/json1.PNG" width=650/><br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab5-Google%20Conversation%20API%20-%20Client%20Application/Documentation/json2.PNG" width=650/><br><hr>



























