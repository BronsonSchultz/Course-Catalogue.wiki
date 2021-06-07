## Product Vision
we wanted to streamline the registration and search process of taking courses
at the UofS by making a service that was more approachable than the current
registration system.

## Architecture
* [Domain Diagram](https://github.com/BronsonSchultz/Course-Catalogue/blob/master/Development_Process/DomainModel.png)
* [Interaction Diagram](https://github.com/BronsonSchultz/Course-Catalogue/blob/master/Development_Process/sequenceDiagram.jpeg)  
* [Database Schema](https://github.com/BronsonSchultz/Course-Catalogue/wiki/Milestone-4#Database-schema)

## Personas and Epics can be found [here](https://github.com/BronsonSchultz/Course-Catalogue/wiki/Milestone-3)

## User Stories Implemented
- As Alan Admin, I need a database to hold all of the classes and programs, so that the information is accessible for the rest of the application.
- As Alan Admin, I want to be able to add and remove classes to and from the database, so that the catalogue of classes is up to date.
- As Alan Admin, I want to be able to categorize classes into their respective programs, so students can find the classes that they need.
- As Alan Admin, I need to be able to receive reports from users, so that I can fix any issues that arise in the system.

- As Newman I want to see a list of first year CMPT courses so I know what
 courses to take this years.
- As Newman I want to see info about CMPT courses so I know what
the course will cover.
- As Newman I want to see what other discipline electives are required for the degree
so I know what other courses to take.
- As Ember I want to search for a degree requirements list by subject so that I can know the classes I need to complete my degree.
- As Ember I’d like to save a checklist for my degree requirements to keep track of my progress.
- As Ember I want to have a kind of favourites list that I can save classes to so that I can easily access my previously planned courses without going through a whole search of all of them again. 



## QA plan [here](https://github.com/BronsonSchultz/Course-Catalogue/wiki/Milestone-7)

## Project Board
[Here](https://github.com/BronsonSchultz/Course-Catalogue/projects/1)

## Source Code
[Here](https://github.com/BronsonSchultz/Course-Catalogue/tree/master/webServer)

## Readme
[Here](https://github.com/BronsonSchultz/Course-Catalogue/blob/master/README.md)

## Acceptance Tests Results

### For Search related tests
- tested for missing courses
- search results are in agreement with search parameters
- proper text formatting (all readable from first page)
- classes appear as clickable title, not the full description
- classes appear in alphabetical then numerical order by course ID (ex. CMPT 145)
- rerunning search includes only results of that new search, not any previous ones can be viewed somewhere
- favourited courses can be un-favourited


### For Degree Requirements
- classes appear under section headers for degree requirement sections (ex. C1, C2, etc.)
- classes don’t appear under the wrong header

### For Saving Courses
- courses that are saved do truly get saved in the database
- these saved courses can be viewed and cleared at anytime
