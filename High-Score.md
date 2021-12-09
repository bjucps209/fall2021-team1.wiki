# High Score Design

## HighScore.java
### Highscore()
This constructor takes a player's name and score and puts them in the global variables "playername" and "score" to create a HighScore object.
<br>

### serialize()
This method outputs the HighScore object into a String version that is compatible to be saved in Serialization.java.
<br>

## Leaderboard.java
### Leaderboard()
This constructor takes an array list of HighScore objects and puts that array list into a global variable called "highscores."
<br>

### process()
This method takes the player's name and score and compares it to the scores in the array list of highscores. If it finds a condition where the player's score is greater than or equal to the current score it is comparing it to, the method will then drop the last high score off of the list and add the player's new high score to the current position in the array list.
<br>
 
### Design Review


