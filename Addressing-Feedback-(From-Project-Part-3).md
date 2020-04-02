Based on the feedback on Project Part 3, the following were done or kept in mind for the completion of Project Part 4:

lacking in required features for leg of this race) or completely lacking (testing and documentation). For final submission please make sure to put more effort in parts marked unsatisfactory.

more separation of behaviors in some cases?

Optimize (refactor) code, some of your methods seem...excessively long and the code could be rewritten in some parts to be cleaner / more manageable

 Doesn’t look like you guys have annotated your code at all with Javadoc notation. For final part please make sure to add these things so that when the Javadoc is generated the documents are useful. General guideline for what should be documented: Any methods, classes, or tests you write should be documented. 

More testing: Order of priority: unit testing, then intent testing. If you find it easier to do intent testing might suggest your code could be separated into separate classes a bit more. Don’t let this guideline get in the way of just having good testing overall though. Obviously some things can really only be tested with Intent testing and SHOULD be done so.

Looking at the solo tests, I suggest you restructure how you group tests. For instance you have 1 class called FailedSignupTest & another called SignupTest. In my mind a more logical structuring might be something like “SignupSuite.java” and then each of these is a single test  function inside that class. 

OOD: 
Association number might be backwards in a few instances e.g. for your Driver to Rating relationship...I think the numbers should be the other way i.e. the number next to a class is how many the OTHER class has of it. So as written your Rating has many drivers and your driver only has 1 ratings (if I’m wrong, please send me link in course slide verifying this…)
Incorrect numbers for associations: E.g. between your user and UserViewFragment you have 1 on both sides of the relationship, which implies each of them has an instance of the other (like as a field). However in the User Class there isn’t any field for the UserViewFragment (or any of the fragments). Only use numbers to indicate how many of an object are in the other class/ object.
Make sure to include all fields: If i’m reading your diagram right MapViewActivity is slated to be removed, but it should still have all the fields for it in the class diagram (many are missing). 
Request to Rider association should only have 1 line between them: At the moment you have 2, and they conflict (in one case it’s a  1 to 1 relation and in the other there is a one to many relation…)
Unnecessary lines in a few places e.g. the red boxes have line saying how they interact with each other but no numbers (i.e. they aren’t associated) but yet these classes supposedly interact some how (i.e. please put numbers if they are associated or get rid of lines as it seems strange they can interact otherwise…)
Missing classes in code base not in UML: E.g. ImageDownloaderClass or driver_rider_activity classes are not in UML diagrams but in code base (if you need to keep em around for some...reason but aren’t using maybe have like an “OLD classes” directory or something?)

customize your UI to look prettier. If you match your mockups, that’d be amazing but something a smidge above the default display look would be great. 

