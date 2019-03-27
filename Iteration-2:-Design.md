## **Team Members:**

* Muhammed Bera ERKAYA
* Deniz YILDIZ
* Kevser SURGUVEC
* Nisan ÇANDIR


## **Table of Contents:**

* [Vision Statement](#Vision-Statement "Goto Vision Statement")
* [Feature List](#Feature-List "Goto Feature List")
* [Domain Analysis](#Domain-Analysis "Goto Domain Analysis")
* [UI Sketches](#UI-Sketches "Goto UI Sketches")
* [UML Class Diagram](#UML-Class-Diagram "Goto UML Class Diagram")
* [Functions of Class Diagram](#Functions-of-Class-Diagram "Goto Functions of Class Diagram")
* [Key Use Cases](#Key-Use-Cases "Goto Key Use Cases")
* [Architecture](#Architecture "Goto Architecture")

## **Vision Statement:**

In this projects we create a web page and maybe an application of that page that teaches freshman year students Phyton programming language level by level. The students first should login their information and register into the website. 

We store the student informations in a database. First level is the easiest level and last level is the hardest. We give lectures about the Phyton programming language and then test students after every lecture and if a student gives %70 of the answers correct from the test, the student can past to the next level. 
We store students total scores in the database also. If the student can not past the test, the student has to take the test again.
After passing the last level and the last test, we goal to give students certificate via their email adresses and send their scores. If a student logs out during a level, student can login to the site from where they left.

## **Feature List:**

* The core feature of our project is for a user to **do quiz a scale into the web site and receive a standardized score representing how well that scale was quizzed**. We'll be writing algorithms to:

  * detect what scale the user quizzed
  * determine how accurately the scale was quizzed
  * give the user feedback on what went wrong in their quizzing

* User completed after Pyhton lecture notes, the quiz will appear. **Seventy percent** of the quiz questions correctly answer by user, user could go to the next topic.
* As the user goes through the next lecture topics, quiz questions **will become harder**.
* We'll be implementing a **leaderboard** of scores for users to **see their own improvement**. Once the user has completed the course, he will obtain **the certificate** of completion.

## **Domain Analysis:**
Our website will be relevant with in the first year students to teach them Phyton programming language.
Types of users may be first year students. User should login informations (name, surname, user name, email, password) and will be register into the site. 

Users will learn Phyton programming courses according to the levels. These levels will also include lectures of Phyton programming. The lecture will become more difficult as the levels progress.

Users will start using the site from the first level.
After the user finishes the first level, a quiz will come to the user.
Quizzes will consist of 10 questions.
If the user answers at least seventy percent of the questions in the quiz correctly, user will have access to the next topic. If the user cannot answer at least seventy percent of the questions in the quiz correctly, the user will have to solve the test again.

After the user has completed the quiz, the user will be able to see how many correct answers are in the score table. Thus, user going to check own knowledge. When the user checks the wrong answers, an explanation of the questions right answers are displayed.

Our website store students’ total scores in the database.

If a student logs out during a level, student can login to the site from where they left.

After the user completes all the lecture levels, our site will send the user’s total scores and a certificate to the user's email address.

When designing our site, we use C# and .NET Framework on the backend, and we use CSS and HTML on the frontend. Our database will be kept in MySQL.


## **UI Sketches:**
![-](https://s16.directupload.net/images/190313/qg9m8f9s.jpg "Title is UI Sketches")


## **UML Class Diagram:**
![20190327_205657](https://user-images.githubusercontent.com/40786928/55100750-a6e72b00-50d3-11e9-8a18-68344585da6e.jpg)


## Functions of Class Diagram:

-->submit():puts new use's informations into the database and opens the list of levels page.

-->login()checks user's information from database.If the searched information is in the database, shows the list of levels page.

-->signup():shows the submit page

-->checklevels():checks the checkboxes from level lists if the user read the lessons.

-->checkquizzes():checks the checkboxes from the quiz list if the user took the quiz and completed it.

-->showlevels():shows the list of levels

-->showquizzes():show the list of quizzes

-->showsubjects():show the lesson subjects of that level.

-->enterquiz():shows quiz questions when clicked.

-->showquestions():shows questions on the quiz page

-->takeanswers():stores the answers user entered

-->submitanswers():stores the answers user entered to the database

-->cancel():logs out of questions page

-->showscores():shows only level scores of the user.

-->showtotalscore():shows total score

-->showuserinfo():takes user information from database and shows it into the screen

-->showmyscore():shows total score to users account

-->logout():log out of the website


## **Key Use Cases:**

### Record Scale:
1.User registration

2.User logs in

3.User accesses topics

4.User answers quiz questions

5.Website check the answer

6.User passes the next topics

7.User  finishes topics

8.User starts general quiz

9.Website checks answer

10.Website gives certificate


### Taking Tests:
1.User takes lectures

2.User starts the quiz after taking the lessons

3.Each quiz has 10 question,each question has 10 points,100 points in total

4.If user answers less then 3 questions wrong, user has to retake the test

5.If user pasts the test,user collects that test's score.(user's total score starts from 0 and scores added to total score)

### See My Results:
1.User clicks on MyAnswers tab

2.The page shows past tests user tap,the user's answers and correct answers

3.An explanation of the questions right answers are displayed
### Check My Scores:
1.User clicks on MyScores tab

2.A graph is displayed showing the users current and past scores

## **Architecture:**
### Backend:
*   C#
*  .NET
### Frontend:
*  CSS
*  HTML
### Database:
*  MySQL

