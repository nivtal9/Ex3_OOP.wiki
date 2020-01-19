## Belong to package GameElemnts.

 ###  This class represents the set of operations applicable on a robot used in the game.Implements robot_data.

### private data types of the class are:
 * String[] robot_arr.

### function:
* public Robot(List<String> lst, int id) ~>A simple constructor.id-the specific String that Listed in the id place of lst.lst-game.getRobots() List of Strings.
* public int getValue() ~>Return the value (score) of this Robot.
* public int getDest() ~>Return the remark node id associated with this Robot Dest.if the user wont set a Dest, Default is -1.
 * public int getSrc() ~>Return the node id associated with this Robot Src.
* public int getId() ~>Return the Id of this Robot.
* public Point3D getLocation() ~>Return the remark (meta data) associated with this Robot Location.
* public Robot(String s) ~>Constructor *JUST* to get game info, the method that use that constructor is TotalScore(). s : game.toString()
* public int TotalScore() ~>This Method returns the TotalScore at the end of the game.

### Icon: 

![](https://i.imgur.com/4s3bHug.png)




