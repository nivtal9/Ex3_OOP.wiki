# Welcome to the Ex3_OOP wiki!

## This is a joint project in the framework of computer science studies.

The goal of the project is to create a game.

The game main idea is to move robots on the graph to collect fruits.

The game offers 0-23 levels. each level is a different game; different number of robots and fruits .

The game can be automatic, meaning the user chooses the level number and the robots move because of the algorithm we build.

the game can be manual, meaning the user chooses the level number and the robots first loction and moves them by his choise using te mouse.
On each fruit written his score.

you can approach the kml folder and opan file that Show the runway in google earth.

you can enter your id and recive a table with your score in the data base. It's relative to all the participants in the game.

In the window of the stage itself:

On the top right corner shows the score, the remaining time to play, the level played, id of player and dt in the level.

on the lower corner shows the robots id, value, src, dest and speed.



### Here are some pictures:
![](https://i.imgur.com/vpNYXvY.png)
![](https://i.imgur.com/tps8RuP.png)
![](https://i.imgur.com/ycF2f52.png)
![](https://i.imgur.com/x2NsaY5.png)


The graph based on the project [https://github.com/Sarah-han/ex2](https://github.com/Sarah-han/ex2)

The game include a server given to us by the professor teaching the course.

### The API for the interface game service given to us is:
![](https://i.imgur.com/r2j8obV.png)
While cloning the project the service will be included.

we export a JAR of the full game named : ex2.jar .

we use 3 extra JAR that given us:
java-json.jar | mysql-connector-java-5.1.47.jar | GameServer_v0.33.jar .

### Package gameClient:
### includes the following class:
* [DB_Reader](https://github.com/nivtal9/Ex3_OOP/wiki/BD_Reader).Implementation of interface data_base_reader.
* [MyGameGUI](https://github.com/nivtal9/Ex3_OOP/wiki/MyGameGUI)
* [KML_Logger](https://github.com/nivtal9/Ex3_OOP/wiki/KML_Logger)
* SimpleGameClient (belongs to interface game service. given as an example to a automatic game)

### Package GameElements:
### includes the following class:
* [Fruit](https://github.com/nivtal9/Ex3_OOP/wiki/Fruit). Implementation of interface fruit_data.
* [Robot](https://github.com/nivtal9/Ex3_OOP/wiki/Robot). Implementation of interface robot_data.
* [Game_Algo](https://github.com/nivtal9/Ex3_OOP/wiki/Game_Algo). Implementation of interface game_algorithms.


### The project contains 3 JUnit for the class DGraph and class Graph_algo.

### utils used are:

 Point 3D, Range, StdDraw


for more info of the classes and there implmntation you can look on eche class separately.

Hope you enjoy and find benefit in the project. 

Niv and Sarah.