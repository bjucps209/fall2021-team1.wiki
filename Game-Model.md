![Game Model](https://raw.githubusercontent.com/bjucps209/fall2021-team1/main/UML%20Diagram%20Game%20Model%20Final.png)

### World
The central class of the model. It holds a list of all the entities in the current world location.

Variables:
* entityList - An ArrayList of all the enemies in the current world location.
* currentLocation - The current zone the player is located in.
* score - The current score in the game.
* toAdd - The entities to be initialized and added to the world.
* difficulty - The currently set difficulty level.
* player - The player.
* leaderboard - The leaderboard that holds the highscores.

Methods: 
* reset() - Resets the world instance as the World object is a singleton.
* updateWorld() - Keeps track of all of the current enetities in the world's location. Calls various methods to update the game.
* spawnEnemies(Enemy enemy) - Spawns enemies into the current world location.



### Entity
The parent class for all entities in the game. Contains all attributes entities will need.

Variables:
* x, y - The x and y coordinates of the entity.
* width, height - The size of the enemy
* isCollidable - Whether or not the entity will collide with other entities.
* isInteractable - If the entity can be interacted with. 

Methods:
* deserialize(String saveLine) - Loads a saved entity.
* serialize - Saves an entity.
* intersects(Entity other) - Checks to see if another entity overlaps with this entity.
* stringToType(String type) - Translate a string to the EntityType it represents.
* setPosition(double x, double y) - sets the x and y coordinates of the entity.

### Living
The parent class for all "living" entities in the game. Inherits from entity.

Variables:
* health - The health of the entity.
* maxHealth - The maximum health of the Entity.
* damage - How much damage the entity inflicts upon an attack.
* speed - How fast the entity moves when its move method is called.
* direction - What direction the entity will move in when its move method is called.
* iFrames - Invincibility frames on hit. 
* isDead - Sets to true if enemy is dead.

Methods:
* attack() - Attempt to attack an entity.
* move() - Moves the entity based on its speed and direction.
* handleDeath() - Sets the entity to dead if its health is below 0.
* handleDamage(int damage, int direction) - Take damage and make temporarily immune.

### Enemy
The class for enemy type entities. Inherits from Living. 

Variables:
* detectionRadius - The maximum distance from which the enemy will 'detect' the player.
* originalX, originalY - The position of the entity on creation. Used for patrolling.

Methods:
* navigate() - Choose the direction for the entity to move in, and when to attack. 
* foundPlayer() - Whether or not the player is within detection range.

### Grunt
Grunt type enemy, inherits from Enemy.
Variables:

* count - Controls the frequency of attacks.
* attackSpeed - The speed of the grunt in its attack state.
* state - The navigation state of the grunt.

Methods:
* determineState - Determines the state of the Grunt based on if the player has been detected.

### Juggernaut
Juggernaut type enemy, inherits from Enemy.
Variables:

* count - Controls the frequency of attacks.
* frenzyCooldown - The cooldown before the frenzy state can be entered again.
* attackSpeed - The speed of the juggernaut in its attack state.
* frenzySpeed - The movement speed of the juggernaut during frenzy.
* hitPlayer - Whether the juggernaut has hit the player.
* state - The navigation state of the Juggernaut.

### Wizard
Wizard type enemy, inherits from Enemy.
Variables:

* count - Controls the frequency of attacks.
* state - The navigation state of the Wizard.

### Projectile
Projectile shot by Wizard, inherits from Enemy.
* No unique variables.
* No unique methods.


### NPC
The NPC (non-playable character) class. Holds the message the NPC says when interacted with by the player. Inherits from Entity.

Variables:

* message - The message the NPC says when interacted with.
* description - The description of the NPC.

Methods:


### Item
Class for items such as collectibles, buildings, and foliage. Inherits from NPC.

Variables:
* scoreIncrease - The score bonus upon interacting with the item.


### Player
Defines values for the player, holds methods for player interaction in the world. Inherits from Living.

Methods:
* interact() - Finds the nearest interactable entity. Returns it if in range.

### Zone
Holds information for each individual zone. Does not contain enemies, only Items and NPCS.

Variables:
* zoneName - The name of the zone.
* backgroundPath - The URL to the background image for the Zone.
* northZone - The zone located north of the current zone.
* westZone - The zone located west of the current zone.
* southZone - The zone located south of the current zone.
* eastZone - The zone located east of the current zone.
* objectlist - The list of every npc or item in the current zone.

### ZoneList
Holds a list of all the zones in the game.

Variables:
* listStarterArea, listPathways, listGraveyard, listGrassyplains, listVillageSquare, listMarket, listLumberYard, listLake, listForestEdge, listWheatField - The objectlist for each zone in the game.

* start, pathway, villageSquare, grassyPlains, graveyard, market, lake, wheatFields, forestEdge, lumberYard - every available zone in the game.

* levels - The ArrayList that holds every zone in the game.

Methods:
* setDirectionalZones(Zone currentZone, Zone northZone, Zone westZone, Zone southZone, Zone eastZone) - Sets a zone's north, west, south, and east possible zones.

* generateLists() - Creates a list of objects for each zone.


## Design Review
* 11/9/2021 9:15 PM 
* Reviewer: David Goff
* No changes suggested




 



