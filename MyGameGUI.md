## Belong to package gameClient.

 ###  This class create gui for the game.
Extends JFrame. Implements ActionListener. Implements MouseListener. Implements Runnable.

### private data types of the class are:
* JButton start : Button for manual.
* JButton start2 : Button for auto.
* static graph level_graph :  the graph contains the node and edges of the level.
* Boolean PaintRobots : only in manual. true if the player choose a vertex to first locate the robot.
* double max_node_x : use in function scale.
* double max_node_y : use in function scale.
*  double min_node_x : use in function scale.
*  double min_node_y : use in function scale.
*  game_service game : all the game info.
*  static DecimalFormat df2 = new DecimalFormat("#.##") : change the double from 15 dig after the dot to 2 dig.
*  Thread clientThread :  thread for repainting the level and moving the robots every 50 mili sec.
*  boolean ManuelMode : if true receive information for mouse click.
*  boolean firstpress=false : if false choose robot. if true choose next node for the robot.
*  Robot choosenrobot : save the id of the robot in mouse click.
*  boolean AutoMode=false :  for the thread.
*  Game_Algo ga : for using algorithms.
*  JButton HighScore : read the highscore and database with DB_Reader.
*  JButton kml : Open the Folder where KML is on.

### function:
* public static void main(String[] args) ~>Initialize new MyGameGUI() and set it to be visible.
* public MyGameGUI() ~>This function calls private function "INITGUI".
* private void INITGUI() ~>This function make the first init for the gui. Player must choose whether to play it manually or automatically.
* public void actionPerformed(ActionEvent actionEvent) ~>This function analyze data (later to be paint in the gui):graph level and robots. If player choose to play automatically he will choose the level number, robots will be added by algorithm (calls a private function AutoSetRobot). If player choose to play manually he will choose the level number and the first location for each robot(calls a private function ManuelsetRobots).
 * private void ManuelsetRobots() ~>This private function called by "actionPerformed". Player enter the location he chooses for each robot. The location must be a valid vertex in the level map.
* public void paintComponents(Graphics g) ~>Called by "paint". This function paint the following data to the gui: graph, background, fruit, robot. The data is also read by kml_logger.
* public void paint(Graphics g) ~>this function calls "paintComponents" and paint the gui.
*  private double scale(double data, double r_min, double r_max, double t_min, double t_max) ~> This function is a math Calculating for scale the items we paint. data : denote some data to be scaled. r_min : the minimum of the range of your data. r_max : the maximum of the range of your data. t_min : the minimum of the range of your desired target scaling. t_max : the maximum of the range of your desired target scaling.
* private double getMaxMinNode(Collection<node_data> col, boolean b, boolean c) ~>The function Calculating Max or Min Node. col : Collection of node_data in level_graph. b :  true to get MaxNode false to get MinNode. c :  true to get x false to get y
* public void mouseClicked(MouseEvent e1) ~>This function responsible to make the movement of the robots in the Manuel game.If only one robot the player can constantly choose the next dest for the robot, because the server will save the robot id. If more then one robot the player need to choose a robot and immediately a node and again robot and dest, because the server will not save the robot id after giving him a dest.
* public void mousePressed(MouseEvent mouseEvent) ~>Not used.
* public void mouseReleased(MouseEvent mouseEvent) ~>Not used. 
* public void mouseEntered(MouseEvent mouseEvent) ~>Not used. 
* public void mouseExited(MouseEvent mouseEvent) ~>Not used.
*  public void run() ~>This function used because we have a thread.In Auto mode will call "MoveRobots" and "repaint". In manual mode will call "repaint".


![](https://i.imgur.com/x2NsaY5.png)






