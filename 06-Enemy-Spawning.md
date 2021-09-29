### Feature Descriptions
* the System will load certain types of enemies near the user at certain times depending on an algorithm with several inputs.

### Scenarios
* User walks/ runs through the map.  While user is moving, enemies of various types and levels will spawn at varying positions.
* While user is moving, enemy spawns in the same position as user, thus creating a weird physics abnormality.
* while user is moving, enemy spawns inside the map which causes a weird physics abnormality.
* while user is moving, enemy spawns over a removed chunk of map, and falls.

### Prototype Sketch
Created by Tyler Anderson

[[https://github.com/UNCW-CSC-450/software-engineering-team-project-7-foot-leprechauns/blob/main/docs/prototypes/Procedurally%20Spawned%20Enemies%20Sketch.jpg]]

### Data required 
* a perlin noise or open simplex noise texture that is generated before gameplay from a seed value.
* the position of the player (indicating where to spawn an enemy)
* the stats of the user (indicating the difficulty level of the enemy)
* the map biome the user is on (indicating what type of enemy to spawn)
* random number generator (to add variability)

### Possible user actions
* user can walk/ run in any direction.  Note: the user can perform many other actions during gameplay but the walk/ run action is the only user input that will affect how an enemy spawns.  Other actions are described elsewhere.

### System actions/reactions
* before spawning an enemy, the system will verify that the maximum number of enemies to allow on map has not been exceeded.
* when enemy spawns, the system will clamp the enemy's position to any currently active/ loaded map chunk (to prevent falling).
* Before enemy spawns, the system will create a range, starting at a specified distance away from the user, to spawn the enemy in (to prevent spawning near the user or inside the user).
* Before enemy spawns, the system will use a mechanism which positions the enemy directly on the map (to prevent enemy from spawning inside the map).

### Dr. Layman comments
* You can obviously go nuts with your algorithm. Start simple and make sure EVERYTHING works, then have fun expanding the algorithm.
* Implicit in some of these prototypes is the creation of visual and potentially audio assets for the game. That effort should be reflected in your user stories. Again, you could go nuts with the assets, but start simple.
### yeah, you're absolutely right about that.  But these assets will be downloaded from the Unity Asset Store and are planned to be simple.