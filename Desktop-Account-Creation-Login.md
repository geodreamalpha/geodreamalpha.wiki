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

img go here

### Data required 
* User's email and passwords (from Google Firebase).
* Information about how to sign up for the game via desktop.
* User's account username and companion stats to display on account page.

### Possible user actions
* User inputs email and password for sign in
* User clicks sign in button to attempt to sign in
* User clicks "how to sign up" button to learn how to sign up
* From the "how to sign up" page, the user can click the "go back" button
* From the account page, the user can use the hamburger menu to go to other pages/navigate the app

### System actions/reactions
* The system displays appropriate errors in the case of invalid log-in credentials
* The system takes the user to their account page in the case of valid sign-in
* The system takes the user to a page detailing how to sign up
* The system can return to the sign in page via the "go back" button
* The system will slide over a menu that links to other app pages when the hamburger is pressed.