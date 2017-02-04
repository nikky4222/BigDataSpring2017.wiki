<h2 align="center">Lab Assignment 2</h><br>

<b>Question</b><br>
Write a spark program with an interesting use case using text data as the input and program should have at least Two Spark Transformations and Two Spark Actions.<br><br>
<b>Transformations & Actions</b><br>
RDDs support two types of operations: transformations, which create a new dataset from an existing one, and actions, which return a value to the driver program after running a computation on the dataset. For example, map is a transformation that passes each dataset element through a function and returns a new RDD representing the results. On the other hand, reduce is an action that aggregates all the elements of the RDD using some function and returns the final result to the driver program (although there is also a parallel reduceByKey that returns a distributed dataset).

All transformations in Spark are lazy, in that they do not compute their results right away. Instead, they just remember the transformations applied to some base dataset (e.g. a file). The transformations are only computed when an action requires a result to be returned to the driver program. This design enables Spark to run more efficiently. For example, we can realize that a dataset created through map will be used in a reduce and return only the result of the reduce to the driver, rather than the larger mapped dataset.<br><br>
<b>Spark Program</b><br>
A scala program has been written to demonstrated spark actions and transformations.<br><br>
<b>Source Code</b><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab2-Spark%20Transformation%20And%20Actions/Documentation/Screenshot%20(33).png" width="650"/>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab2-Spark%20Transformation%20And%20Actions/Documentation/Screenshot%20(34).png" width="650"/><br><br>
<b>Input1</b><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab2-Spark%20Transformation%20And%20Actions/Documentation/input.png" width="650"/><br><br>
<b>Transformations</b><br>
The input has been read and a <b>flat map</b> operation is performed to divide the input files to strings.
Then a word count has been performed using <b>map</b> and <b>reduceByKey</b> to divide the input file to (key,value) pairs.Then A sort operation is performed using <b>sortby</b> to find the most occured words.Also a <b>filter</b> operation is performed to find the number of lines that contains charachter'a'.
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab2-Spark%20Transformation%20And%20Actions/Documentation/untitled2.png" width="650"/><br><br>
<b>Output after performing a series of Transformation</b><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab2-Spark%20Transformation%20And%20Actions/Documentation/sort.png" width="650"/>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab2-Spark%20Transformation%20And%20Actions/Documentation/linehighlight.png" width="650"/><br>
Also map and flat map were used with <b>upper case</b> functions to convert the files to upper case.
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab2-Spark%20Transformation%20And%20Actions/Documentation/uppercasemap.png" width="650"/>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab2-Spark%20Transformation%20And%20Actions/Documentation/upperflatmap.png" width="650"/><br>
Also two input files are read to perform <b>Intersection</b>,<b>Union</b>,<b>Join</b> operations.<br><br>
<b>Program</b><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab2-Spark%20Transformation%20And%20Actions/Documentation/untitled4.png" width="650"/><br>
<b>Input1</b><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab2-Spark%20Transformation%20And%20Actions/Documentation/numinput1.png" width="650"/><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab2-Spark%20Transformation%20And%20Actions/Documentation/numinput2.png" width="650"/><br><br>
<b>Output</b><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab2-Spark%20Transformation%20And%20Actions/Documentation/unionhighlight.png" width="650"/>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab2-Spark%20Transformation%20And%20Actions/Documentation/intersecthiglight.png" width="650"/>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab2-Spark%20Transformation%20And%20Actions/Documentation/distincthighlight.png" width="650"/><br><br>
<b>Actions</b>
After the sorting is done the most occured word using <b>first</b>,The top 3 words using <b>take</b> and in the filter operation<b> count</b> is used,also<b> saveAsTextFile</b> is used.<br>.
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab2-Spark%20Transformation%20And%20Actions/Documentation/untitled3.png" width=650/>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab2-Spark%20Transformation%20And%20Actions/Documentation/topwords.png" width="650"/><br>
Hence 8 transformations and 4 actions have been performed.<br><br>
<b>Map Reduce Paradigm</b><br>
<img src="https://github.com/nikky4222/BigDataSpring2017/blob/master/Lab2-Spark%20Transformation%20And%20Actions/Documentation/word%20count.png" width=650/> 








