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

### Enemy
The class for enemy type entities. Inherits from Entity. 

Variables:
* entityType - EntityType passed to parents constructor.

Methods:
* scanArea(x,y) - Scans a small radius for the player.
* handleDamage(damage) - Decrements the Enemy's health when attacked.
* handleAttack(damage) - Calls the player's handleDamage method if the player is within range.
* move() - Moves the enemy based on its direction and speed.

### Grunt
Grunt type enemy, inherits from Enemy.
Variables:

* entityType - EntityType passed to parents constructor.
* state - The current state the Grunt is in.

Methods:
* changeState(x,y) - Changes the Grunt's state if a player is within a certain vicinity.
* move() - Moves the grunt based on its direction and speed.

### NPC
The NPC (non-playable character) class. Holds the message the NPC says when interacted with by the player. Inherits from Entity.

Variables:

* message - The message the NPC says when interacted with.

Methods:
getMessage() - Gets the current message the NPC holds.
setMessage(message) - Sets message to a new value.

### Item
Class for items such as collectibles, buildings, and foliage.

Methods:

* getMessage() - Gets the current message the collectible item holds.
* setMessage(message) - Sets message to a new value.

### Player
Defines values for the player, holds methods for player interaction in the world. Inherits from Entity.

Variables:
* entityType - EntityType passed to parents constructor.

Methods:
* handleDeath() - Handles the logic for the player dying, i.e. game over.
* handleDamage(damage) - Decrements the player's health based on damage received from an enemy.
* handleAttack(damage) - Calls an enemy's handleDamage method if the player attacks and an enemy is within range.
* move() - Moves the player based on its speed and direction.

## Design Review
* 11/9/2021 9:15 PM 
* Reviewer: David Goff
* No changes suggested




 



