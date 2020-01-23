## Belong to package gameClient.
 
### This class allows us read the information of a specific player played.by id user enters.Implements data_base_reader.

### private data types of the class are:
* LinkedList<Integer> levellst.


### function:
* DB_Reader() ~>Simple constructor, add the linked list the difficult stages in the game. The server defines which level is difficult .
* public static String printLog(int id) ~>The function prints for the player the highest score he could finished a game with.
* public static String ToughStages(int id) ~>If a player chooses to play a game from the difficult stages.The function will print the score for it relative to the other players.
* private static boolean underMaxMoves(int moves,int level) ~>This function check for each difficult level, if the number of moves taken in the game, is lower then the maximum number of steps can be taken to pass a stage. moves : enter a number of moves taken. level : which level was played. Return true if lower then the maximum.
* public static boolean ToughLevels(int level) ~>boolean function to check if a level is a difficult level.

### pictures:
![](https://i.imgur.com/yICZnx7.png)
![](https://i.imgur.com/LW146QC.png)

