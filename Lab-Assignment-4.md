<p align="center"><b>Assignment 4</b></p><br>
<b>Question</b><br>
Create your own dataset for Image Classification Problem. Use the workflow as discussed in the Tutorial 4 Session using Decision Tree Algorithm. Report the accuracy and confusion matrix obtained. In  the  Wiki  Page,  include  a  brief  description  of  your  dataset  and  purpose  behind  image  classification problem.<br>
I have created a list with four classes <b>dolphin,elephant,flower,sun.</b><br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab4-Image%20Classification/Documentation/list.png" width="650"><br>
The training images corresponding to the list are.<br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab4-Image%20Classification/Documentation/train1%60.png" width=650/><br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab4-Image%20Classification/Documentation/train2.png" width=650/><br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab4-Image%20Classification/Documentation/train3.png" width=650/><br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab4-Image%20Classification/Documentation/train4.png" width=650/><br><br>
From the main functions all the functions are called in sequence.<br>
<b>SIFT.</b><br>
Scale-invariant feature transform (SIFT) is an algorithm in computer vision to detect and describe local features in images.
or any object in an image, interesting points on the object can be extracted to provide a "feature description" of the object. This description, extracted from a training image, can then be used to identify the object when attempting to locate the object in a test image containing many other objects. To perform reliable recognition, it is important that the features extracted from the training image be detectable even under changes in image scale, noise and illumination. Such points usually lie on high-contrast regions of the image, such as object edges.
Another important characteristic of these features is that the relative positions between them in the original scene shouldn't change from one image to another. For example, if only the four corners of a door were used as features, they would work regardless of the door's position; but if points in the frame were also used, the recognition would fail if the door is opened or closed. Similarly, features located in articulated or flexible objects would typically not work if any change in their internal geometry happens between two images in the set being processed. However, in practice SIFT detects and uses a much larger number of features from the images, which reduces the contribution of the errors caused by these local variations in the average error of all feature matching errors.<br>
Firstly the main program calls the descriptors and the the keypoints are calculated.<br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab4-Image%20Classification/Documentation/featureextract1.png" width=650/><br><br>
This function call calls the descriptors functions which gives the desired keypoints.<br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab4-Image%20Classification/Documentation/featureextractfunc.png" width=650/><br>
These keypoints are passed to the kmeans algorithm.<br>
<b>KeyMeansClustering</b><br>
k-means clustering is a method of vector quantization, originally from signal processing, that is popular for cluster analysis in data mining. k-means clustering aims to partition n observations into k clusters in which each observation belongs to the cluster with the nearest mean, serving as a prototype of the cluster. This results in a partitioning of the data space into Voronoi cells.<br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab4-Image%20Classification/Documentation/kmeans.png" width=650/><br>
Kmeans is calculated for different cluster values.Based on the cluster size the output has varied.<br><br>
<b>kmeans for 100 clusters</b><br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab4-Image%20Classification/Documentation/kmeans100.png" width=650/><br>
<b>kmeans for 300 clusters</b><br>
Similary the kmeans is calculated for 300 clusters.<br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab4-Image%20Classification/Documentation/kmeans300.png" width=650/><br>
<b>kmeans for 900 clusters</b><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab4-Image%20Classification/Documentation/kmeans900.png" width=650/><br>
<b>Bag Of Words</b><br>
These values are passed to the histogram functions which generate the bag of words.<br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab4-Image%20Classification/Documentation/histogram.png" width=650/><br>
The function calculates the histograms which is passed to the randome forest function<br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab4-Image%20Classification/Documentation/histogramfunc.png" width=650/><br>
<b>Decison Trees & Random Forests</b><br>
Decision tree learning uses a decision tree as a predictive model which maps observationsT about an item (represented in the branches) to conclusions about the item's target value (represented in the leaves). It is one of the predictive modelling approaches used in statistics, data mining and machine learning. Tree models where the target variable can take a finite set of values are called classification trees; in these tree structures, leaves represent class labels and branches represent conjunctions of features that lead to those class labels. Decision trees where the target variable can take continuous values (typically real numbers) are called regression trees.<br>
The histogram values are passed to the decision tree with corresponding depth and the confusion matrix are created.<br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab4-Image%20Classification/Documentation/random0.png" width=650/><br>
Then the corresponding function is called and the values are generated.<br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab4-Image%20Classification/Documentation/random1.png" width=650/><br<br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab4-Image%20Classification/Documentation/random2.png" width=650/><br>
After all the functions are called the values are stored in seperate folders.<br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab4-Image%20Classification/Documentation/model.png" width=650/><br>
<b>Training</b><br>
Then the training data set is passed to the functions to calculate the accuracy<br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab4-Image%20Classification/Documentation/test1.png" width=650/><br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab4-Image%20Classification/Documentation/test2.png" width=650/><br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab4-Image%20Classification/Documentation/test3.png" width=650/><br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab4-Image%20Classification/Documentation/test4.png" width=650/><br><br>
These are passed to test function to classify and calculate confusion matrix.<br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab4-Image%20Classification/Documentation/testcase.png" width=650/><br>
<b>ConfusionMatrix</b><br>
A confusion matrix is a table that is often used to describe the performance of a classification model (or "classifier") on a set of test data for which the true values are known. The confusion matrix itself is relatively simple to understand, but the related terminology can be confusing.<br>
Confusion matrix is calculated for different cluster sizr.<br>
<b>Confusion Matrix for 100 clusters</b><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab4-Image%20Classification/Documentation/kmeans100output.png" width=650/><br>
Lets check the confusion mateix for 900 clusters.<br>
<b>Confusion Matrix for 900 clusters</b>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab4-Image%20Classification/Documentation/kmeans900.png" width=650/><br>
<b>Confusion Matrix for 300 clusters(Maximum Performance)</b><br>
For the cluster size 300 we have achieved maximum performance.<br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab4-Image%20Classification/Documentation/kmeans300output.png" width=650/>














