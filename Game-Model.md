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
