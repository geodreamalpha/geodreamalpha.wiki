### Dr. Layman comments
* How does one get to this screen?
* What, exactly, is "save game data?" Is that something you have to decide on, or something furnished by Unity?
* When a user saves their game, is that data stored locally on their computer, or should some part of it be stored in the cloud?
* How can the user "load game data?"
* How do you start a New Game? 
* Do you save progress and position in the game somehow?

### Scenarios
* The user successfully saves their game progress
* The user is not authenticated and cannot save their game

### Prototype Sketch
Created by Nick Preston

[[https://github.com/UNCW-CSC-450/software-engineering-team-project-7-foot-leprechauns/blob/main/images/user-saves-game-prototype.jpg]]
### Data required 
* Save game data

### Possible user actions
* User clicks the save game button

### System actions/reactions
* The system displays an options menu with a save game button
* The system saves the game to the cloud (Google Firebase)
* The system responds with a save game error due to user not authenticated