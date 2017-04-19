<p align="center"><b><u>Big Data Assignment 11</u></b></p><hr>
<b>Student id:</b>16231555<br>
<b>Class id:</b>18<br>
<b>Name:</b>Lakshmi Nikitha Kona<br><hr>
<b><u>Task 1</u></b><br>
Write a TensorFlow program for the following Task.<br><b> a.</b>Generate captions for your own dataset that is not covered in class tutorial using the model provided<br>.<b>b.</b>Generate 4 captions for each image.<hr><br><br>
<b><u>Show And Tell Model</u></b><br>

The Show and Tell model is an example of an encoder-decoder neural network. It works by first "encoding" an image into a fixed-length vector representation, and then "decoding" the representation into a natural language description.

The image encoder is a deep convolutional neural network. This type of network is widely used for image tasks and is currently state-of-the-art for object recognition and detection. Our particular choice of network is the Inception v3 image recognition model pretrained on the ILSVRC-2012-CLS image classification dataset.

The decoder is a long short-term memory (LSTM) network. This type of network is commonly used for sequence modeling tasks such as language modeling and machine translation. In the Show and Tell model, the LSTM network is trained as a language model conditioned on the image encoding.

Words in the captions are represented with an embedding model. Each word in the vocabulary is associated with a fixed-length vector representation that is learned during training.<br>
<i>Below are the pictures and the corresponding captions achieved from the show & tell model.</i><br>
<b><u>Image1</u></b><br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab-11-LSTM/Documentation/18035646_1134457196677478_471090319_n.jpg" width=450 height=450/><br>
<b><u>Captions</u></b><br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab-11-LSTM/Documentation/18042840_1134455420010989_4046626_o.png" />
<b><u>Image2</u></b><br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab-11-LSTM/Documentation/18034950_1134457170010814_1321459008_n.jpg" width=450 height=450/><br>
<b><u>Captions</u></b><br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab-11-LSTM/Documentation/18042840_1134455420010989_4046626_o.png" />
<b><u>Image3</u></b><br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab-11-LSTM/Documentation/18008990_1134457176677480_1649543105_n.jpg" width=450 height=450/><br>
<b><u>Captions</u></b><br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab-11-LSTM/Documentation/18042840_1134455420010989_4046626_o.png" /><br>
<b><u>Task 2</u></b><br>
Web based Q and A<br><b>a.</b>Develop a web based question and answering system similar to that covered in class<br> <b>b.</b>Develop Q & A that is related to your project.<br><br>
<b><u>Installed on Heroku</u></b><br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab-11-LSTM/Documentation/2.1.PNG" width=450  /><br>
<b><u>Question & Answer</u></b><br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab-11-LSTM/Documentation/2.2.PNG" width=450 /><br>
<b><u>Web Simulator</u></b><br><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab-11-LSTM/Documentation/2.3.PNG" width=450 /><br>
<b>Tried Implementing Q & A based on the code given in the class but couldnt retrieve results</b><br>



