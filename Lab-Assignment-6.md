<p align="center"><b><u>Big Data Assignment 5</u></b></p><hr>
<b>Student id:</b>16231555<br>
<b>Class id:</b>18<br>
<b>Name:</b>Lakshmi Nikitha Kona<br><hr>
## <b><u>Task 1</u></b><br>
Create   your   own   dataset   for   Image   Classification/Object   Detection   Problem.   Handle   fuzzy classification/object  detection  task  using  at  least  two  classification  algorithms  (e.g.,  Decision  Tree, Random Forest, Naïve Bayes). Report the accuracy and confusion matrix obtained.<hr>
## <b><u>What s Fuzzy Logic?</u></b><br>

Fuzzy logic is a mathematical methodology (and a philosophical ideology) that is similar in construct to boolean algebra and similar in appearance to probability, but more general than both in fundamental ideas. This generality is the freedom for truth variables to hold any value between 0 and 1 (inclusive), and fuzzy logic proponents claim this generality allows greater flexibility, freedom, accuracy and compactness when representing real world situations. All the usual properties of boolean algebra can be extended to fuzzy logic, and probability's degree of belief in a boolean variable becomes a fuzzy variable's degree of truth.

Fuzzy logic has had a great deal of success where it has been applied in the real world, and is often touted as a means of making machines smarter. However, for the most part, fuzzy logic has actually been used in control systems as a way of providing more human-like behaviour. For example, many household appliances (notably white goods such as washing machines and refrigerators) now contain fuzzy control systems that allow the machine to adjust to the specific circumstances currently presented to it, with some even learning patterns of usage. While this does improve the machines and their behaviour, it isn't really an advance in the areas of general intelligence on arbitrary domains and machine learning. Only (relatively) recently is the area of fuzzy machine learning being developed, with the most popular approach being fuzzy neural networks (often abbreviated to simply neuro-fuzzy) to allow machine intelligences to learn from arbitrary empirical data and experiences.<br>
## <b><u>Data Set From Video</u></b><br>
A dataset with three images is taken from the given video nd the features are extracted from it.The below screenshot shows the dataset images.The images that are selected from the images are taken he features are extracted from it<br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab6-Fuzzy%20Logic%20And%20Android%20Image%20Classification/Documentation/inputfile.PNG" width=650/><br>
## <b><u>Object Feature Extraction</u></b><br>
The three images from the videos are sent to object feature detection from Openimaj and the features are detected from it.<br>
## <b><u>Openimaj</u></b><br>
OpenIMAJ is an award-winning set of libraries and tools for multimedia content analysis and content generation. OpenIMAJ is very broad and contains everything from state-of-the-art computer vision (e.g. SIFT descriptors, salient region detection, face detection, etc.) and advanced data clustering, through to software that performs analysis on the content, layout and structure of webpages.<br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab6-Fuzzy%20Logic%20And%20Android%20Image%20Classification/Documentation/output.PNG" width="450"/><br>
## <b><u>Object Detection</u></b><br>
Next the video is taken as an input and the features from the video are checked with the features of the features extracted from the screenshots and the data are stored in the features text file.<br>
when the program is run the below screesnshot is shown.<br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab6-Fuzzy%20Logic%20And%20Android%20Image%20Classification/Documentation/Feature%20Console.PNG" width="650"/><br>
After the progrm is executed the fetures are extracted and displyed.<br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab6-Fuzzy%20Logic%20And%20Android%20Image%20Classification/Documentation/featureextract.PNG" width="250"/>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab6-Fuzzy%20Logic%20And%20Android%20Image%20Classification/Documentation/featureextract2.PNG" width="250"><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab6-Fuzzy%20Logic%20And%20Android%20Image%20Classification/Documentation/featureextract3.PNG" width="250" hspace=10/><br>
## <b><u>Object Detection Output</u></b><br>
The output specifies a box around the image.<br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab6-Fuzzy%20Logic%20And%20Android%20Image%20Classification/Documentation/box1.PNG" width="250"/>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab6-Fuzzy%20Logic%20And%20Android%20Image%20Classification/Documentation/box4.PNG" width="250" hspace=10/><br>
The box is diaplayed around the image.Hence the desired output is obtained.<br>
## <b><u>Decision Tree generations</u></b><br>
These features and the test featuretext data is sent to the decision tree and Random tree to create a confusion matrix
and accuracy is checked  and based on the accuracy the weights can be adjusted to get the required output.<br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab6-Fuzzy%20Logic%20And%20Android%20Image%20Classification/Documentation/dt1.png" width="650"/><br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab6-Fuzzy%20Logic%20And%20Android%20Image%20Classification/Documentation/dt2.png" width="650"/><br><br>
## <b><u>Random Tree generations</u></b><br>
Hence the output is sent to the random tree and the accurcy is generated.<br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab6-Fuzzy%20Logic%20And%20Android%20Image%20Classification/Documentation/rf1.png" width=650/><br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab6-Fuzzy%20Logic%20And%20Android%20Image%20Classification/Documentation/rf2.png" width=650/><br><br>
The box is displayed around the image.Hence the desired output is obtained.<br>
## <b><u>Task 2</u></b><br>
Write an Android application<br> <b>1)</b>Image classification (fuzzy) and object detection through the Spark API<br>  <b>2)</b>Image classification/object detection using Clarifei API.<hr>
The image classification is done by developing an android app and the server is run at the backend.After the predict button is clicked the server is called and the output is displayed on the console.<br><br>
## <b><u>Image Prediction</u></b><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab6-Fuzzy%20Logic%20And%20Android%20Image%20Classification/Documentation/sun.PNG" width="250"/>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab6-Fuzzy%20Logic%20And%20Android%20Image%20Classification/Documentation/elephant.PNG" width="250" hspace=20/><br>
Hence once the predict button is pressed the output is displayed.<br>
## <b><u>Android Application with Clarifai And Spark</u></b><br>
An Android app is developed where the user can select an image and the corresponding objects with the score are displayed
below.A spark server is run at the back end.<br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab6-Fuzzy%20Logic%20And%20Android%20Image%20Classification/Documentation/Upload1.png" width="250" />
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab6-Fuzzy%20Logic%20And%20Android%20Image%20Classification/Documentation/Select%20pic.png" width="250"  hspace=20/><br>
The images are predicted in the below screenshot.<br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab6-Fuzzy%20Logic%20And%20Android%20Image%20Classification/Documentation/Math.png" width="250" />
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab6-Fuzzy%20Logic%20And%20Android%20Image%20Classification/Documentation/Panda%201.png" width="250"  hspace=20/><br>















