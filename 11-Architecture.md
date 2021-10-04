# UML Component Diagram

[[https://github.com/UNCW-CSC-450/software-engineering-team-project-7-foot-leprechauns/blob/main/docs/UML_component_diagram_v3_10_04_2021.jpg]]
### Notes & Explanation
* The way we modeled this out before was wrong; we were thinking of the classes as components, whereas in reality it's really that you combine classes of similar topic into components. The components can still have many pieces for them to work, but the components diagram itself doesn't get into that. Rather, it just takes a broad look at the system and says "these are the key components that need to exist for this thing to work."
* On the Unity side we have the User Login/Management system (assigned to Nick Preston) which will handle the log in screen, as well as authenticating the user using Firebase. Firebase authentication is pretty separate from the Firebase Database (called FireStore), so I decided to separate this out in the diagram.
* The Data Manager component (assigned Blake Ottinger) is about the actual save data itself. It will use the User data to access FireStore and retrieve the player stats, the world seed, and whatever else we deem important (although I think it will just be those two things, ultimately).
* The World Generation component is mostly unchanged, assigned to @Tyler Anderson. It will handle the generation of the world and linked world seed.
* Lastly we combined Player/Enemy/Combat into a single "Game Mechanics" component, assigned primarily @Jake Aldridge but with @Tyler Anderson  also helping with enemies. While these systems are certainly more complex, they do make sense as a single component. To clarify again, this doesn't change the actual structure/classes underneath (we still have mostly separate player/enemy/combat code). This change is just to show that we view player/enemy/combat as a single component that has two jobs: 1) define the entities that exist [player/enemy] and 2) define how they interact with each other [combat].
* On the mobile side of things, All user management has been combined into its own User Management component. The launch page will grab the actual stats data to display from the FireStore database using the User Data. The Minigames have been combined into a single component which will use this data as well.

# Technology Stack Diagram

[[https://github.com/UNCW-CSC-450/software-engineering-team-project-7-foot-leprechauns/blob/main/docs/technology_stack_diagram.jpg]]

# Domain Model

[[https://github.com/UNCW-CSC-450/software-engineering-team-project-7-foot-leprechauns/blob/main/docs/domain_model_v2_10_04_2021.jpg]]
### Notes & Explanation
* Essentially, this diagram is an attempt to make a high-level diagram of the tangible data that we need. At the very left is our highest-level thing: a user. The user essentially contains everything else. Most importantly, a user is tied to save data (the diamond on the line between "user" and "save data" is what says "the user contains save data").
* From there, the save data really only has three things to keep track of: The player stats (level, strength, speed), the companion stats (the same thing), and world seed(s). There are three lines with diamonds that go from "save data" to those three things because the save data contains those three things. The "1"s just mean how many of each there are: as in: "The User contains one Save Data." Also: "The save data contains one set of player stats, one set of companion stats, and one or many world seed(s)". (The "1..*" essentially means "one to many.")
* The open-triangle arrows that each of the three stats point to mean that they each inherit from the "stats" box; basically all this is saying is that all of the variables of player, companion, and enemy stats are the same (level, strength, speed), so they can all inherit from an interface.
The reason the "enemy stats" box isn't connected to save data is because I don't think that's going to be stored in save data; enemy stats do need to be generated and stored with the enemy that they're tied to, but that's not really save data that needs to be kept permanently. Presumably, whatever enemies exist in the game world are forgotten upon quitting the game, and when you load a world seed, it simply generates new enemies.
* **Note:** Regarding the concept that "game" should be in this diagram somewhere, i.e. "Users have a game, and a game has save data," we've decided against that. Essentially, the save data _is_ the game. The save data stores the only important, permanent things: the world seed(s) that the player has used, and the current stats of their player character and companion. That's all our game really needs to start up, and the game itself doesn't exist as a data object separate from the save data.
* The mobile app will simply load in the user, and from there grab the companion stats from the save data. It will ignore the player stats and the world seed(s) because they do not matter at all for the companion app.
* Similarly, the desktop game only needs to worry about the player character and world seeds, and reading in the companion stats; the desktop game does not change the companion stats, only the companion app does. The desktop game simply checks the companion stats here and there to see if there's an update from the companion app.

# Components Assigned

* User Login/Management [Nick Preston]
* Data Management [Blake Ottinger]
* World Generation [Tyler Anderson]
* Game Mechanics [Jake Aldridge (Player/Combat), Tyler Anderson (Enemy)]

* User Login/Management [Aaron Schwartz]
* Launch Page [Aaron Schwartz]
* Minigames [Aaron Schwartz]

# Component Pages
* **Note:** These may have to be redone to some extent in the future due to the 10/04/2021 redo of the component diagram. As it stands, these are still mostly accurate, but the components are split up awkwardly in the below pictures. To try to mediate this, I (Aaron) have tried to add headers that actually label the component that the images are tied to.
## Desktop
### User Login/Management Component (Desktop)
[[https://github.com/UNCW-CSC-450/software-engineering-team-project-7-foot-leprechauns/blob/main/docs/components/login_system_desktop_component.jpg]]
[[https://github.com/UNCW-CSC-450/software-engineering-team-project-7-foot-leprechauns/blob/main/docs/components/user_manager_desktop_component.jpg]]

### Data Management Component
[[https://github.com/UNCW-CSC-450/software-engineering-team-project-7-foot-leprechauns/blob/main/docs/components/data_manager_desktop_component.jpg]]
[[https://github.com/UNCW-CSC-450/software-engineering-team-project-7-foot-leprechauns/blob/main/docs/components/firebase_connector_desktop_component.jpg]]

### World Generation Component
[[https://github.com/UNCW-CSC-450/software-engineering-team-project-7-foot-leprechauns/blob/main/docs/components/Terrain_Generator_Component.jpg]]

### Game Mechanics Component
[[https://github.com/UNCW-CSC-450/software-engineering-team-project-7-foot-leprechauns/blob/main/docs/components/player_character_component.jpg]]
[[https://github.com/UNCW-CSC-450/software-engineering-team-project-7-foot-leprechauns/blob/main/docs/components/combat_system_component.jpg]]
[[https://github.com/UNCW-CSC-450/software-engineering-team-project-7-foot-leprechauns/blob/main/docs/components/Enemy_Spawner_Component.jpg]]


## Mobile
### User Login/Management Component (Mobile)
[[https://github.com/UNCW-CSC-450/software-engineering-team-project-7-foot-leprechauns/blob/main/docs/components/firebase_connector_mobile_component.jpg]]

### Launch Page Component
[[https://github.com/UNCW-CSC-450/software-engineering-team-project-7-foot-leprechauns/blob/main/docs/components/data_manager_mobile_component.jpg]]

### Minigames Component
[[https://github.com/UNCW-CSC-450/software-engineering-team-project-7-foot-leprechauns/blob/main/docs/components/walking_challenge_component.jpg]]