# **1. Introduction**

##  **I.** Purpose of the system

* The purpose of this website is, users to learn Phyton language programming and test/improve their knowledge of Pyhton language programming.
##  **II.** Design goals

* The website should be able to handle large number of users at the same time.Unexpected crashes ans interruptions in website will make users discorage for learning  and coming into the website.
* The informations,scores of users and attributes of the website should be keep tracked and stored all the time and not be lost.These datas will not be available to all users and only required user will be able to access to their attributes.
* The response time should not be slowed down as number of users using the website increases.Incase of the system slowing down,the system should be able to use other server devices to increase performance.

 Unwatch 
3 
 Star 
0 
 Fork 
3 

BeraERKAYA/ceng396-software-engineering 
 Code 
 Issues 2 
 Pull requests 0 
 Projects 1 
 Wiki 
 Insights 
Iteration 3: RAD document and First Implementation
Edit
New Page
denizyildizz edited this page just now · 27 revisions 
1. Introduction 
I. Purpose of the system
The purpose of this website is, users to learn Phyton language programming and test/improve their knowledge of Pyhton language programming.
II. Scope of the system
This website is developed to make people learn Phyton language step by step(level by level) and test their knowledge at the end of every level.
III. Objectives and success criteria of the project
We provide a framework website that the user can see:
Their own information(username,their total and level scores collected by solving questions.).
Questions pages that shows each question and their answers
Lesson pages that gives lectures about Pyhton language programming .
The outcome of the website,design and efficiency will be checked and measured every week,and every time it is updated.The new updates will be discussed by every project member.
IV. Definitions, acronyms, and abbreviations
Important terms and concepts are listed here.
Sign Up
User registers a system. In the meantime, two step verification is used.
Log In
User logs in to the application.
Main Page
Shows Log In and Sign Up. Just for displaying recipes
V. References
http://docwiki.embarcadero.com/RADStudio/Rio/en/Help_on_Help#Developer_Support_Services_and_Web_Site
http://docwiki.embarcadero.com/RADStudio/Rio/en/Finding_information_(IDE_Tutorial)#Web-based_Product_Information
VI. Overview
2. Current System 
This is a simple website used ASP.NET and C# framework,SQL Databases and HTML,CSS,JAVASCRIPT webdesign programmes. We aim to use more visuallity to the website to make it look more enjoyable and fun for the users.
3. Proposed System 
I. Overview
II. Functional requirements
The Questions: will show the questions on the server,take answer from user,get true answer from database,compare two answers(by comminicating to score object) and show/assign the score to the user. The Scores: should calculate scores according to the answer user gave and true answer from database. The Levels: should be able to show the user lectures and quizzes.
III. Non functional requirements
Users should be able to logout of the system anytime they want.The last level users were in before they left will be stored in database,so that the next time users login they can continue from the level they were in.The users will be able to logout while answering questions and continue were they were before they left.When users take quizzes,if they dont click register button the answers wont be saved. We will use ASP.NET frameworkand C#,HTML,CSS,JAVASCRIPT and Visual Studio framework. All the infomation of the user will be saved in database and will be available to only that user.
    ### a. Usability 
Every user should be able to have different pages and ID's based on their email address or user name.
In every level system should provide a quiz questions and the questions selected from question pool.
System will provide status messages to help user.
User should be able to see their score.
    ### b. Reliability 
Components of the project code will be tested alongside the implementation phase to ensure that they are functional.
The website will be tested with different user to ensure it is working.
    ### c. Performance 
Register users current level and taken courses and their grade will save in the database.
The website should be tidy to be understandable to users.
    ### d. Supportability 
The application must be run on web application.
    ### e. Implementation 
Project will be implemented in C#, using asp.net and MSsql database.
    ### f. Interface
*We will use CSS and HTML5 for designing master page.
    ### g. Packaging 
Application packaging is a process of binding the relevant files and components to build a customized application for a customer.
    ### h. Legal 
The project will be active after taking the copyright

##  **III.** Definitions, acronyms, and abbreviations

* Important terms and concepts are listed here.
     ### **a)** Sign Up
     * User registers a system. In the meantime, two step verification is used.
     ### **b)** Log In
     * User logs in to the application.
     ### **c)** Main Page
     * Shows Log In and Sign Up. Just for displaying recipes
##  **IV.** References

http://docwiki.embarcadero.com/RADStudio/Rio/en/Help_on_Help#Developer_Support_Services_and_Web_Site
http://docwiki.embarcadero.com/RADStudio/Rio/en/Finding_information_(IDE_Tutorial)#Web-based_Product_Information
##  **V.** Overview
* This website helpful for education. It provide online courses level by level and in each level provide quizes with multiple quesitons. User can see their taken courses and current status with their grades.
# **2. Current Software Architecture**

* This is a simple website used ASP.NET and C# framework,SQL Databases and HTML,CSS,JAVASCRIPT webdesign programmes. We aim to use more visuallity to the website to make it look more enjoyable and fun for the users.

# **3. Proposed Software Architecture**


* **I.** Overview
* This website helpful for education. It provide online courses level by level and in each level provide quizes with multiple quesitons. User can see their taken courses and current status with their grades.
* **II.** Subsystem decomposition

![20190420_213352](https://user-images.githubusercontent.com/40786928/56461127-3c659a00-63b6-11e9-83e8-e5d0ab63f295.jpg)


* **III.** Hardware/software mapping


![20190420_213448](https://user-images.githubusercontent.com/40786928/56461146-89e20700-63b6-11e9-8338-d936dedb1b84.jpg)


* **IV.** Persistent data management
To manage data we will use MSsql which is database management system. We store users data in database. This provide security and consistency to our system.

* **V.** Access control and security
With using database system data of the user only accesable from admin. Users can only see to their grades, taken courses, current status(course currently taking), and change in their personal info from their page.
* **VI.** Global software control

* **VII.** Boundary conditions 
One of the main proposals of Boundary Conditions is to descibe how the whole system can be started. At First , just database and server mechanism should run because , that is the first thing to do from user. And if the user can click login  Button , website should run . If the website run before user  login , it would be a problem for speed of the system and user can not access  to quizzes.
# **4. Subsystem Services**

## Glossary
* **abstraction:** The classification of phenomena into concepts. See also modeling.
* **actor:** External entity that needs to exchange information with the system. An actor can represent either a user role or another system.
* **bug:** See fault.
* **end user:** A role of the people who will use the delivered system.
* **exit condition:** A condition that are satisfied after the completion of a use case.
