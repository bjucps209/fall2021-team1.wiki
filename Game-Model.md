![UML Diagram](https://raw.githubusercontent.com/bjucps209/fall2021-team1/main/UML%20Diagram%20%20Game%20Model.png)

### World
The central class of the model. It holds a list of all the entities in the current world location.

Variables:
* entityList - An ArrayList of all the enemies in the current world location
* currentLocation - A number that corresponds to the world grid.
* score - The current score in the game.

Methods: 
* updateWorld() - The central "tick" method, keeps track of all movement in the world along with collision and the state of entities.
* placeItems() - Spawns items into the current world location.
* spawnEnemies() - Spawns enemies into the current world location.
* changeLocation() - changes the current location if the player crosses a certain x or y threshold.

### Entity
The parent class for all entities in the game. Contains all attributes entities will need.

Variables:
* health - The health of the entity.
* x, y - The x and y coordinates of the entity.
* damage - How much damage the entity inflicts upon an attack.
* speed - How fast the entity moves when its move method is called.
* direction - What direction the entity will move in when its move method is called.
* entityType - What type the entity is.
* difficulty - The current difficulty level of the game.
* hasCollision - Whether or not the entity will collide with other entities.
* isInteractable - If the entity can be interacted with. 

