### Feature Descriptions

* The mobile app system will provide other kinds of challenges (i.e. "Walk one mile") to the user
* The user will be able to increase stats of their companion character as rewards for completing above minigames/challenges

### Scenarios

* User selects a walking challenge as a challenge to complete; app starts tracking progress
* User re-selects a walking challenge or selects a different challenge to cancel acceptance of current challenge
* User completes challenge and gets a pop-up

### Prototype Sketch
Created by Aaron Schwartz

[[https://github.com/UNCW-CSC-450/software-engineering-team-project-7-foot-leprechauns/blob/main/images/walking_challenge_prototype.jpg]]

### Data required 
* User location in game 
* Health and Stamina info
* Input from user to determine movement direction and view 

### Possible user actions
* User clicks and drags mouse to change camera angle
* User uses WASD to move in a certain direction
* User presses spacebar/shift/ctrl to jump/sprint/crouch.  

### System actions/reactions
* The system changes user location within the game based on input 
* The stamina bar depletes as the user sprints, and the health bar depletes if the user is injured while moving around the environment 
* The system changes the camera angle around the character allow the user to look around the environment 
* The character responds to input in real time 