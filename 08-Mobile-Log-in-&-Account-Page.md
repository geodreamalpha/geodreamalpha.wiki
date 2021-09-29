### Dr. Layman comments
* Is it _necessary_ that the user have the desktop game installed to have the mobile game?
* It is worth considering that a user may play the mobile game first or the desktop game first. You will have to handle this when syncing data and in any assumptions when loading data on startup of either app.

### Feature Descriptions

* The user can log into their account and access pertinent account info on the mobile app
* The user will be able to view stats of their companion character in the mobile app

### Scenarios

* User enters log-in information and successfully logs in
* User enters invalid log-in info and is unsuccessful in logging in
* User clicks on "Sign up info" button to see information about how to sign up on desktop

### Prototype Sketch
Created by Aaron Schwartz

[[https://github.com/UNCW-CSC-450/software-engineering-team-project-7-foot-leprechauns/blob/main/docs/prototypes/mobile_sign_in_and_account_page_prototype.jpg]]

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