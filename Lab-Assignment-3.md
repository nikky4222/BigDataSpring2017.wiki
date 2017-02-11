<p align="center"><b>LAB ASSIGNMENT 3</b></p><br>
<b>Question</b><br>
1.Implement to build a linear regression model for selected two parameters for chimpanzee’s daily movement, activities and interaction. Define your own datasets.<br>
2.Implement K-Means clustering for the clusters of the chimpanzee’s activities. Define your own data sets.<br>
<b>Linear Regression</b><br>
n this post I will implement the linear regression and get to see it work on data.  Linear Regression is the oldest and most widely used predictive model in the field of machine learning. The goal is to  minimize the sum of the squared errrors to fit a straight line to a set of data points.<br>
<b>Data Sets</b><br>
A data set has been designed with 4 parameters eating,sleeping,grooming,fighting.A data set has been designed in Matlab<br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab3-Image%20Annotation-K%20Means%20-%20Linear%20Reggresion/Documentation/lineardataset2.png" width=650/><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab3-Image%20Annotation-K%20Means%20-%20Linear%20Reggresion/Documentation/lineardataset3.png" width=650/><br>
Similarly other 2 parameters are considered and the values are obtained resulting a final dataset as mentioned below.<br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab3-Image%20Annotation-K%20Means%20-%20Linear%20Reggresion/Documentation/scalalineardataset.png" width=650/>
The program takes the above mentioned text file as an input and calculate the error.The step size and iteration can be changed based on the accuracy.<br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab3-Image%20Annotation-K%20Means%20-%20Linear%20Reggresion/Documentation/linearprogram.png" width=650/><br>
After the program has been executed the mean train and test error is found.<br>
<b>K Means Clustering</b><br>
k-means clustering aims to partition n observations into k clusters in which each observation belongs to the cluster with the nearest mean, serving as a prototype of the cluster.<br>
<b>Dataset</b><br>
A dataset is created similarly as done for linear regression with 4 parameters using Matlab.The data is mentioned below.<br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab3-Image%20Annotation-K%20Means%20-%20Linear%20Reggresion/Documentation/kmeansdataset.png" width="650/>
This input file is given as an input to the program which group the similar clusters.The number of clusters is mentioned as 3.And the number of iterations can be increased for finer results.<br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab3-Image%20Annotation-K%20Means%20-%20Linear%20Reggresion/Documentation/kmeansprogram.png" width=650/><br>
The Mean squared error is calculated based on the clusters and the centroid.<br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab3-Image%20Annotation-K%20Means%20-%20Linear%20Reggresion/Documentation/kmeansoutput.png" width=650/><br>
<b>Image Annotation Using Clarifai API</b>





