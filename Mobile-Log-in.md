### Feature Description 

The user can log into their account and access pertinent account info on the mobile app

### Scenarios

* User enters log-in information and successfully logs in
* User enters invalid log-in info and is unsuccessful in logging in
* User clicks on "Sign up info" button to see information about how to sign up on desktop

### Prototype Sketch
Created by Aaron Schwartz



### Data required 
* Users email and passwords (from Google Firebase).
* Information about how to sign up for the game via desktop.

### Possible user actions
* User inputs email and password for sign in
* User clicks sign in button to attempt to sign in
* User clicks "how to sign up" button to learn how to sign up
* From the "how to sign up" page, the user can click the "go back" button

### System actions/reactions
* The system displays appropriate errors in the case of invalid log-in credentials
* The system takes the user to their account page in the case of valid sign-in
* The system takes the user to a page detailing how to sign up
* The system can return to the sign in page via the "go back" button