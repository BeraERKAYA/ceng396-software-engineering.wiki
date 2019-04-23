## **1. Introduction**

###  **I.** Purpose of the system

The purpose of this website is, users to learn Phyton language programming and test/improve their knowledge of Pyhton language programming.
###   **II.** Scope of the system

This website is developed to make people learn Phyton language step by step(level by level) and test their knowledge at the end of every level.
###   **III.** Objectives and success criteria of the project

We provide a framework website that the user can see:
* Their own information(username,their total and level scores collected by solving questions.).
* Questions pages that shows each question and their answers
* Lesson pages that gives lectures about Pyhton language programming .

The outcome of the website,design and efficiency will be checked and measured every week,and every time it is updated.The new updates will be discussed by every project member.
###   **IV.** Definitions, acronyms, and abbreviations
Important terms and concepts are listed here.
### Sign Up
User registers a system. In the meantime, two step verification is used.
### Log In
User logs in to the application.
### Main Page
Shows Log In and Sign Up. Just for displaying recipes
###   **V.** References
http://docwiki.embarcadero.com/RADStudio/Rio/en/Help_on_Help#Developer_Support_Services_and_Web_Site

http://docwiki.embarcadero.com/RADStudio/Rio/en/Finding_information_(IDE_Tutorial)#Web-based_Product_Information
###   **VI.** Overview


## **2. Current System**

This is a simple website used ASP.NET and C# framework,SQL Databases and HTML,CSS,JAVASCRIPT webdesign programmes.
We aim to use more visuallity to the website to make it look more enjoyable and fun for the users.


## **3. Proposed System**


###   **I.** Overview
###   **II.** Functional requirements
The Questions: will show the questions on the server,take answer from user,get true answer from database,compare two answers(by comminicating to score object) and show/assign the score to the user.
The Scores: should calculate scores according to the answer user gave and true answer from database.
The Levels: should be able to show the user lectures and quizzes. 
###   **III.** Non functional requirements
 Users should be able to logout of the system anytime they want.The last level users were in before they left will be stored in database,so that the next time users login they can continue from the level they were in.The users will be able to logout while answering questions and continue were they were before they left.When users take quizzes,if they dont click register button the answers wont be saved.
We will use ASP.NET frameworkand C#,HTML,CSS,JAVASCRIPT and Visual Studio framework.
All the infomation of the user will be saved in database and will be available to only that user.
 ###   **a.** **Usability**
* Every user should be able to have different pages and ID's based on their email address or user name.
* In every level system should provide a quiz questions and the questions selected from question pool.
* System will provide status messages to help user.
* User should be able to see their score.
 
###    **b.** **Reliability**
* Components of the project code will be tested alongside the implementation phase to ensure that they are functional.
* The website will be tested with different user to ensure it is working.
###    **c.** **Performance**
* Register users current level and taken courses and their grade will save in the database.
* The website should be tidy to be understandable to users.
###    **d.** **Supportability**
* The application must be run on web application.
###    **e.** **Implementation**
* Project will be implemented in C#, using asp.net and MSsql database.
###    **f.** Interface
*We will use CSS and HTML5 for designing master page.
###    **g.** **Packaging**
* Application packaging is a process of binding the relevant files and components to build a customized application for a customer.
###    **h.** **Legal**
* The project will be active after taking the copyright
###   **IV.** System models
   **a.** **Scenarios**

![scenerio1-page-001](https://user-images.githubusercontent.com/40786928/55674810-1c1be280-58c2-11e9-9b83-4a27bc310d7f.jpg)
![Untitled Diagram drawio_1](https://user-images.githubusercontent.com/40786928/55169416-cccd0800-5185-11e9-8b61-9f8343cbd9d1.jpg)

  * **c.** **Object model**

![Object drawio-1](https://user-images.githubusercontent.com/40786928/55674678-55535300-58c0-11e9-862e-e267b82083e3.jpg)
   **d.** **Dynamic model**

Sequence Diagram:


![Sequence jpg-1](https://user-images.githubusercontent.com/40786928/55675574-753d4380-58cd-11e9-91ed-4ea41c716dcf.jpg)

   **e.** **User interface—navigational paths and screen mock-ups**
![-](https://s16.directupload.net/images/190421/uirjxkbc.jpg "Log in")
![-](https://s16.directupload.net/images/190421/whi37rxv.jpg "Verify Password")
![-](https://s16.directupload.net/images/190421/jfqd37ly.jpg "Starting Lecture")
![-](https://s16.directupload.net/images/190421/44rhuplz.jpg "Starting Quiz")
![-](https://s16.directupload.net/images/190421/pwzl8y5c.jpg "CheckBox")
![-](https://s16.directupload.net/images/190421/cstwnirq.jpg "Control of Percentage")
![-](https://s16.directupload.net/images/190421/9oseu24t.jpg "GetCertificate")

## **4. Glossary**
* **abstraction**: The classification of phenomena into concepts. See also modeling.

* **actor**: External entity that needs to exchange information with the system. An actor can represent either a user role or another system.

* **bug**: See fault.

* **end user**: A role of the people who will use the delivered system.

* **exit condition**: A condition that are satisfied after the completion of a use case.




***
