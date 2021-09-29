### Dr. Layman comments
* Same comments as for (09 Mobile Strength Minigame)[https://github.com/UNCW-CSC-450/software-engineering-team-project-7-foot-leprechauns/wiki/09-Mobile-Strength-Minigame], except this one isn't an awful game. I'd much rather see this than the strength one.

### Feature Descriptions

* The mobile app system will provide other kinds of challenges (i.e. "Walk one mile") to the user
* The user will be able to increase stats of their companion character as rewards for completing above minigames/challenges

### Scenarios

* User selects a walking challenge as a challenge to complete; app starts tracking progress
* User re-selects a walking challenge or selects a different challenge to cancel acceptance of current challenge
* User completes challenge and gets a pop-up

### Prototype Sketch
Created by Aaron Schwartz

[[https://github.com/UNCW-CSC-450/software-engineering-team-project-7-foot-leprechauns/blob/main/docs/prototypes/walking_challenge_prototype.jpg]]

### Data required 
* User's companion stat to display on page.
* Database of possible challenges for user to complete.
* Phone GPS data to track progress of user in their current challenge

### Possible user actions
* User clicks on buttons to select/de-select their current walking challenge
* User clicks on pop up after completing challenge to go to their account page
* The user can use the hamburger menu to go to other pages/navigate the app

### System actions/reactions
* The system highlights the currently selected challenge
* The system gives a confirmation pop-up for attempts to de-select a challenge and lose progress.
* The system gives an error pop-up for attempts to select a different challenge when one is already selected.
* When a challenge is completed, a pop-up will congratulate the player and link to their account page.
* Hamburger menu will slide over to navigate user to other pages (see Mobile sign-in prototype)