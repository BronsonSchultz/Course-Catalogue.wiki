# Milestone 3
## Personas
### Nancy New-Student
* Vital statistics: 18 years old, planning to move away from home to university and live on campus, doesn't know what program she wants to take/what she's majoring in 
* Goals/needs: Needs to pick a variety of introductory classes and easily keep track of the ones she's taking/taken
* Motivations: Wants to be able to choose from a variety of programs to go into later without having to be forced into any specific one due to not having the right prerequisites
* Frustrations: First time using an online class registration system and doesn't know anything about the process
* Activities: Needs a way to view current, browse, and select classes
* Proficiency with technology: Little to moderate, basic knowledge of web applications (social media, etc.), used desktop PCs to complete past assignments (typing papers, etc.)

### Alan Admin
* Vital statistics: 25-40 years old, application administrator
* Goals/needs: Huge number of classes and programs to manage, limited amount of time to perform necessary actions, must have access to user feedback
* Motivations: It's his job
* Frustrations: Difficulty of adding mass quantities of classes, assigning those classes to programs
* Activities: 
    * Add or remove classes 
    * Add or remove programs
    * Assign classes to programs
    * Remove classes from programs
    * Add/remove class locations on map
    * Receive user feedback on issues (missing classes, programs, experienced bugs, etc.)
* Proficiency with technology: Regularly uses computers to perform his job

### Newman Newmajor
* Student enrolled for some time but just declared their major as CS
	
* **Age:** 19 - 25 years old
* **Job:** Student/part-time retail
* **Family situation:** lives with their parents
##### Goals:
* wants to complete a degree in Computer Science after completing 
1-2 years of arts and science and switching their major
* Does not know what CS courses are needed to complete a major in CS
##### Motivations:
* Motivated by the idea of high job prospects in CS field after graduation
* Has an interest in CS theory and application
##### Frustrations:
* Current registration system does not show you what courses are required for
  a major in CS. What electives are optional and what electives are needed
* Worried about what courses they have already taken that will/will not 
  count towards new degree.	
##### Activities:
* Newman regularly attends lectures and is eager to join the CSSS
* Newman works part-time in the evenings to pay for their bills and living costs
##### Technical proficiency:
* Able to navigate a web browser with ease
* Used to the current registration system at the UofS
* Uses their phone multiple times a day for a moderate amount of time
* Does not know too much about programming

### Ember Established-Student
##### Vital statistics: 
23 years old, 2nd-3rd year, part-time cashier, moved out and shares living space with 2 other students of the same major, chronic stress + registered with disability, not so great a history with finding the right help resources
##### Goals/needs: 

* keep on track with which classes are required for her major and which are optional
* make sure which classes lead down her preferred route of specialization, easily look through possible 3rd/4th year classes and which lead up to which
* easy to find help numbers by section (advisors, councillors, etc. by college, career, access and equity services, etc.)
##### Motivations: 
graduating in a timely manner with the classes she wants, managing stress and knowing what resources there are to help
##### Frustrations: 
finding who to ask about what and finding the right number all spread across the university site, going back and forth on tabs finding which later year classes are preceded by what set of earlier ones and how they match up to requirements
##### Activities: 
* Future planning for finishing degree
* Saving a record of required and favoured later-year classes
* See how later-year classes connect to each other
* Finding proper help for any current struggles
##### Proficiency with technology: 
decent knowledge of web applications, general knowledge and experience with current university systems


## Epics
*Each persona should have at least one epic of the form: As [persona] I want to [goal/desired feature] so that [value/benefit].*

* As Nancy New-Student I want to be able to access information about my classes in a visual manner so I can easily comprehend it.

* As Alan Admin, I need to be able to maintain the class organization application, so that it can be a useful tool for students at USask.

* As Newman Newmajor I want to know what classes are required for a degree
as a computer science major so that I am able to plan my university career 

* As Newman Newmajor I want to know what classes are pre-requisites to the CMPT
courses they need to take.

* 1: As Ember I want to find my degree requirements and save/favourite selected classes so that I can map and keep a list of what classes I need to graduate with.

* 2: As Ember I want to easily find who I can ask for help with what issues/questions I might come across throughout the remainder of university so that I can spend more time getting help than finding it.

## User Stories
*Each epic should be split into at least two (2) user stories of the form: As [persona] I want to [desired feature] so that [value/benefit].*  

### Nancy New-Student
* As Nancy New-Student I want to be able to see a map of where classes will be so that I can plan my schedule in a way that will give me enough travel time between classes.
* As Nancy New-Student I want to be able to quickly view my class schedule so that I can eventually memorize it.

### Alan Admin:
* As Alan Admin, I need a database to hold all of the classes and programs, so that the information is accessible for the rest of the application.
* As Alan Admin, I want to be able to add and remove classes to and from the database, so that the catalogue of classes is up to date. 
* As Alan Admin, I want to be able to categorize classes into their respective programs, so students can find the classes that they need. 
* As Alan Admin, I need to be able to receive reports from users, so that I can fix any issues that arise in the system. 
* As Alan Admin, I need to be able to add location markers to a map of the campus, so that students can locate their classes. 

### Newman Newmajor
* As Newman I want to see a list of first year CMPT courses so I know what 
courses to take this years.
* As Newman I want to see info about CMPT courses so I know what
the course will cover.
* As Newman I want to see what other discipline electives are required for the degree
so I know what other courses to take.
* As Newman I want to know pre-requistes that I already have so I
know what I shouldn't take in the future.
* As Newman I want to know pre-requisites that I don't have yet
so I know what I should take in the future.
* As Newman I would like to see what future CMPT courses
require first year course that I can take right now so I can plan accordingly.

### Ember Established-Student
1:
* As Ember I want to search for a degree requirements list by subject so that I can know the classes I need to complete my degree. __Story Points: 3__
* As Ember I’d like to save a checklist for my degree requirements to keep track of my progress. __Story Points: 2__
* As Ember I want to search classes by the list of requirements for my degree in an intuitive way so that I can find the classes I need and want to take for my degree. __Story Points: 5__
* As Ember I want to have a kind of favourites list that I can save classes to so that I can easily access my previously planned courses without going through a whole search of all of them again. __Story Points: 4__
* As Ember I’d like my favourited classes to show they are on that list when looking at the course description. (star icon?) __Story Points: 2__

2:
* As Ember I want to have a designated section for the numbers of student aids so that I can look through one place to find the help I need. __Story Points: 2__
* As Ember I want to have student aid numbers organized in an intuitive way so that it’s not too difficult to look through and find what I need. __Story Points: 1__


## Acceptance Tests
*At least 8 user stories (for a four-person team) need to also include acceptance tests. Note:
these user stories should be the ones that you will be focusing on for your product.*

Nancy-New Student:
* Easy-to-find shortcut for viewing the class schedule
* Schedule is displayed as a chart for the week with classes as box-shaped time slots, color coded and easily readable
* Easy-to-find shortcut for viewing the class map
* Current class locations are prominently highlighted on the map, other points of interest highlighted less prominently

Alan Admin:
* Database for classes and programs: Using SQL, using ...
* Add or remove classes: Direct integration, manual input, ...
* Categorize classes: Direct integration, manually categorize, ...
* Receive reports from users: User feedback form, admin inbox, ...
* Add class location markers: General points on campus map, specific points in internal building maps, ...

### Ember Established-Student:
#### __FOR:__ 
“As Ember I want to search for a degree requirements list by subject so that I can know the classes I need to complete my degree.”
* search by course acronym, hundreds level (100s, 200s, etc.)
	* only classes that match specified filters show up
	* classes appear in alphabetical then numerical order by course ID (ex. CMPT 145)
	* classes appear as clickable title, not the full description
	* clickable titles forward to correct course descriptions when clicked
	* search can be changed and rerun at any time from search results page
	* rerunning search includes only results of that new search, not any previous ones

#### __FOR:__ 
“As Ember I want to search classes by the list of requirements for my degree in an intuitive way so that I can find the classes I need and want to take for my degree.”
* search with specified degree as filtes
	* only classes that are listed as requirements/ options for that degree show up
	* classes only listed as “num of 300s -400s” show up, without any specified exceptions showing
	* classes appear under section headers for degree requirement sections (ex. C1, C2, etc.)
	* classes appear under headers for separate categories in sections (ex. 3 of, 2 of, etc.)
	* classes don’t appear under the wrong header
	* classes that are specifically required elsewhere don’t appear under the “num of 300s-400s” header
* search by C1, C2, etc. sections of specified degree
	* the full degree possibilities don’t show up, only those for that section
	* section can’t be searched for without specifying a degree
	* section requirements options appear only for specified degree, not all degrees with that section name


### Newman Mewmajor:
#### for list of first year classes
Acceptance tests:
- test for correct lecture/lab times
- test for missing courses
- test for courses that shouldn't appear on a first year list

#### for info about classes:
Acceptance tests:
- test for correct course info
- proper text formatting (all readable from first page)	
#### for other department credits:
Acceptance tests:
- correct number of credits shown per category
- progress shown based on classes already taken
- don't show more courses than necessary	

#### for pre-requisites:	
Acceptance tests:
- make sure required classes are listed
- don't list irrelevant classes 

## Story Points
*Assign story points to the user stories that have acceptance tests. Story points can vary, but a good guideline for this course is for a story point to be equivalent to what you could do in an
evening, afternoon, or morning (e.g. approximately 2-3 hours)*

Our definition of a point: 2-3 hours

### Nancy New-Student
* Schedule shortcut: 1 point
* Map shortcut: 1 point
* Schedule created from current classes: 4 points
* Map created from current classes and other points of interest: 5 points

### Alan Admin (tentative):
* Database for classes and programs: 5 points
* Add and remove classes: 3 points
* Categorize classes: 3 points
* Receive reports from users: 2 points
* Add class location markers: 2 points

### Newman Newmajor
* view first year CMPT courses: 1 point
* view info about CMPT courses: 2 points
* view other category credit requirements: 2 points
* view pre-requisites I already have: 3 points
* view pre-requisites I don't have: 3 points
* view pre-reqs for later year CMPT courses: 5 points

### Ember Established-Student
All listed beside given user stories


## Action Plan (as with every milestone!)
*Who did what and who will do what.*
* As a group, discussed roles and basic qualities of each and assigned one role each to build personas
* Bronson wrote up the Newman Newmajor Persona and all his section entries
* Larson created and detailed the Alan Admin persona and its attributes
* Chandra created Ember Established student and related information
* Tomas created Nancy New-Student and related information

### Tech Stack
* SQL relational database for courses
* Java for back-end operations
* Spring API to pass info between back-end and front-end (JSON, etc...)
* HTML, CSS, JS for front-end webpage

