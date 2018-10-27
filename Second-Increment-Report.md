# PROJECT TITLE : FIXITUPP ANDROID APP
## TEAM : 7
## TEAM MEMBERS:
## 1.	DUY HO
## 2.	SIREESHA KESARA
## 3.	RISHITHA BOBBA    
## 4.	KARTHEEK KATTA
## PROJECT GOAL:
To create an android app which acts as a platform to connect users (who needs help with household, auto, or mechanical services) with the actual technicians who are able to perform and provide those services.

## MOTIVATION:
Technology has transformed our lives tremendously. When we are in need to fix a problem immediately, browsing a lot of websites for technician’s information and point of contact is a  time-consuming process. Hence, it is advised that we have more centralized method of gathering information about these technicians/service providers in order to provide quicker and more convenient satisfaction to customers, which drives the need for developing an app which provides solution to many categories of problems.

## SIGNIFICANCE:

•	FixItUpp provides a single platform where we can fix our problems online.
•	Our app is unique because it lists explicitly the availability of the technicians in terms of their current workload. For instance, when a user needs a plumber immediately and if the plumber is currently busy, the app instantly acknowledges it and notifies the user so that the user can opt out for another plumber.
•	FixItUpp also provides a useful live chat option within the app where the user can communicate with the technician about the problem and other related matter.

## OBJECTIVES:

•	The main objective of "FixItUpp" is to develop an android application where the user enters his/her category of issues (either in electricity, vehicle, pipe system, household appliances) and the comprehensive list of technicians and their expertise will be displayed afterwards together with all the appropriate information. In addition, the user can also identify the location of each technician on Google Maps. We have an option called "availability" where the user can see the approximate waiting time for a particular technician. Moreover, the user will be able to rate and review each technician. As far as the problem’s details are concerned, the user will be able to contact the technician directly to ask whether that technician is able to repair it.

## SYSTEM FEATURES:

•	Searching and selecting: Users can search for what they need help with and who they wish to contact first
•	Payment: Users can choose to pay provider up front if there is already a price. 
•	Reviews and ratings: after each service session, the user will be able to rate the technician based on their satisfaction level.  
•	Maps: if user allows current location tracking, he/she will be able to view nearby technicians on Google Maps. Otherwise, the user can enter a zip code instead.
•	Text: basic communication to the technicians. This does not guarantee reply since the technician may be working elsewhere.
•	Waiting time: Shows the current waiting time of a user for a particular service. Should be updated in real time.
•	Contact details: a webpage or info page for the technician, if available.


# First Increment Report

## Existing Services/ REST API

Up to the end of this increment, we are not implementing any REST API (APIs that use get and parameters to retrieve information such as Weather Underground and Nutritionix). However, we are using:
- Google Firebase: as cloud database/storage, and cloud authentication using User Email/ Password. This eliminates the constraints of validating against the database and Firebase has a built-in verification method for itself using FireBaseAuth
- Google Maps for Android SDK: acts to show users where they are currently located and other technicians' current location as well. This will be useful as it gives the customers/technicians a better picture of waiting time/remaining distance from one another.


## Detail Design of Features
As a result, Increment 1 does not promise to show a lot of tangible features and output due to lack of team communication at initial stages and a need for more efficient workflow. Also, we spent a lot of time discussing design, version control, workflow among team members for future long-term development. 

Our Mockup Design would look similar to Uber's platform in that we have sign for Technicians and Customers as well. These two targeted users' paths will then diverge significantly in terms of UI design, content, and features: 

Customers will be able to search for what they are currently needing help with, enter their current location (or other locations that they want using zip code), and opt for the technician that they see fit. There is an option for payment if the problem (service) is clearly identified and the technician has given a specific quote for that service; if not, they can always pay at the end of their session with the technician (however, this will not be our liability anymore). At the end of each session with the technicians, the customers will also be able to rate the service quality which would then be taken into account for the technician's overall rating as well.

Technicians, on the other hand, would see what services have been requested (in case a technician is experienced in multiple services/ has multiple fields of expertise), what is the current queue is a particular service, and finally set his/her current waiting time for the customers to see. For the waiting time, we may ask the technician to enter a default waiting time per person so that the system can be show the customers its estimated waiting time in case the technician does not enter his own time estimation. Technicians may turn on and off his current location services in order for the customers to have a better idea of his current progress (ON is recommended for technicians). 

Moreover, to have a better idea, here is the four different views of the FixItUp Application:

**Architecture Diagram:**

![](https://github.com/benamreview/CS5551-Team7-Project/blob/master/Documentation/Increment%201/FixitUp_architectureDiagram.png) 



**Sequence Diagram:**

![](https://github.com/benamreview/CS5551-Team7-Project/blob/master/Documentation/Increment%201/fixit%20(1).png?raw=true)







**Class Diagram:**

![](https://github.com/benamreview/CS5551-Team7-Project/blob/master/Documentation/Increment%201//FixitUpApp.png)

**Use case Diagram:**

![](https://github.com/benamreview/CS5551-Team7-Project/blob/master/Documentation/Increment%201/fixit.png?raw=true)

## Testing:

Unit Testing is not implemented for this increment due to time constraint and the unfamiliarity with the JUnit testing tool. Nonetheless, the team members did a lot of debugging to make sure that the core functions are executing properly without side effects.

## Implementation: 

The form of Application we are building is native application.
### Platform: 
Android
### Tool: 
Android Studio version 3.1.x

### Approach: 

For this increment, we have created 3 main pages that encompasses 2 main features: authentication and registration.

For both purposes, we are using the provided service from Google Firebase to do the identity validation and storage. 
We include the firebase implementation in the gradle in order for Firebase source code and modules to work in Android Studio. Afterwards, we created two buttons, each for customers and technicians. If the user is a customer, then he/she would click on that and it will direct to another customer-related activity such as customerlogin activity. The same process applies to the technicians. 

At the end of this increment, we have accomplished designing the paths for customers and technicians by not mixing them together and use identity validation. Instead, we let them diverge to their own activities. The same strategy is used in the Firebase database by creating 2 separate columns such as "Technicians" and "Customers" under "Users" column to explicitly distinguish between customers and technicians. 
  
### Screenshots:
_This is the Firebase authentication in the TechnicianLoginActivity. The authentication is executed directly through the FirebaseAuth and FirebaseAuthListener. When it returns user's valid info (or invalid), we will direct the user to the right activity_

![](https://github.com/benamreview/CS5551-Team7-Project/blob/master/Documentation/Increment%201/Capture2.PNG)

_This will be triggered when user clicks the registration button. Afterwards, the user will be able to enter the credentials which will then be validated against the Firebase authentication directory. If not exists, it will add the user id to the database._

![](https://github.com/benamreview/CS5551-Team7-Project/blob/master/Documentation/Increment%201/Capture3.PNG)

_The same logic happens in Login mechanism. However, for Login, we don't need to do anything if login is successful because FirebaseAuthListener will take care of valid info/state change._

![](https://github.com/benamreview/CS5551-Team7-Project/blob/master/Documentation/Increment%201/Capture4.PNG)

_This is the landing page of the app where the user will be able to identify himself/herself as a customer or a technician. Upon clicking the buttons, they will be directed to the right path/activity/login pages._

![](https://github.com/benamreview/CS5551-Team7-Project/blob/master/Documentation/Increment%201/Capture5.PNG)

_To simplify the process of pushing and adding information to Firebase Database for storage, we packaged our users' info in a class which contains various attributes/fields so that the whole object can be delivered._

![](https://github.com/benamreview/CS5551-Team7-Project/blob/master/Documentation/Increment%201/Capture6.PNG)

_To further continue the logic of the previous screenshot, this activity will be used to process the input from user, package it into a TechnicianDetails object, and pass it to the database. As of now, the ID is not consistent because the ID that the user initially logins is stored in a different key than the ID that is packaged here. It should be the same. This will be fixed in Increment 2_

![](https://github.com/benamreview/CS5551-Team7-Project/blob/master/Documentation/Increment%201/Capture7.PNG)

_This is how the User IDs are stored in the FireBase real-time database. Whenever there is a registration, it will automatically update with the user id and their relative detailed information package._

![](https://github.com/benamreview/CS5551-Team7-Project/blob/master/Documentation/Increment%201/Capture8.PNG)


## Deployment: 

Our project is up-to-date with our GitHub as far as the most stable release is concerned. Other ongoing development and features need to be further tested, analyzed, and discussed. They are not yet published and are intended to be released in the upcoming increments.

[GitHub Repository URL](https://github.com/benamreview/CS5551-Team7-Project/)

[Wiki Link](https://github.com/benamreview/CS5551-Team7-Project/wiki/)

## Project Management
### Implementation Status Report
**Work Completed**

_Description:_
There are 8 main issues that we have completed for this increment: 

![](https://github.com/benamreview/CS5551-Team7-Project/blob/master/Documentation/Increment%201/Capture0.PNG)

_Responsiblity:_

* Database Architecture, Design, and Setup: Duy and Sireesha: 5 hours
* Code Design and Implementation: Duy, Sireesha, Karthik, Rishitha - 15 hours
* Diagrams:
  - Class and Use case Diagrams: Karthik - 5 hours
  - Sequence and Architecture Diagrams: Rishita - 5 hours
* Wiki, Documentation, and Report: Duy - 4 hours

**Work to be Completed :** 

For increment 2: We will expand our scope to:

* Populate and retrieve data in Firebase database
* Provide homepages for both customer and technicians:
    - For Customer: search bar, technician information, rating, and request a service
    - For Technician: home page, update information, update status, and current request queue.
* Provide a map of current location for both customers and technicians:
    - Customers will be able to see their current location,
    - Technicians will be able to see their location.

**NOTE: For increment 2: Customers and Technicians may not be able to see each other's location yet. **

![](https://github.com/benamreview/CS5551-Team7-Project/blob/master/Documentation/Increment%201/Capture9.PNG)

 
## Bibliography
[Firebase Tutorial](https://firebase.google.com/docs/android/setup?authuser=0)

[Android Tutorial](www.simcoder.com)

[Google Maps Tutorial](https://www.javatips.net/api/LOST-master/lost/src/main/java/com/mapzen/android/lost/api/LocationCallback.java)

[Android Resources](https://developer.android.com/reference/android/content/res/Resources)


# Second Increment Report

## Existing Services/ REST API

Up to the end of this increment, we are not implementing any REST API (APIs that use get and parameters to retrieve information such as Weather Underground and Nutritionix). However, we are using:
- Google Firebase: as cloud database/storage, and cloud authentication using User Email/ Password. This eliminates the constraints of validating against the database and Firebase has a built-in verification method for itself using FireBaseAuth
- Google Maps for Android SDK: acts to show users where they are currently located and other technicians' current location as well. This will be useful as it gives the customers/technicians a better picture of waiting time/remaining distance from one another.
- GeoFire: Updates real-time location of customers/technicians to Firebase Database and queries the storage of locations based on distance range and requested location of customer.
## Detail Design of Features
As a result, Increment 1 does not promise to show a lot of tangible features and output due to lack of team communication at initial stages and a need for more efficient workflow. Also, we spent a lot of time discussing design, version control, workflow among team members for future long-term development. 

Our Mockup Design would look similar to Uber's platform in that we have sign for Technicians and Customers as well. These two targeted users' paths will then diverge significantly in terms of UI design, content, and features: 

Customers will be able to search for what they are currently needing help with, enter their current location (or other locations that they want using zip code), and opt for the technician that they see fit. There is an option for payment if the problem (service) is clearly identified and the technician has given a specific quote for that service; if not, they can always pay at the end of their session with the technician (however, this will not be our liability anymore). At the end of each session with the technicians, the customers will also be able to rate the service quality which would then be taken into account for the technician's overall rating as well.

Technicians, on the other hand, would see what services have been requested (in case a technician is experienced in multiple services/ has multiple fields of expertise), what is the current queue is a particular service, and finally set his/her current waiting time for the customers to see. For the waiting time, we may ask the technician to enter a default waiting time per person so that the system can be show the customers its estimated waiting time in case the technician does not enter his own time estimation. Technicians may turn on and off his current location services in order for the customers to have a better idea of his current progress (ON is recommended for technicians). 

Moreover, to have a better idea, here is the four different views of the FixItUp Application:

**Architecture Diagram:**

![](https://github.com/benamreview/CS5551-Team7-Project/blob/master/Documentation/increment%202/architecturediagram.png)


**Sequence Diagram:**

![](https://github.com/benamreview/CS5551-Team7-Project/blob/master/Documentation/Increment%201/fixit%20(1).png?raw=true)







**Class Diagram:**

![](https://github.com/benamreview/CS5551-Team7-Project/blob/master/Documentation/Increment%201//FixitUpApp.png)

**Use case Diagram:**

![](https://github.com/benamreview/CS5551-Team7-Project/blob/master/Documentation/Increment%201/fixit.png?raw=true)

## Testing:

Unit Testing is not implemented for this increment due to time constraint and the unfamiliarity with the JUnit testing tool. Nonetheless, the team members did a lot of debugging to make sure that the core functions are executing properly without side effects.

## Implementation: 

The form of Application we are building is native application.
### Platform: 
Android
### Tool: 
Android Studio version 3.1.x

### Approach: 

For this increment, we have created 3 main pages that encompasses 2 main features: authentication and registration.

For both purposes, we are using the provided service from Google Firebase to do the identity validation and storage. 
We include the firebase implementation in the gradle in order for Firebase source code and modules to work in Android Studio. Afterwards, we created two buttons, each for customers and technicians. If the user is a customer, then he/she would click on that and it will direct to another customer-related activity such as customerlogin activity. The same process applies to the technicians. 

At the end of this increment, we have accomplished designing the paths for customers and technicians by not mixing them together and use identity validation. Instead, we let them diverge to their own activities. The same strategy is used in the Firebase database by creating 2 separate columns such as "Technicians" and "Customers" under "Users" column to explicitly distinguish between customers and technicians. 

### UI Implementation

We have created a custom logo for both technician and customer for the homepage
We have added a dimen resource file and style.xml file in the values and added the images and background.xml files for choosing the background.

Homepage

![](https://github.com/benamreview/CS5551-Team7-Project/blob/master/Documentation/increment%202/homepageUI.PNG)

Login page for customer and technician

![](https://github.com/benamreview/CS5551-Team7-Project/blob/master/Documentation/increment%202/loginpageUI.PNG)

Customer Registration

![](https://github.com/benamreview/CS5551-Team7-Project/blob/master/Documentation/increment%202/customerregistrationUI.PNG)

Technician Registration

![](https://github.com/benamreview/CS5551-Team7-Project/blob/master/Documentation/increment%202/technicianregisterUI.PNG)
  
### Screenshots:
_This is the Firebase authentication in the TechnicianLoginActivity. The authentication is executed directly through the FirebaseAuth and FirebaseAuthListener. When it returns user's valid info (or invalid), we will direct the user to the right activity_

![](https://github.com/benamreview/CS5551-Team7-Project/blob/master/Documentation/Increment%201/Capture2.PNG)

_This will be triggered when user clicks the registration button. Afterwards, the user will be able to enter the credentials which will then be validated against the Firebase authentication directory. If not exists, it will add the user id to the database._

![](https://github.com/benamreview/CS5551-Team7-Project/blob/master/Documentation/Increment%201/Capture3.PNG)

_The same logic happens in Login mechanism. However, for Login, we don't need to do anything if login is successful because FirebaseAuthListener will take care of valid info/state change._

![](https://github.com/benamreview/CS5551-Team7-Project/blob/master/Documentation/Increment%201/Capture4.PNG)

_This is the landing page of the app where the user will be able to identify himself/herself as a customer or a technician. Upon clicking the buttons, they will be directed to the right path/activity/login pages._

![](https://github.com/benamreview/CS5551-Team7-Project/blob/master/Documentation/Increment%201/Capture5.PNG)

_To simplify the process of pushing and adding information to Firebase Database for storage, we packaged our users' info in a class which contains various attributes/fields so that the whole object can be delivered._

![](https://github.com/benamreview/CS5551-Team7-Project/blob/master/Documentation/Increment%201/Capture6.PNG)

_To further continue the logic of the previous screenshot, this activity will be used to process the input from user, package it into a TechnicianDetails object, and pass it to the database. As of now, the ID is not consistent because the ID that the user initially logins is stored in a different key than the ID that is packaged here. It should be the same. This will be fixed in Increment 2_

![](https://github.com/benamreview/CS5551-Team7-Project/blob/master/Documentation/Increment%201/Capture7.PNG)

_This is how the User IDs are stored in the FireBase real-time database. Whenever there is a registration, it will automatically update with the user id and their relative detailed information package._

![](https://github.com/benamreview/CS5551-Team7-Project/blob/master/Documentation/Increment%201/Capture8.PNG)


## Deployment: 

Our project is up-to-date with our GitHub as far as the most stable release is concerned. Other ongoing development and features need to be further tested, analyzed, and discussed. They are not yet published and are intended to be released in the upcoming increments.

[GitHub Repository URL](https://github.com/benamreview/CS5551-Team7-Project/)

[Wiki Link](https://github.com/benamreview/CS5551-Team7-Project/wiki/)

## Project Management
### Implementation Status Report
**Work Completed**

_Description:_
There are 8 main issues that we have completed for this increment: 

![](https://github.com/benamreview/CS5551-Team7-Project/blob/master/Documentation/Increment%201/Capture0.PNG)

_Responsiblity:_

* Database Architecture, Design, and Setup: Duy and Sireesha: 5 hours
* Code Design and Implementation: Duy, Sireesha, Karthik, Rishitha - 15 hours
* Diagrams:
  - Class and Use case Diagrams: Karthik - 5 hours
  - Sequence and Architecture Diagrams: Rishita - 5 hours
* Wiki, Documentation, and Report: Duy - 4 hours

**Work to be Completed :** 

For increment 2: We will expand our scope to:

* Populate and retrieve data in Firebase database
* Provide homepages for both customer and technicians:
    - For Customer: search bar, technician information, rating, and request a service
    - For Technician: home page, update information, update status, and current request queue.
* Provide a map of current location for both customers and technicians:
    - Customers will be able to see their current location,
    - Technicians will be able to see their location.

**NOTE: For increment 2: Customers and Technicians may not be able to see each other's location yet. **

![](https://github.com/benamreview/CS5551-Team7-Project/blob/master/Documentation/Increment%201/Capture9.PNG)

 
## Bibliography
[Firebase Tutorial](https://firebase.google.com/docs/android/setup?authuser=0)

[Android Tutorial](www.simcoder.com)

[Google Maps Tutorial](https://www.javatips.net/api/LOST-master/lost/src/main/java/com/mapzen/android/lost/api/LocationCallback.java)

[Android Resources](https://developer.android.com/reference/android/content/res/Resources)

[Youtube Tutorial](www.youtube.com)

[Logo design](www.freelogodesign.org)


[Added by Sireesha]

A Registered Customer log in using credentials.

![](https://github.com/benamreview/CS5551-Team7-Project/blob/keesara/Documentation/increment%202/CustomerLogin.png)

Whenever a Customer logs in he will be redirected to a home page where it displays all the technicians details in a list view as of now. 

![](https://github.com/benamreview/CS5551-Team7-Project/blob/keesara/Documentation/increment%202/customerhomexml.PNG)

A Layout is created for the list view.

![](https://github.com/benamreview/CS5551-Team7-Project/blob/keesara/Documentation/increment%202/listlayoutxml.PNG)

A List of type string is used to store the details of a technician and an adapter is used is display this list in customer home using list view layout. Whenever a customer logs in we are iterating through each technician using for each DataSnapshot and onDataChange method and stores objects in list by add method. By setAdapter method we display themin CustomerHome page.
 
![](https://github.com/benamreview/CS5551-Team7-Project/blob/keesara/Documentation/increment%202/customerhomejava.PNG)

### Output

Displays the list of technicians in customer page

![](https://github.com/benamreview/CS5551-Team7-Project/blob/keesara/Documentation/increment%202/CustomerHome.png)

Validating Technician Login credentials, email using Patterns.EMAIL_ADDRESS.matcher() method and for password by restricting the length and also validating for empty values.

![](https://github.com/benamreview/CS5551-Team7-Project/blob/keesara/Documentation/increment%202/technicianloginjava.PNG)

### Output

![](https://github.com/benamreview/CS5551-Team7-Project/blob/keesara/Documentation/increment%202/TechnicianLogin%20Validations.png)

For Technician registration we have entries like name,contact, zipcode for which we have validated for null values and length.

![](https://github.com/benamreview/CS5551-Team7-Project/blob/keesara/Documentation/increment%202/technicianregistrationjava.PNG)

### Output

![](https://github.com/benamreview/CS5551-Team7-Project/blob/keesara/Documentation/increment%202/Technicianregistervalidations.png)

![](https://github.com/benamreview/CS5551-Team7-Project/blob/keesara/Documentation/increment%202/technicanregistervalidation1.png)










[Added by Sireesha]

 
 
 
 
 
 
