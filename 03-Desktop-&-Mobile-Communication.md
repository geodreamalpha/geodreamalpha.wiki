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

* Upon login to the desktop app, the system connects to Firebase and authenticates the user 
* Upon login to the mobile app, the system similarly connects to Firebase and authenticates the user 
* The system must handle sessions in a way that allows users to be logged onto the mobile and desktop apps simultaneously. 
* The system must display an error message if network connectivity is lost before the user can be logged in 
* On the desktop app, if network activity is lost during gameplay, the system can allow gameplay to continue and attempt to save later. 
* Network activity cannot be lost on the mobile app, as the map and gameplay elements depend on location data. In this scenario, an error will be displayed and the game will be paused until connectivity is restored. 
