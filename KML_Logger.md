## Belong to package GameElemnts.

 ###  this class responsible to create 24 kml files. The file can be loaded to google earth and view the game course in a specific level. The kml relevant only for auto game.

### private data types of the class are:
* int level
* StringBuffer str : the string will be written there.

### function:
* KML_Logger(int level) ~>simple constructor.
* private void KML_Start() ~> This function initialize the working platform and calling to KML_node.
* private void KML_node() ~> This function initialize the Attribute icon to node and calling to KML_Fruit.
* private void KML_Fruit() ~> This function initialize the Attribute icon to fruit. The icon for fruit associated to type -1 (purple) will be different from fruit associated to type 1 (red). also calls to KML_Robot.
* private void KML_Robot() ~> This function initialize the Attribute icon to robot.
* void Place_Mark(String id, String location) ~>This function is used in "paint". After painting each element the function enters the kml the location of each element.
* void KML_Stop() ~>Mark the kml the end of the script.
* private void SaveFile() ~>Save the kml string to a file.

### Pictures of google earth:
![](https://i.imgur.com/w4hWeUP.png) - represents a Node

![](https://i.imgur.com/Eg0CUPx.png) - represents a Fruit with key 1

![](https://i.imgur.com/Ousdm8w.png) - represents a Fruit with key -1

![](https://i.imgur.com/YN0GA4P.png)- represents a Robot

![](https://i.imgur.com/qNU1QtZ.jpg)
![](https://i.imgur.com/WgjqLWQ.jpg)




