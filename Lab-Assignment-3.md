<p align="center"><b>LAB ASSIGNMENT 3</b></p><br>
<b>Question</b><br><br>
1.Implement to build a linear regression model for selected two parameters for chimpanzee’s daily movement, activities and interaction. Define your own datasets.<br>
2.Implement K-Means clustering for the clusters of the chimpanzee’s activities. Define your own data sets.<br><br>
<b>Linear Regression</b><br><br>
n this post I will implement the linear regression and get to see it work on data.  Linear Regression is the oldest and most widely used predictive model in the field of machine learning. The goal is to  minimize the sum of the squared errrors to fit a straight line to a set of data points.<br><br>
<b>Data Sets</b><br><br>
A data set has been designed with 4 parameters eating,sleeping,grooming,fighting.A data set has been designed in Matlab<br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab3-Image%20Annotation-K%20Means%20-%20Linear%20Reggresion/Documentation/lineardataset2.png" width=650/><br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab3-Image%20Annotation-K%20Means%20-%20Linear%20Reggresion/Documentation/lineardataset3.png" width=650/><br><br>
Similarly other 2 parameters are considered and the values are obtained resulting a final dataset as mentioned below.<br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab3-Image%20Annotation-K%20Means%20-%20Linear%20Reggresion/Documentation/scalalineardataset.png" width=650/><br><br>
The program takes the above mentioned text file as an input and calculate the error.The step size and iteration can be changed based on the accuracy.<br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab3-Image%20Annotation-K%20Means%20-%20Linear%20Reggresion/Documentation/linearprogram.png" width=650/><br><br>
After the program has been executed the mean train and test error is found.<br><br>
<b>K Means Clustering</b><br><br>
k-means clustering aims to partition n observations into k clusters in which each observation belongs to the cluster with the nearest mean, serving as a prototype of the cluster.<br><br>
<b>Dataset</b><br><br>
A dataset is created similarly as done for linear regression with 4 parameters using Matlab.The data is mentioned below.<br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab3-Image%20Annotation-K%20Means%20-%20Linear%20Reggresion/Documentation/kmeansdataset.png" width="650/><br><br>
This input file is given as an input to the program which group the similar clusters.The number of clusters is mentioned as 3.And the number of iterations can be increased for finer results.<br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab3-Image%20Annotation-K%20Means%20-%20Linear%20Reggresion/Documentation/kmeansprogram.png" width=650/><br><br>
The Mean squared error is calculated based on the clusters and the centroid.<br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab3-Image%20Annotation-K%20Means%20-%20Linear%20Reggresion/Documentation/kmeansoutput.png" width=650/><br><br>
<b>Image Annotation Using Clarifai API</b><br><br>
The Clarifai API offers image and video recognition as a service. Whether you have one image or billions, you are only steps away from using artificial intelligence to recognize your visual content.
The API is built around a simple idea. You send inputs (images) to the service and it returns predictions.<br>
The type of prediction is based on what model you run the input through. For example, if you run your input through the 'food' model, the predictions it returns will contain concepts that the 'food' model knows about. If you run your input through the 'color' model, it will return predictions about the dominant colors in your image.<br>
The output of names,weights that are displayed in the closed are saved to text file which can be used for further proccesing.<br>
Firstly for the video that passed as an input Keyframes an Minframes are generated.<br><br>
<b>Key Frames</b><br><br>
For the video that is sent as an input various key frames are generated.<br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab3-Image%20Annotation-K%20Means%20-%20Linear%20Reggresion/Documentation/keyframe.png" width=650/><br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab3-Image%20Annotation-K%20Means%20-%20Linear%20Reggresion/Documentation/keyframe.png" width=650/><br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab3-Image%20Annotation-K%20Means%20-%20Linear%20Reggresion/Documentation/keyframe.png" width=650/><br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab3-Image%20Annotation-K%20Means%20-%20Linear%20Reggresion/Documentation/image_number.png" width=650/><br><br>
<b>MainFrames</b><br><br
Based on the keyframes the Main frames are generated that summarize the video.<br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab3-Image%20Annotation-K%20Means%20-%20Linear%20Reggresion/Documentation/mainframe.png" width=650/><br><br>
<b>Image Annotation & Summary</b><br><br>
This main frames are given as an input to image annotation program that finds the name,weight for all the mainframes and display the annotations present in each main frame.<br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab3-Image%20Annotation-K%20Means%20-%20Linear%20Reggresion/Documentation/imageinput.png" width=650/><br><br>
An output is generated with the name and weigths.<br>
For the summary the top 6 words is printed as mentioned below by creating a loop and running through the mainframes.<br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab3-Image%20Annotation-K%20Means%20-%20Linear%20Reggresion/Documentation/imageloop.png" width=650/><br><br>
The output for each mainframe is mentioned below.<br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab3-Image%20Annotation-K%20Means%20-%20Linear%20Reggresion/Documentation/imageoutput1.png" width=650/><br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab3-Image%20Annotation-K%20Means%20-%20Linear%20Reggresion/Documentation/imageoutput2.png" width=650/><br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab3-Image%20Annotation-K%20Means%20-%20Linear%20Reggresion/Documentation/imageoutput3.png" width=650/><br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab3-Image%20Annotation-K%20Means%20-%20Linear%20Reggresion/Documentation/imageoutput4.png" width=650/><br><br>
Similarly all other values are displayed.The final annotations are randomly plotted on the image.<br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab3-Image%20Annotation-K%20Means%20-%20Linear%20Reggresion/Documentation/imageannotation.png" width=650/><br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab3-Image%20Annotation-K%20Means%20-%20Linear%20Reggresion/Documentation/imageannotation1.png" width=650/><br><br>
Similarly all other annotations of the main frames are done.








