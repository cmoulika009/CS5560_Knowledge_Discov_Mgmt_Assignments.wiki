<BODY>
<H1 ALIGN="CENTER">GITHUB PROJECT MANAGEMENT & BUILD TOOLS</H1>
<p style="font-size: 30px"><b>Class Id:</b> 1<br/><b>Student Id:</b> 16234180<br/><b>Student Name:</b> Moulika Chadalavada</p>
<hr/>
<h3><b><u>Objective</u></b></h3>

In this assignment the below main tasks are performed using various tools

1. Create a Scala project
2. Create a Python project
3. Create GitHub Account
4. Create ZenHub Tool Account

<h3><b><u>Software/Tools Used</u></b></h3>

IntelliJ, Scala, PyCharm, ZenHub, GitHub, Maven, Python

<h3><b><u>Creating Scala Project and Adding Library to SBT</u></b></h3>

Intially new Scala project with SBT is created in IntelliJ. First a simple scala program with a print statement is executed without adding library dependencies as shown below.

<img src="https://github.com/cmoulika009/CS5560_Knowledge_Discov_Mgmt_Assignments/blob/master/Tutorial-1-IntelliJ%2CPyCharm%2CGitHub%2CZenHub-CoreNLP/Tutorial-1A-ProjectManagement-BuildTools/Documentation/Images/SBT-1.jpg">

Next below Scala Logging Library dependencies are added in build.sbt. After saving build.sbt file IntelliJ will start downloading the dependencies. These downloaded libraries are visible under External libraries.

<b>libraryDependencies ++= Seq (<br/>
  "com.typesafe.scala-logging" %% "scala-logging" % "3.5.0",<br/>
  "ch.qos.logback" % "logback-classic" % "1.1.7"<br/>
)</b><br/>

<img src="https://github.com/cmoulika009/CS5560_Knowledge_Discov_Mgmt_Assignments/blob/master/Tutorial-1-IntelliJ%2CPyCharm%2CGitHub%2CZenHub-CoreNLP/Tutorial-1A-ProjectManagement-BuildTools/Documentation/Images/SBT-2.jpg">

Now we have access to Scala Logging from our application.So,library is used by adding the LazyLogging trait as shown below

<img src="https://github.com/cmoulika009/CS5560_Knowledge_Discov_Mgmt_Assignments/blob/master/Tutorial-1-IntelliJ%2CPyCharm%2CGitHub%2CZenHub-CoreNLP/Tutorial-1A-ProjectManagement-BuildTools/Documentation/Images/SBT-3.jpg">
<br/><br/>
As we see difference between print() and logger.info(), Scala Logging provides additional data points such as time followed by the function and class where the logger.info() was called

<h3><b><u>Creating Python Project and Adding Library to Python Interpreter</u></b></h3>

Initially Pycharm is installed and new Python project 'pythonLibraryUsage' is created. Then installed <b>Pillow</b> library under Python Interpreter to used this library in my project. Pillow is friendly PIL fork, PIL is the Python Imaging Library used for image manipulation.

<img src="https://github.com/cmoulika009/CS5560_Knowledge_Discov_Mgmt_Assignments/blob/master/Tutorial-1-IntelliJ%2CPyCharm%2CGitHub%2CZenHub-CoreNLP/Tutorial-1A-ProjectManagement-BuildTools/Documentation/Images/Pillow_Pkg.jpg">

<img src="https://github.com/cmoulika009/CS5560_Knowledge_Discov_Mgmt_Assignments/blob/master/Tutorial-1-IntelliJ%2CPyCharm%2CGitHub%2CZenHub-CoreNLP/Tutorial-1A-ProjectManagement-BuildTools/Documentation/Images/Pillow_Pkg1.jpg">
<br/><br/>
I used this library in my simple program which crops the image with given dimensions as shown below. 
Initially <b>import PIL.Image</b> is used to implement installed PILLOW library in code. Later based on original image dimensions <b>img.crop()</b> function is used to crop the image.
<br/><br/>
<img src="https://github.com/cmoulika009/CS5560_Knowledge_Discov_Mgmt_Assignments/blob/master/Tutorial-1-IntelliJ%2CPyCharm%2CGitHub%2CZenHub-CoreNLP/Tutorial-1A-ProjectManagement-BuildTools/Documentation/Images/Python_Prog.jpg">

<img src="https://github.com/cmoulika009/CS5560_Knowledge_Discov_Mgmt_Assignments/blob/master/Tutorial-1-IntelliJ%2CPyCharm%2CGitHub%2CZenHub-CoreNLP/Tutorial-1A-ProjectManagement-BuildTools/Documentation/Images/Python_Output.jpg">

<h3><b><u>Creating GitHub Account and Managing Repositories</u></b></h3>

Initially repository 'CS5560_Knowledge_Discov_Mgmt_Assignments' is created in remote GitHub and cloned it to local machine.

<img src="https://github.com/cmoulika009/CS5560_Knowledge_Discov_Mgmt_Assignments/blob/master/Tutorial-1-IntelliJ%2CPyCharm%2CGitHub%2CZenHub-CoreNLP/Tutorial-1A-ProjectManagement-BuildTools/Documentation/Images/New%20Repository.JPG">
<br/><br/>
<img src="https://github.com/cmoulika009/CS5560_Knowledge_Discov_Mgmt_Assignments/blob/master/Tutorial-1-IntelliJ%2CPyCharm%2CGitHub%2CZenHub-CoreNLP/Tutorial-1A-ProjectManagement-BuildTools/Documentation/Images/Clone%20Local.JPG">

Once the repository is created and cloned to local successfully, the developed Scala and Python code is moved from local to remote repository as shown below

<img src="https://github.com/cmoulika009/CS5560_Knowledge_Discov_Mgmt_Assignments/blob/master/Tutorial-1-IntelliJ%2CPyCharm%2CGitHub%2CZenHub-CoreNLP/Tutorial-1A-ProjectManagement-BuildTools/Documentation/Images/Commit%20Code.jpg">
<br/><br/>
Once the code is committed to remote repository the project is displayed in GitHub in below link
<br/><br/>
<a href="https://github.com/cmoulika009/CS5560_Knowledge_Discov_Mgmt_Assignments/tree/master/Tutorial-1-IntelliJ%2CPyCharm%2CGitHub%2CZenHub-CoreNLP/Tutorial-1A-ProjectManagement-BuildTools/Source">https://github.com/cmoulika009/CS5560_Knowledge_Discov_Mgmt_Assignments/tree/master/Tutorial-1-IntelliJ%2CPyCharm%2CGitHub%2CZenHub-CoreNLP/Tutorial-1A-ProjectManagement-BuildTools/Source</a><br/>

<h3><b><u>Creating and Using ZenHub Tool</u></b></h3>

Once the ZenHub is integrated, in GitHub we can create board,milestones,iterations etc. Initially new board is created under our repository which looks as shown below. Here we can further add issues under milestones and change the issue progress.

<img src="https://github.com/cmoulika009/CS5560_Knowledge_Discov_Mgmt_Assignments/blob/master/Tutorial-1-IntelliJ%2CPyCharm%2CGitHub%2CZenHub-CoreNLP/Tutorial-1A-ProjectManagement-BuildTools/Documentation/Images/KDM%20New%20Board.JPG">

Next 3 milestones Iteration 1,Iteration 2,Iteration 3 are created. Each milestone is created with start date, end date and description

<img src="https://github.com/cmoulika009/CS5560_Knowledge_Discov_Mgmt_Assignments/blob/master/Tutorial-1-IntelliJ%2CPyCharm%2CGitHub%2CZenHub-CoreNLP/Tutorial-1A-ProjectManagement-BuildTools/Documentation/Images/Milestones.jpg">

Under each milestone 5 tasks are created, each task is assigned to its respective pipelines such as New Issue, Icebox, Backlog, In-Progress, Review, Done and Closed. Also each task is given a Story Point i.e. an estimate which is used measure the effort required to implement tasks.
<div align="center">
<p><b><u>Iteration-1 Issues</u></b></p></div>
<img src="https://github.com/cmoulika009/CS5560_Knowledge_Discov_Mgmt_Assignments/blob/master/Tutorial-1-IntelliJ%2CPyCharm%2CGitHub%2CZenHub-CoreNLP/Tutorial-1A-ProjectManagement-BuildTools/Documentation/Images/Iteration-1-Issues.JPG">
<br/><br/>
<div align="center">
<p><b><u>Iteration-2 Issues</u></b></p></div>
<img src="https://github.com/cmoulika009/CS5560_Knowledge_Discov_Mgmt_Assignments/blob/master/Tutorial-1-IntelliJ%2CPyCharm%2CGitHub%2CZenHub-CoreNLP/Tutorial-1A-ProjectManagement-BuildTools/Documentation/Images/Iteration-2-Issues.JPG">
<br/><br/>
<div align="center">
<p><b><u>Iteration-3 Issues</u></b></p></div>
<img src="https://github.com/cmoulika009/CS5560_Knowledge_Discov_Mgmt_Assignments/blob/master/Tutorial-1-IntelliJ%2CPyCharm%2CGitHub%2CZenHub-CoreNLP/Tutorial-1A-ProjectManagement-BuildTools/Documentation/Images/Iteration-3-Issues.JPG">
<br/><br/>
For each iteration analysis graph is generated based on give parameters and issues.

<div align="center">
<p><b><u>Iteration-1 Burndown Chart</u></b></p></div>
<img src="https://github.com/cmoulika009/CS5560_Knowledge_Discov_Mgmt_Assignments/blob/master/Tutorial-1-IntelliJ%2CPyCharm%2CGitHub%2CZenHub-CoreNLP/Tutorial-1A-ProjectManagement-BuildTools/Documentation/Images/Iteration-1-Chart.JPG">
<br/><br/>
<div align="center">
<p><b><u>Iteration-2 Burndown Chart</u></b></p></div>
<img src="https://github.com/cmoulika009/CS5560_Knowledge_Discov_Mgmt_Assignments/blob/master/Tutorial-1-IntelliJ%2CPyCharm%2CGitHub%2CZenHub-CoreNLP/Tutorial-1A-ProjectManagement-BuildTools/Documentation/Images/Iteration-2-Chart.JPG">
<br/><br/>
<div align="center">
<p><b><u>Iteration-3 Burndown Chart</u></b></p></div>
<img src="https://github.com/cmoulika009/CS5560_Knowledge_Discov_Mgmt_Assignments/blob/master/Tutorial-1-IntelliJ%2CPyCharm%2CGitHub%2CZenHub-CoreNLP/Tutorial-1A-ProjectManagement-BuildTools/Documentation/Images/Iteration-3-Chart.JPG">

<h3><b><u>References</u></b></h3>

<a href="https://umkc.app.box.com/s/90c0bbpo3jfnwonrtu45q7b313pn58c3">https://umkc.app.box.com/s/90c0bbpo3jfnwonrtu45q7b313pn58c3</a>

<a href="https://github.com/typesafehub/scala-logging">https://github.com/typesafehub/scala-logging</a>