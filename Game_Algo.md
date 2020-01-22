## Belong to package GameElemnts.

### This class contain number of algorithms used in automatic mode. Implements game_algorithms.

### private data types of the class are:
* static final double EPSILON = 0.0000001;

### function:
* public edge_data getFruitEdge(int i,game_service Game,graph level_graph) ~>use https://www.mathsisfun.com/algebra/distance-2-points.html. Calculate the distance between src and dest of an edge (x). Calculate the distance between src and fruit (y).Calculate the distance between dest and fruit (z).if x=y+z meaning the fruit is on this edge. check for type:if -1 : fruit located on  the edge id src bigger then id dest.if 1 : fruit located on  the edge id src smaller then id dest. Return edge -a specific fruit is on.
* public void AutoSetRobot(game_service game,graph level_graph) ~>Need to be protected from Exception. The function implements algorithm for first location fo the robots in the level.by amount of robot in the level choose the same amount of fruit. The selected fruits are worth the highest score (value). Locate each robot in the src of each fruit.
* public void MoveRobots(game_service game,graph levelgraph) ~>Need to be protected from Exception. The function implements algorithm to direct the robot to his next destination. Analyze the jason given by the game_service, then extract the information of the robots:id, src, dest. For a specific robot if his dest=-1, calls privet function which return what will be the next node the robot will move to. The function named "nextNode".
* private int nextNode(graph levelgraph, int src,game_service game) ~>The function "MoveRobots" calls this private function to help direct a robot to his next destination. For on all fruits in the level call function "shortestPathDist" which receive src and dest (of the fruit edge). Compere all double "shortestPathDist" and save the min double and the dest relevant call function "shortestPath" which receive  src  and dest relevant. Send the robot to key locate in [1] place of the list "shortestPath" returns. Return key -id of node dest.
    