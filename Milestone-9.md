[Our Inspection Reports](https://github.com/BronsonSchultz/Course-Catalogue/tree/master/Development_Process/Code%20Inspections)

### Folders/Files to inspect
__java/webApp (4)__

__query__
* db_query (2 - src/db_query)
* db_upkeep (create, quick tests)

__resources__
* static
   * css (5)
   * js (3)
* templates
   * (6)
   * fragments (4)
 
## Customize the sample inspection checklist and add other appropriate items to fit your product
Use the checklist to check another team member’s code (you cannot check your own code) 

## Checklist
1. Completeness (of reflection by code of requirements)
  -	Each required function is provided as a public method, Each such method has appropriate parameters

2. Consistency (of layout, name choice, and code organization)  
  -	Placement of braces ({ and }) done consistently throughout.  
      - Chosen format for {}: Opening bracket on same line as method/class, closing bracket on line after last line of code
  -	Indentation is used, consistently, to indicate block structure within braces.    
  -	Block comments precede the code they describe.  
  -	The same names or abbreviations are used consistently for the same concept (e.g. not next, nextNode, and nxtn in three places in the same class).  
  -	Naming conventions for classes, class members (methods and variables), constants, and local variables, are distinct and consistent (e.g.ClassName, classMethod, CLASS_CONSTANT, and local_variable). 

3. Anomaly Management (of inputs and contexts which the requirements didn't anticipate)
  -	Input parameters to public methods, and inputs read from files, are checked explicitly for all unacceptable values.  
  -	Unacceptable public input produces error output (System. err) and/or throws exceptions.  
  -	Unacceptable public input produces a documented result (e.g. zero, null, the empty String ...) when there is no exception thrown.  
  -	Input parameters to private methods are assumed acceptable and are not checked.  
  -	Input to protected methods is consistently assumed either private or public as above.  

4. Efficient Processing (using as little processing time as is reasonable)
  -	Loops contain complex code, or other loops, only when necessary. 
  -	Array processing (especially search) contains loop exit code to execute when the condition is found.

5. Efficient Storage  
  - All local and instance variables are actually used somewhere.  
  - Clean JDBC object usage and disposal to manage memory usage

6. Simplicity
  - No method is longer than one page (about 60 lines including comments).  
  -	Math expressions, control expressions (in ifs, whiles, fors, and switches) are as simple as possible.  
  -	Standard coding idioms (e.g. for (int i=0; i<array.length; ++i)) are used where appropriate. Short private methods are preferred to repeating the same code over and over in different places.  
 
7. Self-Description 
 - Comments are provided whenever the purpose or reason for doing something in the code is obscure.   
 - Comments are provided to describe every method, however briefly.  
 - Comments are provided to describe the purpose, restrictions, and relationships between all instance variables in a class.   
 - All names are chosen well and consistently to reflect their usage and purpose.  
 - Booleans are not compared to boolean constants. (e.g. if (!found) is preferred to if (found == false)).  

8. Reusability  
 - Public methods are as general-purpose as is consistent with the design.  
 - Public method headers do not reveal the known usage of the class by code outside the class.  

9. Modularity 
 - Instance variables are not public.  
 - Variables are declared as locally as possible.  
 - Public method headers don't reveal the internal design of the class.  
 - System.exit is not called directly.  

10. Instrumentation
 - Every class has a parameterless toString method which returns a String containing a dump or summary of an instance of the class.  

11. Web routing
 - When navigating through the available pages, URLs are self explanatory and relevant (clicking on “profile” doesn’t redirect you to “/faq”)

12. Database
 - When JDBC object is called, it creates a working connection to our database  
 - The database is built in line with our conceptual structure from the earlier milestone, identify problem areas  
 - Database follows data integrity principles (constraints, dependency checks)

13. UI responsiveness  
 - UI elements do what user expect them to do based on look or description  
 - UI elements give feedback when interacted with  
  -  Critical elements are easy to access across the site  
     - i. sidebar   
     - ii. sign in button

## Action Plan

Each person evaluated the following:

### Bronson
  - db_upkeep: 1 hour

**Will do:** 
  - connect front end to back end: 3-4 hours
  - make the front end prettier: 1-2 hours
  - help create presentation: 1-2 hours

### Chandra
  - HTML templates: 1 hr

### Larson
  - db_query
  - webApp

### Tomas
  - static (css, js)

**Will do:**
  - Help integrate query functionality and communication with UI elements: 4 hours
  - Work on presentation: 1-2 hours
