### Dr. Layman comments
* Looks good!
* How does a user get to the Login screen?
* Does the game remember you once you are logged in? Does it remember you forever? 
* What if you change the login on the desktop app -- is the user logged out of the mobile app?
* Where does one logout?


### Feature Descriptions
* The user can create an account on the desktop app
* The user can log into their account on the desktop app

### Scenarios
* The user successfuly creates a new account
* The user tries to create an account that already exists and receives an error
* The user tries to create an account but their chosen password is too weak
* The user tries to create an account but their passwords do not match
* The user tries to create an account but their email is invalid
* The user tries to login with invalid credentials

### Prototype Sketch
Created by Nick Preston

[[https://github.com/UNCW-CSC-450/software-engineering-team-project-7-foot-leprechauns/blob/main/docs/prototypes/images/desktop-account-creation-login.jpg]]

### Data required 
* User's email (from Google Firebase).
* User's password (from Google Firebase).

### Possible user actions
* User clicks sign in button
* User signs in with email address and password
* User clicks sign up button
* User registers for an account using their email address and password
* User clicks the go back button

### System actions/reactions
* The system takes the user to the sign in page
* The system takes the user to the account creation page
* The system displays appropriate errors in the case of invalid log-in credentials
* The system displays appropriate errors in the case of invalid sign up information
* The system can return to the main page via the "go back" button