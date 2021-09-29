
### Scenarios
* The user successfully saves their game progress
* The user is not authenticated and cannot save their game

### Prototype Sketch
Created by Nick Preston

[[https://github.com/UNCW-CSC-450/software-engineering-team-project-7-foot-leprechauns/blob/main/docs/prototypes/user-saves-game-prototype.jpg]]
### Data required 
* Save game data

### Possible user actions
* User clicks the save game button
* (To get to the save game button, there will be a menu HUD icon on the corner of the screen) 

### System actions/reactions
* The system displays an options menu with a save game button
* The system saves the game to the cloud (Google Firebase)
* The system responds with a save game error due to user not authenticated

### Save Game Architecture: 
Save game data is comprised of: 
* The user's location
* The map that was generated (as of now, we are tentatively planning to use seed values to generate these maps, thereby preventing the need to store complex maps with megabytes worth of map objects). 
* The user's health and strength data
* The user ID (save games are going to be decoupled from the user's username, password, and email, which will be stored in a separate entity/table)
* The date of the save

### Other considerations: 
* See the Desktop Login/Account page for splash screen prototypes. These detail how previously saved games will be loaded, or how new games will be created. 

### Dr. Layman comments
* How does one get to this screen?
* What, exactly, is "save game data?" Is that something you have to decide on, or something furnished by Unity?
* When a user saves their game, is that data stored locally on their computer, or should some part of it be stored in the cloud?
* How can the user "load game data?"
* How do you start a New Game? 
* Do you save progress and position in the game somehow?
