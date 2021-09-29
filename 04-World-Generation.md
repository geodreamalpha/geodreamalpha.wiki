### Dr. Layman comments
* How does the procedural generation interact with the concept of a saved game? If I save a game, and load it back up, what does that look like to the user? Are they in the same position/orientation on the same map as when saved?
* What is that box in the lower left? What does it do?
* Generally speaking, how does the user access/navigate to different parts of the Desktop app, like Login, Loading Saved Games, Saving Games, and playing the Main Game?


### Feature Descriptions

* The system will create a randomly generated field to encourage replayability
* the user can explore a vast, 3D world with an acceptible amount of detail: trees, grass, plants, mountains and environmental sounds/ music designed to emerse the user in a fantasy environment.
* the user can walk infinitely in any direction because the map will repeat itself (Overflow exceptions will be accounted for).

### Scenarios
* User walks/ runs through a chunk of the map in any direction.  While user is moving, more chunks are loaded in the direction the user is heading and chunks are deleted in the direction the user is leaving.
* while user is moving, his path becomes blocked by mountains.  There is no way to progress further.
* while user is moving, a group of map chunks fail to load.
* while user is moving, a group of map chunks take too long to load.

### Prototype Sketch
Created by Tyler Anderson

[[https://github.com/UNCW-CSC-450/software-engineering-team-project-7-foot-leprechauns/blob/main/docs/prototypes/Procedural%20Map%20UI%20Sketch.jpg]]

### Data required 
* a perlin noise texture or open simplex noise texture that is generated before gameplay from a seed value.
* the position of the user (indicating when to load new chunks of the map)
* biome templates/ blueprints which describe precisely how to load heightmap data, texture splatmaps, grass detail and tree prototypes for a new chunk.

### Possible user actions
* user can walk/ run in any direction.  Note: the user can perform many other actions during gameplay but the walk/ run action soley affects the procedural map generation system.  Other actions are described elsewhere.  Furthmore, a user action such as "jump", with regards to how it interacts with the map, is handled automatically by Unity.

### System actions/reactions
* system prevents user from  falling off the edge of the map should the adjacent chunks fail to load or take too long to load.
* System resets its position values (player/ enemy/ chunk positions) once the map repeats itself to prevent overflow exceptions.
* System loads new chunks and deletes old chunks accordingly after detecting that the user has reached a specific position on the map.