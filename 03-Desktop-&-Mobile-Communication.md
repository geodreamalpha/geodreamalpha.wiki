This page describes the requirements of the mobile and desktop applications to be able to communicate authentication and stats across platforms. 

### Feature Descriptions 
* A user account must be able to log the user in for both the mobile and desktop apps
* Any changes that are made to the user's account must similarly be reflected across both platforms 
* The user's stats must be stored in the cloud so that they can be accessed on mobile and on desktop. 

### Scenarios

* The user logs on to the mobile app to see their updated stats from the desktop app
* The user logs onto the desktop app to see their updated stats from the mobile app
* The user changes their password on the mobile app and then logs onto the desktop app
* The user changes their password on the desktop app and then logs onto the mobile app


### Architecture 

* Amazon firebase will be used to connect user authentication and statistics data for both the Unity/Desktop game and the mobile app. 
* This offers a noSQL database that is easy to use as a document-based storage engine for user data. 

### Database fields required: 
* User password, which will be salted and then hashed using Bcrypt or MD5. 
* User's email, stored in plain text
* User's current health
* User's stats [specific fields to-be-decided]
* Registration date

### Possible User Actions: 
See [Desktop Account Creation](https://github.com/UNCW-CSC-450/software-engineering-team-project-7-foot-leprechauns/wiki/01-Desktop-Account-Creation-Login)

### System actions/reactions
* The system must connect to Firebase and verify a valid connection when opening the desktop or mobile applications. Once successfully connected, a login page is shown to the user. 
* If a valid connection cannot be established, an error page is shown. 
* The system must handle sessions in a way that allows users to be logged onto the mobile and desktop apps simultaneously. If the user is logged onto the desktop already, the user must be able to log into the mobile application also. 

### Non-functional 

* The desktop application requires network connectivity at launch in order to authenticate the user, but should gracefully handle network connectivity loss within gameplay and allow stats to be saved asynchronously. (See [Save Game Data](https://github.com/UNCW-CSC-450/software-engineering-team-project-7-foot-leprechauns/wiki/02-Game-Save-Data) for prototypes and more info). 
* The mobile application requires connectivity at all times due to location-integrated functionality. If the connection is lost, the screen will be dimmed with a diologue prompting the user to restore network connectivity. The mobile application will save automatically as stats change during gameplay. 