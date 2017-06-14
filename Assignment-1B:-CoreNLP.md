<BODY>
<H1 ALIGN="CENTER">CoreNLP and Question Answering System</H1>
<p style="font-size: 30px"><b>Class Id:</b> 1<br/><b>Student Id:</b> 16234180<br/><b>Student Name:</b> Moulika Chadalavada</p>
<hr/>
<h3><b><u>Objective</u></b></h3>

In this assignment the below main tasks are performed using various tools

1. Generating the NLP tasks for the sentences manually
2. Creating a NLP project for tasks using CoreNLP
3. Creating a simple question answering system on the dataset

<h3><b><u>Software/Tools Used</u></b></h3>

Java,IntelliJ,Scala

<h3><b><u>Generating the NLP tasks for the given sentences manually</u></b></h3>

<b>1. The dog saw John in the park</b>

<img src="https://github.com/cmoulika009/CS5560_Knowledge_Discov_Mgmt_Assignments/blob/master/Tutorial-1-IntelliJ%2CPyCharm%2CGitHub%2CZenHub-CoreNLP/Tutorial-1B-CoreNLP/Documentation/Images/1.JPG">

<b>2. The little bear saw the fine fat trout in the rocky brook.</b>

<img src="https://github.com/cmoulika009/CS5560_Knowledge_Discov_Mgmt_Assignments/blob/master/Tutorial-1-IntelliJ%2CPyCharm%2CGitHub%2CZenHub-CoreNLP/Tutorial-1B-CoreNLP/Documentation/Images/2.JPG">


<h3><b><u>Creating a NLP project for tasks using CoreNLP</u></b></h3>

The input selected is dataset of BBC News on Bloggers (<a href="http://mlg.ucd.ie/datasets/bbc.html">http://mlg.ucd.ie/datasets/bbc.html</a>). On this data set the NLP tasks POS,NER,Co-reference Resolution System,Sentiment Analysis is performed as shown below. Initially the dataset is read and further processing is performed for POS,NER,Co-reference and sentiment analysis.

<div align="center">
<p><b><u>Read data from DataSet and Process NLP</u></b></p></div>
<img src="https://github.com/cmoulika009/CS5560_Knowledge_Discov_Mgmt_Assignments/blob/master/Tutorial-1-IntelliJ%2CPyCharm%2CGitHub%2CZenHub-CoreNLP/Tutorial-1B-CoreNLP/Documentation/Images/Dataset-3.JPG"><br/><br/>

<b><u>Source Code:</u></b> <br/><br/>
<b>1.POS,NER,Corefrence:</b> https://github.com/cmoulika009/CS5560_Knowledge_Discov_Mgmt_Assignments/tree/master/Tutorial-1-IntelliJ%2CPyCharm%2CGitHub%2CZenHub-CoreNLP/Tutorial-1B-CoreNLP/Source/CoreNLPDataset<br/><br/>
<b>2.Sentiment Analysis:</b> https://github.com/cmoulika009/CS5560_Knowledge_Discov_Mgmt_Assignments/tree/master/Tutorial-1-IntelliJ%2CPyCharm%2CGitHub%2CZenHub-CoreNLP/Tutorial-1B-CoreNLP/Source/SentimentAnalysisCoreNLP

<div align="center">
<p><b><u>NLP Tasks: POS,NER,Co-reference,Sentiment</u></b></p></div>
<img src="https://github.com/cmoulika009/CS5560_Knowledge_Discov_Mgmt_Assignments/blob/master/Tutorial-1-IntelliJ%2CPyCharm%2CGitHub%2CZenHub-CoreNLP/Tutorial-1B-CoreNLP/Documentation/Images/Dataset-1.JPG">

<img src="https://github.com/cmoulika009/CS5560_Knowledge_Discov_Mgmt_Assignments/blob/master/Tutorial-1-IntelliJ%2CPyCharm%2CGitHub%2CZenHub-CoreNLP/Tutorial-1B-CoreNLP/Documentation/Images/Dataset-2.JPG">

<h3><b><u>Creating a simple question answering system</u></b></h3>

The basic question answering system involves designing question type, processing dataset, data storage format. As part of this task find the dataset is read and processed to NER (Named Entity Recognizer) using CoreNLP as shown below.

<img src="https://github.com/cmoulika009/CS5560_Knowledge_Discov_Mgmt_Assignments/blob/master/Tutorial-1-IntelliJ%2CPyCharm%2CGitHub%2CZenHub-CoreNLP/Tutorial-1B-CoreNLP/Documentation/Images/QA-1.JPG">

Further type of entities are recognized such as Person, Organization, Location etc. Further based on processed data the user can enter question and respective answer is displayed.

<img src="https://github.com/cmoulika009/CS5560_Knowledge_Discov_Mgmt_Assignments/blob/master/Tutorial-1-IntelliJ%2CPyCharm%2CGitHub%2CZenHub-CoreNLP/Tutorial-1B-CoreNLP/Documentation/Images/QA-2.JPG">

<img src="https://github.com/cmoulika009/CS5560_Knowledge_Discov_Mgmt_Assignments/blob/master/Tutorial-1-IntelliJ%2CPyCharm%2CGitHub%2CZenHub-CoreNLP/Tutorial-1B-CoreNLP/Documentation/Images/QA-3.JPG">

<b><u>Source Code:</u></b> https://github.com/cmoulika009/CS5560_Knowledge_Discov_Mgmt_Assignments/tree/master/Tutorial-1-IntelliJ%2CPyCharm%2CGitHub%2CZenHub-CoreNLP/Tutorial-1B-CoreNLP/Source/QuestionAnsweringSystem

<h3><b><u>References</u></b></h3>
<a href="https://umkc.app.box.com/s/79ird8icguslcijjbz6weh5g8ngqhwqp">https://umkc.app.box.com/s/79ird8icguslcijjbz6weh5g8ngqhwqp</a>