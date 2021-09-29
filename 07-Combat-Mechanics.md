### Dr. Layman comments
* Again, I know nothing about Unity, but does Unity provide you with object collision detection and is that how you determine a hit?
* How much effort is involved to update the combat mechanics if you introduce new enemy models?
* I think it's likely you can separate the portion of the UI that handles model movement and combat from the part of the UI that displays user stats?
* What feedback does the user receive to know if they hit (or were hit)?
* What is the goal of the game? To explore and hit things? What is your notion of progress?
* How are health and stamina replenished?

### Feature Descriptions

* The system will provide combat gameplay mechanics to interact with enemies in real time
* The player is able to fight enemies in real time
* This includes the ability to move around enemies, and use a weapon to damage them
### Scenarios

* User encounters an enemies. They use movement and their weapon to kill the enemy 
* User is attacked by an enemy and loses health. They are still able to continue fighting the enemy and kill it 
* User is attacked by an enemy and loses all their health. They respawn at their respawn location

### Prototype Sketch
Created by Jake Aldridge 

[[https://github.com/UNCW-CSC-450/software-engineering-team-project-7-foot-leprechauns/blob/main/docs/prototypes/real-time-combat.jpg]]

### Data required 
* User location in game 
* Health and Stamina info
* Input from user to determine movement direction and weapon usage 

### Possible user actions
* User clicks to use weapon
* User uses WASD to move in a certain direction
* User presses spacebar/shift/ctrl to jump/sprint/crouch.  

### System actions/reactions
* The system changes user location within the game based on input 
* The stamina bar depletes as the user sprints, and the health bar depletes if the user is injured while moving around the environment 
* The system updates enemy and player location. If either attacks and hits, the system records the damage taken to that entity
* The character or enemy die if they lose all of their health. The player respawns at a respawn location, the enemies do not. 