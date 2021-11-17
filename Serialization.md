## World Methods:

### save()

Saves the game by calling serialize() on all entities in the world and adding the resulting strings to a text file.
Each line will represent one entity. Also saves the player data (score, health, etc.) to a the first line.
See the save file documentation below for a more detailed representation.

### load()

Loads the game from the save file, if it exists.
Will create a new entity from each line of saved data using the deserialize(String data) function.
New entities are added to the world.

## Entity Methods:

### serialize()

Creates and returns a string containing the entity's data.

### deserialize(String data)

Takes in a line of saved data and creates the specified entity with the same properties.

## Save File:

```
[world:{MAP_LOCATION}]
[player:{SCORE}:{X}:{Y}:{HEALTH}:{DAMAGE}:{SPEED}:{DIRECTION}]
[npc:{X}:{Y}]
[item:{X}:{Y}]
[{ENEMY_TYPE}:{DIFFICULTY}:{X}:{Y}:{HEALTH}:{DAMAGE}:{SPEED}:{DIRECTION}]
```

*Curly braces represent placeholder values.*
