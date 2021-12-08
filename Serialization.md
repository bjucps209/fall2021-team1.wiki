## Serialize Methods:

### createHSFile(String name)

Creates an empty Highscore save if a save file does not exist. Throws an IOException on any failures, to be handled wherever the method is used.

### load(String filename)

Loads the game from a save file with the provided name. Uses the deserialize() method of the Entity class to retrieve any saved entities. Throws an IOException on any failures, to be handled wherever the method is used.

### save(String name, ArrayList<Entity> objects)

Saves the game by calling serialize() on all entities in the provided list and adding the resulting strings to a text file. Each line will represent one entity. Also saves the world and player data (score, health, location, etc.) with the world's serialize() method. See the save file documentation below for a more detailed representation. Throws an IOException on any failures, to be handled wherever the method is used.

### loadScores(String name)

Loads and returns an ArrayList of ten HighScores from a save file, if one exists. Throws an IOException on any failures, to be handled wherever the method is used.

### saveScores(String filename, ArrayList<HighScore> scores)

Saves the highscores provided to a text file. Throws an IOException on any failures, to be handled wherever the method is used.

## Entity Methods:

### serialize()

Abstract method overridden by each entity type. Creates and returns a string containing the entity's data. The format of the string is unique to each entity. For example, see the template save file below.

### deserialize(String data)

Static method that takes in a line of data and returns an entity with the saved data.

## Save File:

```
WORLD::{DIFFICULTY_LEVEL}::{MAP_LOCATION}::{SCORE}
PLAYER::{X}::{Y}:{HEALTH}::{DAMAGE}::{SPEED}
NPC::{X}::{Y}::{MESSAGE}::{DESCRIPTION}
ITEM::{X}::{Y}::{MESSAGE}::{DESCRIPTION}::{SCORE_INCREASE}
{ENEMY_TYPE}::{UNUSED_ID}::{X}::{Y}::{STATE}
```

*Curly braces represent placeholder values. Newline characters in messages are replaced with █ before being saved. On loading, newline characters are reinserted.*
