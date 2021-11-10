# High Score Design


## process()
This method will take the last score recorded by the last player and will compare it to the array list of high scores to see if it even places in the list. If it does place, it then needs to find the appropriate place to put the new high score and then call save().
<br>

## load()
This method will load the list of high scores from a text file, create HighScore objects out of the data, and store the objects into an arraylist<HighScore>.
<br>

## save()
This method will take the current array list of high scores and save them into a text file.
<br>

## File Data Order
`{Playername}:{Score}, {Playername}:{Score}, ...`
 
## Design Review
Date: 11/09/21  
Time: 11:27 pm  
Reviewer: Joshua Douglas  

