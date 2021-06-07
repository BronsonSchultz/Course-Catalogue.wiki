# Define the domain model
*Use UML Class Diagram notation*  

[Domain Model png](https://git.cs.usask.ca/tmg935/370project/blob/master/DomainModel.png)  
[UML Chart link just in case](https://www.lucidchart.com/invitations/accept/e11ce872-e0a0-43b8-9ccf-b6a00a616a27)  


# Glossary
*Define terminology for your domain*

* Course: Lectures, tutorials, and labs, with detailed information on what, when, where, etc.
* Degree: A certification that can be completed within a program (e.g. 3-year, 4-year)
* Program: Any area of study offered at USask (currently only Computer Science, due to scope restrictions)
* Schedule: A user-specific list of courses relevant to their chosen degree
* Favourite Course: A course saved to a user's profile for quick access
* Completed Course: A course for which a user can indicate they have passed and received credit (can only get this info by asking the user, will not be verifying)
* Requirement type: A classification of credit required from a specific field. (e.g. C1 Science Requirements) 
* Course ID number: A unique course code within the subject (e.g. 370)
* Course subject code: A 4 letter abbreviation of a subject's name (e.g. CMPT)
* Course type: Differentiates between lecture, lab, and tutorial
* Prerequisite: Course(s) that must be completed before being eligible for a specific course
* Co-requisite: Course(s) that must be taken simultaneously with a specific course
* Section number: An identification number assigned to a specific instance of a course for the term (e.g. CMPT 370.02)

# Prioritized product backlog
*List your user stories ordered by priority (you can group by epic)*

*"As Alan Admin, I need to be able to maintain the class organization application, so that it can be a useful tool for students at USask."*

* (5pt) As Alan Admin, I need a database to hold all of the classes and programs, so that the information is accessible for the rest of the application.
* (3pt) As Alan Admin, I want to be able to add and remove classes to and from the database, so that the catalogue of classes is up to date.
* (3pt) As Alan Admin, I want to be able to categorize classes into their respective programs, so students can find the classes that they need.
* (2pt) As Alan Admin, I need to be able to add location markers to a map of the campus, so that students can locate their classes.
* (2pt) As Alan Admin, I need to be able to receive reports from users, so that I can fix any issues that arise in the system.


*"As Nancy New-Student, I want to be able to access information about my classes in a visual manner so I can easily comprehend it."*

* (1pt) As Nancy New-Student, I want to be able to quickly view my class schedule so that I can eventually memorize it.
* (5pt) As Nancy New-Student, I want to be able to see a map of where classes will be so that I can plan my schedule in a way that will give me enough travel time between classes.


*"As Newman Newmajor, I want to know what classes are required for a degree as a computer science major so that I am able to plan my university career."*

* (1pt) As Newman, I want to see a list of first year CMPT courses so I know what courses to take this year.
* (2pt) As Newman, I want to see info about CMPT courses so I know what the course will cover.
* (2pt) As Newman, I want to see what other discipline electives are required for the degree so I know what other courses to take.


*"As Ember, I want to find my degree requirements and save/favourite selected classes so that I can map and keep a list of what classes I need to graduate with."*

* (3pt) As Ember, I want to search for a degree requirements list by subject so that I can know the classes I need to complete my degree.
* (2pt) As Ember, I’d like to save a checklist for my degree requirements to keep track of my progress.
* (5pt) As Ember, I want to search classes by the list of requirements for my degree in an intuitive way so that I can find the classes I need and want to take for my degree.
* (4pt) As Ember, I want to have a kind of favourites list that I can save classes to so that I can easily access my previously planned courses without going through a whole search of all of them again.
* (2pt) As Ember, I’d like my favourited classes to show they are on that list when looking at the course description. (star icon?)


*"As Newman Newmajor, I want to know what classes are prerequisites to the CMPT courses they need to take."*

* (3pt) As Newman, I want to know prerequisites that I already have so I know what I shouldn't take in the future.
* (3pt) As Newman, I want to know prerequisites that I don't have yet so I know what I should take in the future.
* (5pt) As Newman, I would like to see what future CMPT courses require first year courses that I can take right now so I can plan accordingly.


*"As Ember, I want to easily find who I can ask for help with what issues/questions I might come across throughout the remainder of university so that I can spend more time getting help than finding it."*

* (2pt) As Ember, I want to have a designated section for the numbers of student aids so that I can look through one place to find the help I need.
* (1pt) As Ember, I want to have student aid numbers organized in an intuitive way so that it’s not too difficult to look through and find what I need.


# Database Schema
_Primary Key – PK, Composite Primary Key – CPK, Foreign Key - FK_

__Courses__
* _CPK_ Subject code (CMPT)
* _CPK_ Course code (370)
* Course Name (Intermediate Software Engineering)
* Description

__Prerequisites__
* _PK_ PrerequisiteID
* _FK_ Subject code
* _FK_ Course code
* _FK_ Prerequisite Subject code
* _FK_ Prerequisite Course code

__CreditConflicts__
* _PK_ CreditConflictID
* _FK_ Subject code
* _FK_ Course code
* _FK_ Conflict Subject code
* _FK_ Conflict Course code
* Conflict type (both ways, take first then conflict course is no longer viable)

__Degrees__
* _CPK_ Program Name (Computer Science)
* Schooling level (Undergraduate, Graduate, Non-degree Certification)
* _CPK_ Degree
* Requirements Type (C1-C7, B1-B7, 1st year – 4 yr, etc.)

__DegreeRequirements__
* _PK_ DegreeID (incremented integer)
* _FK_ Program Name
* _FK_ Degree
* _FK_ Subject code
* _FK_ Course code
* Requirement Type

__Users__
* _PK_ UserID (incremented integer)
* Username
* Password

__[User]FavouriteList__ _([User] to be replaced with user id in table name)_
* _PK_ FavouriteID
* _FK_ Subject code/Degree Name
* _FK_ Course code/Requirements Type

__[User]CompletedList__ _([User] to be replaced with user id in table name)_
* _PK_ CompletedCourseID
* _FK_ Subject code
* _FK_ Course code


# Choice of technology
*Update your technology requirements*  

### Back End
* JDK 11 - programming environment
* JDBC 4.3 - allow database management within java
* SQLite version 3.31 - database management
* Java Spring 5.0 - API to communicate between DB and server
* Tomcat 9 - server host

### Front End
* HTML 5 - web page objects and data
* CSS 4 - formatting
* JS 9 - interactivity 


# Action Plan
*Who did what and who will do what*

### This week
* Bronson created the UML diagram
* Larson created user story backlog
* Tomas created the glossary
* Chandra created the database relational model
* All members added detail and helped flesh out every section.
* All members decided on our technology stack
* Group had meeting, reviewing all sections and finalizing details. 

### Next week
* Group story-boarding and UI brainstorming
* Software architecture 
* More specific roles to be decided then
