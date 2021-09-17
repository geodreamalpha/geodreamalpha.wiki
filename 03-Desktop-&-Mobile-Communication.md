This page describes the requirements of the mobile and desktop applications to be able to communicate authentication and stats across platforms. 

### Dr. Layman comments
* You can test for connectivity, but the only true test is whether the transaction succeeded or not. 
* Firebase provides asynchronous caching of data in its libraries, so that is helpful.
* The real challenge you will have from a data design standpoint is if the mobile app and desktop app's shared data becomes out of sync. You will need to a) detect that things are out of sync, and b) devise an algorithm to resolve conflicts.

### Feature Descriptions 
* A user account must be able to log the user in for both the mobile and desktop apps
* Any changes that are made to the user's account must similarly be reflected across both platforms 
* The user's stats must be stored in the cloud so that they can be accessed on mobile and on desktop. 

### Scenarios

* Firebase mobile app synchronization/connection is succesful and user is able to log in or register. 
* Firebase authentication/synchronization is succesful on desktop and user is able to log in or register. 
* Firebase connection fails on startup for desktop or mobile app, and user is shown an error page. 
* Connection is lost during mobile gameplay, and user is shown a prompt to restore network connectivity. 

### Prototype Sketch 
_Prototype Sketch by Blake Ottinger_
![](https://github.com/UNCW-CSC-450/software-engineering-team-project-7-foot-leprechauns/blob/main/images/mobile-firebase-splash.jpg?raw=true)
_This prototype demonstrates how the application should handle firebase connectivity issues. See [Mobile Login/Account Creation](https://github.com/UNCW-CSC-450/software-engineering-team-project-7-foot-leprechauns/wiki/08-Mobile-Log-in-&-Account-Page) for detailed login/registration prototypes_

![](https://github.com/UNCW-CSC-450/software-engineering-team-project-7-foot-leprechauns/blob/main/images/Desktop-Splash-Firebase.jpg?raw=true)
_See [Desktop Account/Login ](https://github.com/UNCW-CSC-450/software-engineering-team-project-7-foot-leprechauns/wiki/01-Desktop-Account-Creation-Login) for detailed login and registration prototypes_

### Architecture 

* Amazon firebase will be used to connect user authentication and statistics data for both the Unity/Desktop game and the mobile app. 
* This offers a noSQL database that is easy to use as a document-based storage engine for user data. 

### Database fields required: 
* User password, which will be salted and then hashed using Bcrypt or MD5. 
* User's email, stored in plain text
* User's current health
* User's stats [specific fields to-be-decided]
* Registration date
* [Stats] Strength 
* [Stats] Speed

### Possible User Actions: 
See [Desktop Account Creation](https://github.com/UNCW-CSC-450/software-engineering-team-project-7-foot-leprechauns/wiki/01-Desktop-Account-Creation-Login)

### System actions/reactions
* The system must connect to Firebase and verify a valid connection when opening the desktop or mobile applications. Once successfully connected, a login page is shown to the user. 
* If a valid connection cannot be established, an error page is shown. 
* The system must handle sessions in a way that allows users to be logged onto the mobile and desktop apps simultaneously. If the user is logged onto the desktop already, the user must be able to log into the mobile application also. 

### Non-functional 

* The desktop application requires network connectivity at launch in order to authenticate the user, but should gracefully handle network connectivity loss within gameplay and allow stats to be saved asynchronously. (See [Save Game Data](https://github.com/UNCW-CSC-450/software-engineering-team-project-7-foot-leprechauns/wiki/02-Game-Save-Data) for prototypes and more info). 
* The mobile application will display a notification informing the user if connectivity is lost. The data will be saved as soon as the user is back online.  

### Implementation details 
* Currently in prototyping stage. Implementation details will be documented here as development progresses. 