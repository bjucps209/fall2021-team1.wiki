## Serialize Methods:

### save(ArrayList<Entity>)

Saves the game by calling serialize() on all entities in the provided list and adding the resulting strings to a text file.
Each line will represent one entity. Also saves the world and player data (score, health, location, etc.) to a the first line.
See the save file documentation below for a more detailed representation.

### load()

Loads the game from the save file, if it exists.
Will create a new entity from each line of saved data using the deserialize(String data) function.
New entities are added to the world.

## Entity Methods:

### serialize()

Creates and returns a string containing the entity's data. The format of the string is unique to each entity. For example, see the template save file below.

## Save File:

```
WORLD::{DIFFICULTY_LEVEL}::{MAP_LOCATION}::{SCORE}
PLAYER::{X}::{Y}:{HEALTH}::{DAMAGE}::{SPEED}
NPC::{X}::{Y}::{MESSAGE}
ITEM::{X}::{Y}::{MESSAGE}::{SCORE_INCREASE}
{ENEMY_TYPE}::{X}::{Y}:{HEALTH}
```

*Curly braces represent placeholder values. Newline characters in messages are replaced with █ before being saved. On loading, newline characters are reinserted.*
