# Introduction    
*A brief description of the quality assurance strategies you are using*  

Our group will use implementation based tests for our product along with communication and user-based quality assurance strategies.

# Scope  
*The features and requirements (functional and non-functional) that will be checked and those that will not be checked. (Refer to FURPS+)*  

* Usability: very important to our product, ease of use is key. User acceptance testing would be a high priority.
* Reliability: the site should be available at all times (excluding any necessary maintenance that requires inactivity of the site), checking this is not a priority
* Performance: search times would be checked, making sure queries for data to the relational database on catalogue searches were not unreasonably long or inefficient
* Supportability: should be relatively easy, checking would be done, again, in updating of database, efficient communication with database is a key component of functionality of the product
* Constraints: 
	* Interface constraints – communication with server
	* Design constraints – relational database
	* Implementation constraints – java/OO, systems as specified in Milestone 4; security low-priority-no sensitive information currently anticipated, just username and password
	* Physical constraints – future consideration for implementing the application for mobile, however not a huge consideration for current scope

# Quality Objective  
*e.g., markers are able to run it without crashing, markers are able to use it by referring only to the README file, etc.*

The marker should be able to run everything we have implemented without any hard issues like crashes. Anything that is not working as intended will also be explained in the README, along with why it's not working and what we think the solution is in the future.

Within the README, as like milestone 6 we will include any commands or 
instructions that need to be used to test and interface with our product.

Time permitting, we will also provide visual feedback on the website when something fails, like a 404 error or "incorrect password" type messages.

# Roles and responsibilities of team members  
*testing responsibilities of individual members*  
Chandra: database integrity  
All:  
* unit/functional testing of the parts they've done
* run-through of functional site
* monitoring user acceptance testing

# Test methodology  
*deliverables, strategies/approach (unit, regression, system/integration, acceptance), bug reporting, test tools*  

In terms of **deliverables**, we will write up test scripts
that perform tests on the various aspects of our product. We can also consider the output of these tests, looking at what passed and what failed. This will become an iterative process as we can go back into our implementation and fix anything that failed. These test scenarios can be made public for the whole group to see and build upon.

Our **strategies** to testing will include mostly all of unit, regression and acceptance tests. Once all of the pieces are connected we can also perform system tests to see that all control and data flow is working properly. This can be done by the stakeholder acceptance tests our we can make an automated script which would simulate using the UI and compare the output to expected output. We'd also use Nielsen's 10 design heuristics in a heuristic evaluation of the UI.

Any sort of **bug reporting** will be taken care of in two ways. If it's a bug someone runs into in their branch of development, they will try to debug it themselves and continue. If they can't figure it out within a reasonable amount of time or they believe it is coming from an aspect someone else is working on, then they can message the group in our 'bug reporting' channel of our discord. Where the rest us of can look into it.

In terms of **test tools** many of our unit/regression tests can be hand written using print statements etc. Our group is also looking into the JUnit framework which would make testing easier and less typing heavy. 
# Inspection methodology  

Our group will perform some peer-review strategies. Group members will
inspect other's code for clarity and correctness.
# Action Plan

**Group**
* Discussed all required sections and updated wiki page: 1.5 hours

**Tomas**

Did:
* Preliminary research into JUnit5, adding it to the VM: 15 minutes
* Research into inspection methodologies: 5 minutes

Will do:
* Fix issues with JDBC queries and implement tests: 2 hours
* Integrate JDBC query functionality with UI elements and implement tests: 2 hours

**Bronson**

Did:
* Wrote up Quality Objective and Test Methodologies sections: 30 minutes  

Will do:
* Get a Bare-bones spring server working: 2-3 hours
* Get some light front end stuff on the web page: 1-2 hours 


**Larson**

Did:
* Looked into JUnit as a potential testing tool: 15 mins

Will do:
* Get familiar with and apply testing frameworks: 1-2 hours


**Chandra**

Did:
* Wrote Scope section : 15 minutes

Will do:
* Update/expand database with data for CMPT degrees/courses: 3-5 hours
