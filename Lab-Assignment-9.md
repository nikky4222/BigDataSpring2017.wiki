<p align="center"><b><u>Big Data Assignment 9</u></b></p><hr>
<b>Student id:</b>16231555<br>
<b>Class id:</b>18<br>
<b>Name:</b>Lakshmi Nikitha Kona<br><hr>
<b><u>Task 1</u></b><br>
Write a TensorFlow program for the following Task.<br> <b>a.</b>Implement a CNN model for image classification for the datasets that you consider relevant to your project.<br><b> b.</b>Report accuracy and time to build the CNN model.<br> <b>c.</b>Visualizations (Tensor Board): training, loss, weights etc.<hr>
<b><u>DataSet</u></b><br>Used a sub-set of CIFAR-10(10000 images)  
The CIFAR-10 dataset consists of 60000 32x32 colour images in 10 classes, with 6000 images per class. There are 50000 training images and 10000 test images. 
The dataset is divided into five training batches and one test batch, each with 10000 images. The test batch contains exactly 1000 randomly-selected images from each class. The training batches contain the remaining images in random order, but some training batches may contain more images from one class than another. Between them, the training batches contain exactly 5000 images from each class.<br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab-9-Convolution%20Neural%20Network/Documentation/cifar-10.png" width=450/><br>
<b><u>Program For CNN</u></b><br>
Convolutional Neural Networks are very similar to ordinary Neural Networks from the previous chapter: they are made up of neurons that have learnable weights and biases. Each neuron receives some inputs, performs a dot product and optionally follows it with a non-linearity. The whole network still expresses a single differentiable score function: from the raw image pixels on one end to class scores at the other. And they still have a loss function (e.g. SVM/Softmax) on the last (fully-connected) layer and all the tips/tricks we developed for learning regular Neural Networks still apply.
So what does change? ConvNet architectures make the explicit assumption that the inputs are images, which allows us to encode certain properties into the architecture. These then make the forward function more efficient to implement and vastly reduce the amount of parameters in the network.<br><br>
<b><u>Accuracy & Execution</u></b><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab-9-Convolution%20Neural%20Network/Documentation/9.PNG" width=650/><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab-9-Convolution%20Neural%20Network/Documentation/10.PNG" width=650/><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab-9-Convolution%20Neural%20Network/Documentation/11.PNG" width=650/><br>
<b><u>Graph</u></b><br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab-9-Convolution%20Neural%20Network/Documentation/9.PNG" width=650/><br>
<b><u> Other Graph</u></b><br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab-9-Convolution%20Neural%20Network/Documentation/10.PNG" width=650/><br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab-9-Convolution%20Neural%20Network/Documentation/11.PNG" width=650/><br><br>





