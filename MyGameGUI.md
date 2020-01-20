## **This class restat graph and display and run the game**
## [public class MyGameGUI](https://github.com/shirabs/Ex_3/blob/a1cdae991d9a723f27e989565523618063677b51/src/gameClient/MyGameGUI.java#L34)

* private game_service game;-server of the game.
* private oop_graph g;-here we save the graph
* private List<Fruit> f=new ArrayList<Fruit>();-list of fruit that update.
* double xmin=Double.MAX_VALUE;- use in function scale.
* double xmax=Double.MIN_VALUE;- use in function scale.
* double ymin=Double.MAX_VALUE;- use in function scale.
* double ymax=Double.MIN_VALUE;- use in function scale.
***
## **Constructor**
![](https://i0.wp.com/mytoshika.com/blog/wp-content/uploads/2019/06/java-constructor.png?fit=500%2C325&ssl=1)
## [public MyGameGUI()](https://github.com/shirabs/Ex_3/blob/a1cdae991d9a723f27e989565523618063677b51/src/gameClient/MyGameGUI.java#L44)
The constructoe gives choice if we want to play in manual or automatic mode.

**Example:**
![](https://i.imgur.com/sLHxsN6.png)
***
![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQxytADdaLq1E5-6azZ1EcJGoZec-t0BwJWINvhY78tHI8SE8aTrw&s)
***
## [private void initGame()](https://github.com/shirabs/Ex_3/blob/a1cdae991d9a723f27e989565523618063677b51/src/gameClient/MyGameGUI.java#L56)

Draw the frame.
## [private void guiGame()](https://github.com/shirabs/Ex_3/blob/a1cdae991d9a723f27e989565523618063677b51/src/gameClient/MyGameGUI.java#L63)

Draw the fruit and the robot.
## [private void drowFruit()](https://github.com/shirabs/Ex_3/blob/4c6bef414e7d8f5a8006c30e0d5e7d3552109932/src/gameClient/MyGameGUI.java#L56)

Draw the fruit on the graph.
## [private void drowRobot() ](https://github.com/shirabs/Ex_3/blob/4c6bef414e7d8f5a8006c30e0d5e7d3552109932/src/gameClient/MyGameGUI.java#L71)

Draw the robot on the graph.
## [private void drowGraph()](https://github.com/shirabs/Ex_3/blob/4c6bef414e7d8f5a8006c30e0d5e7d3552109932/src/gameClient/MyGameGUI.java#L93)

* Draw the graph.
* Draw point node.
* Draw line of edge , weight of edge and the direction of the edge.
## [private  void setCanvas(oop_graph g)](https://github.com/shirabs/Ex_3/blob/4c6bef414e7d8f5a8006c30e0d5e7d3552109932/src/gameClient/MyGameGUI.java#L132)

Update the range.
## [private oop_graph init()](https://github.com/shirabs/Ex_3/blob/4c6bef414e7d8f5a8006c30e0d5e7d3552109932/src/gameClient/MyGameGUI.java#L150)

Init the graph of the choose level.
## [private void initfruit()](https://github.com/shirabs/Ex_3/blob/4c6bef414e7d8f5a8006c30e0d5e7d3552109932/src/gameClient/MyGameGUI.java#L165)

Update the fruit from data game.
## [private oop_edge_data foundFruitEdge(OOP_Point3D pos)](https://github.com/shirabs/Ex_3/blob/4c6bef414e7d8f5a8006c30e0d5e7d3552109932/src/gameClient/MyGameGUI.java#L198)

Found the edge that the fruit found their.
## [public void playManualGame()](https://github.com/shirabs/Ex_3/blob/4c6bef414e7d8f5a8006c30e0d5e7d3552109932/src/gameClient/MyGameGUI.java#L223)

Play manual game.
## [public void PlayAotuGame()](https://github.com/shirabs/Ex_3/blob/4c6bef414e7d8f5a8006c30e0d5e7d3552109932/src/gameClient/MyGameGUI.java#L291)

Play automatic game.
## [private double sumResult()](https://github.com/shirabs/Ex_3/blob/4c6bef414e7d8f5a8006c30e0d5e7d3552109932/src/gameClient/MyGameGUI.java#L353)

Print to the window the result of the game.
## [private  int nextNode( int src)](https://github.com/shirabs/Ex_3/blob/4c6bef414e7d8f5a8006c30e0d5e7d3552109932/src/gameClient/MyGameGUI.java#L370)

Return the hext node to move from the short path to the fruit.

## [private void putRobot(int v)](https://github.com/shirabs/Ex_3/blob/4c6bef414e7d8f5a8006c30e0d5e7d3552109932/src/gameClient/MyGameGUI.java#L391)	

Add robot to the game.
